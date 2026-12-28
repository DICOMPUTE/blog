---
title: "A FastAPI backend for a health chatbot"
description: "A Python backend that keeps a short conversation, limits concurrency and maps errors cleanly, using MedGemma 2 on DiCompute."
date: 2026-12-28
authors: [DiCompute team]
tags: [health, api, python, fastapi, tutorial]
categories: [engineering]
cover: /blog-assets/blog/fastapi-health-chatbot-backend/banner.webp
coverAlt: "Duotone editorial illustration: a tilted orbit ring around a solid point, with a second point travelling the ring, picked out in accent; a cyan accent on a deep ink field."
---

This post builds a chatbot backend in Python. It accepts a conversation, adds your safety instructions, calls MedGemma 2 on DiCompute and returns one answer. An app like Shealth AI could put a health companion in front of it.

## Setup

Create an account at [dicompute.ai](/), add credit, and [create an API key](/docs/api-keys). MedGemma runs on computers shared by DiCompute members. Community computers is on by default; if you turned it off, switch on **Allow community computers** in Settings, Privacy.

```bash
pip install fastapi uvicorn openai
export DICOMPUTE_API_KEY="your key"
```

## The server

Save this as `main.py`.

```python
import asyncio
import logging
import os
from typing import Literal

import openai
from fastapi import FastAPI, HTTPException
from openai import AsyncOpenAI
from pydantic import BaseModel, Field

log = logging.getLogger("uvicorn.error")

client = AsyncOpenAI(
    base_url="https://dicompute.ai/openai/v1",
    api_key=os.environ["DICOMPUTE_API_KEY"],
    timeout=90.0,
    max_retries=2,
)

SYSTEM = (
    "You are a health education assistant. Explain in plain language. "
    "Do not diagnose or prescribe. Say when to see a clinician. "
    "Keep the answer under 200 words."
)

slots = asyncio.Semaphore(4)  # model calls this process runs at once


class Turn(BaseModel):
    role: Literal["user", "assistant"]
    content: str = Field(min_length=1, max_length=4000)


class ChatRequest(BaseModel):
    messages: list[Turn] = Field(min_length=1, max_length=20)


class ChatReply(BaseModel):
    answer: str
    truncated: bool
    request_id: str


app = FastAPI()


@app.post("/chat", response_model=ChatReply)
async def chat(body: ChatRequest) -> ChatReply:
    if body.messages[-1].role != "user":
        raise HTTPException(422, "The last message must be from the user.")

    messages = [{"role": "system", "content": SYSTEM}]
    messages += [turn.model_dump() for turn in body.messages]

    try:
        async with slots:
            raw = await client.chat.completions.with_raw_response.create(
                model="medgemma-2-e4b-it",
                max_tokens=2000,
                messages=messages,
            )
    except openai.RateLimitError as e:
        retry_after = e.response.headers.get("retry-after", "10")
        raise HTTPException(503, "The assistant is busy.", {"Retry-After": retry_after})
    except openai.APITimeoutError:
        raise HTTPException(504, "The answer took too long. Please try again.")
    except openai.APIStatusError as e:
        log.error("dicompute %s %s %s", e.status_code, e.code, e.request_id)
        raise HTTPException(502, "The assistant is unavailable.")
    except openai.APIConnectionError:
        raise HTTPException(502, "The assistant is unreachable.")

    completion = raw.parse()
    choice = completion.choices[0]
    log.info("%s %s", raw.headers.get("x-request-id"), choice.finish_reason)
    if not choice.message.content:
        raise HTTPException(502, "No answer was produced. Please try again.")

    return ChatReply(
        answer=choice.message.content,
        truncated=choice.finish_reason == "length",
        request_id=raw.headers.get("x-request-id", ""),
    )
```

Run it and ask a follow-up question:

```bash
uvicorn main:app --port 8765

curl -s http://localhost:8765/chat \
  -H 'Content-Type: application/json' \
  -d '{"messages":[
    {"role":"user","content":"What is ferritin?"},
    {"role":"assistant","content":"A protein that stores iron."},
    {"role":"user","content":"Mine is low. What should I ask my doctor?"}
  ]}'
```

Full answers from MedGemma 2 took 20 to 50 seconds in DiCompute's tests on 28 December. The async client lets one process wait on several answers at once.

## What the code protects you from

**Long histories.** The API keeps no memory of this conversation. Your app sends the history each time, and you pay for those input tokens. The request model caps it at 20 turns of 4,000 characters each. MedGemma 2 has a context length of 32,768 tokens in the [model list](/models/medgemma-2-e4b-it), so trim older turns for long chats.

**Injected instructions.** Clients may send only `user` and `assistant` turns. The system message comes from your server. A client can still send false `assistant` turns. If that matters, store the history on your side and accept only the new question.

**Bursts.** The semaphore lets one process run four model calls at a time. Accounts also have a concurrency limit. `GET /openai/v1/account/limits` shows yours, as the [rate limits page](/docs/rate-limits) explains. If you run several processes, divide the limit between them.

**Retries.** The SDK retries `429` and server errors twice by default. When it gives up, the server passes `retry-after` on to your app. A retry after a timeout can run and charge the request twice. Send an `Idempotency-Key` header to prevent that, as [idempotency](/docs/idempotency) describes.

**Cut-off answers.** `max_tokens` is 2000 because the model's thinking counts against it. If `truncated` is true, show that the answer is incomplete.

## Errors

The handler returns plain messages to the user and logs the detail for you. Two causes need action from you, not a retry. A `402` means the account is out of credit or hit a spend cap. A `403` with `community_consent_required` means the account turned Community computers off.

A `404` with `model_not_found` can also mean that no computer is serving the model at that moment. Check `GET /openai/v1/models` before you change any code.

## Add your own front door

This example has no authentication. Before you deploy it, require a signed-in user and limit requests per user. Otherwise a stranger can spend your credit.

Do not log questions or answers unless you have a reason and a place to protect them. The request ID is enough to trace a call.

## Health use

Send de-identified data only. Whoever runs the computer that serves a request can technically read it. See [privacy expectations](/docs/privacy-expectations).

MedGemma is released under Google's [Health AI Developer Foundations terms](https://developers.google.com/health-ai-developer-foundations/terms). Do not use its output for diagnosis or treatment without proper validation. Test it on your own cases, with a clinician reviewing the answers, before anyone relies on it.
