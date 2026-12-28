---
title: "Change the base URL: what still works and what does not"
description: "Point an OpenAI SDK app at DiCompute, then check each endpoint and feature you depend on with a short smoke test."
date: 2026-12-28
authors: [DiCompute team]
tags: [openai-compatible, migration, sdk, python]
categories: [engineering]
cover: /blog-assets/blog/change-the-base-url-what-still-works/banner.webp
coverAlt: "Duotone editorial illustration: a tilted orbit ring around a solid point, with a second point travelling the ring, picked out in accent; a cyan accent on a deep ink field."
---

If your app already uses an OpenAI SDK, the first step to DiCompute is a configuration change. The second step is checking what your app relies on. This post covers both, with results checked against the live API on 28 December.

## The change

```python
client = OpenAI(
    base_url="https://dicompute.ai/openai/v1",
    api_key=os.environ["DICOMPUTE_API_KEY"],
)
```

In Node, the option is `baseURL`. Create the key as described in [API keys](/docs/api-keys).

Then change the model name. OpenAI model names do not work here. A request for `gpt-4o` answers `404` with `model_not_found`. The list of models is public:

```bash
curl -s https://dicompute.ai/openai/v1/models
```

Each entry shows its ID, price, context length and `capabilities`. Keep the model ID in configuration.

## Endpoints

| Endpoint under `/openai/v1` | State on 28 December |
| --- | --- |
| `chat/completions` | Works, with streaming |
| `responses` | Works |
| `completions` | Works |
| `embeddings`, `rerank` | Present, with models in the list |
| `images/generations`, `audio/speech`, `audio/transcriptions` | Routes exist, but no listed model serves images or audio |
| `files`, `batches`, `vector_stores` | Present. Test the operations you use |
| `assistants`, `threads`, `realtime`, `moderations` | Not available: `404` `unknown_endpoint` |

If your app uses the Assistants or Realtime APIs, or calls moderation, plan a replacement before you switch.

## Features differ by model

Read `capabilities` before you send optional fields.

- **Tools.** A model without `tools: true` refuses them. MedGemma 2 answers `400` `tools_unsupported`.
- **Images.** Send them only to a model with `vision: true`, such as `medgemma-2-e4b-it`.
- **Stored completions.** `store: true` answers `400`. Keep conversations in your own database.
- **Token limits.** `max_tokens` and `max_completion_tokens` both work. If you send both with different values, the request is refused.
- **Context length.** It ranges widely between models. Check it before you send long prompts.

The [migration guide](/docs/migration) has a field-by-field table of what is forwarded and what is refused.

## A smoke test

This script checks chat, streaming and the Responses API with a small model.

```bash
pip install openai
export DICOMPUTE_API_KEY="your key"
python smoke.py
```

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://dicompute.ai/openai/v1",
    api_key=os.environ["DICOMPUTE_API_KEY"],
)
chat_model = os.environ.get("CHAT_MODEL", "qwen2.5-0.5b-instruct")
ask = [{"role": "user", "content": "Reply with the word OK."}]

r = client.chat.completions.create(model=chat_model, messages=ask, max_tokens=16)
print("chat      ", r.model, r.choices[0].finish_reason, repr(r.choices[0].message.content))

stream = client.chat.completions.create(
    model=chat_model, messages=ask, max_tokens=16,
    stream=True, stream_options={"include_usage": True},
)
for chunk in stream:
    if chunk.usage:
        print("stream    ", "tokens", chunk.usage.prompt_tokens + chunk.usage.completion_tokens)

r = client.responses.create(model=chat_model, input="Reply with the word OK.", max_output_tokens=16)
print("responses ", r.status, repr(r.output_text))
```

Set `CHAT_MODEL` to run the same checks against the model you plan to use. A thinking model needs a much larger token limit than 16, so raise the limits for one.

## Two differences in streams

First, not every `data:` frame in a DiCompute stream has `choices`. Some carry a receipt for the request. Code that reads `chunk.choices[0]` without checking can crash. Guard it:

```python
for chunk in stream:
    if not chunk.choices:
        continue
    text = chunk.choices[0].delta.content
```

In TypeScript, use `chunk.choices?.[0]?.delta?.content`.

Second, the usage frame may not include `total_tokens`. Add `prompt_tokens` and `completion_tokens` yourself, as the script does.

## Errors, retries and browsers

Errors use the OpenAI shape, so SDK exception types still work. A `402` means credit or a spend cap, so do not retry it on a timer. Capacity and rate limits answer `429` with `retry-after`. Every response carries `x-request-id`. Log it. The [API conventions](/docs/api-conventions) page gives the retry rule for each case.

Some shared models can take much longer than you are used to. Set timeouts from your own measurements.

If your current app calls the API from the browser, move that call to your server. The chat route sends no CORS headers, and your key would be visible to every visitor.

## Where your prompts go

Models served by members' computers can be read by whoever runs the computer. Read [privacy expectations](/docs/privacy-expectations) before you move real user data.
