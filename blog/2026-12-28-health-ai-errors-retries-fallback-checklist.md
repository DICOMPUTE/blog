---
title: "Errors, retries and fallback models: a production checklist for health apps"
description: "What each DiCompute API error means, which ones to retry, when to fall back to another model, and the empty answer that arrives with a 200."
date: 2026-12-28
authors: [DiCompute team]
tags: [errors, reliability, health, api]
categories: [engineering]
cover: /blog-assets/blog/health-ai-errors-retries-fallback-checklist/banner.webp
coverAlt: "Duotone editorial illustration: a tilted orbit ring around a solid point, with a second point travelling the ring, picked out in accent; a cyan accent on a deep ink field."
---

A health app should never show a blank screen or a raw error to someone asking about a symptom. This checklist covers what your server should do when a model call goes wrong. It uses MedGemma 2 E4B (`medgemma-2-e4b-it`) as the example. The same rules apply to other models on DiCompute.

## Branch on status and code

Errors from the API are JSON with `error.message`, `error.type`, `error.code` and `error.param`. Read the HTTP status first, then `error.code`.

| Status | `error.code` | What it means | Retry? |
| --- | --- | --- | --- |
| 400 | `invalid_request` | A field is wrong. `error.param` names it | No, fix the request |
| 400 | `context_length_exceeded` | The prompt plus the reply limit does not fit the model | No, shorten it |
| 400 | `unsupported_content` | An image was sent to a text-only model | No |
| 400 | `no_capable_worker_for_model` | No provider online right now can take what you sent, such as an image | Later |
| 401 | `invalid_api_key` | The key is wrong or missing | No |
| 402 | `insufficient_quota` or a spend cap code | Not enough credit, or a cap was reached | No |
| 403 | `community_consent_required` | The account has not allowed community computers | No |
| 404 | `model_not_found` | The model ID is unknown or retired, or no computer serves it | Fall back |
| 429 | `rate_limit_exceeded` | Your rate limit, or no free capacity | Yes, after `retry-after` |
| 502 | `upstream_unavailable` | The computers tried all failed | Yes, with backoff |
| 503 | `model_warming` | The model is starting up after a restart | Yes, after `retry-after` |
| 504 | `upstream_deadline_exceeded` | No answer before the deadline | Yes, with backoff |

A few details matter:

- A balance refusal has `error.message` set to `insufficient_balance`. Caps use codes such as `spend_cap_exceeded` and `account_spend_limit_exceeded`. Alert your team on any 402. Waiting does not fix it.
- A 429 for your own ceiling carries an `x-ratelimit-scope` header. A capacity 429 has `retry-after` but no scope. The [rate limits page](/docs/rate-limits) lists each scope.
- A 404 from a model that few computers serve can be temporary. MedGemma runs on computers shared by DiCompute members. Check the [model list](/models) before you assume your model ID is wrong.

## Check the answer even on a 200

MedGemma 2 thinks before it answers, and the thinking counts against `max_tokens`. If the limit is too low, you get a 200 with an empty `content` and `finish_reason: "length"`. In DiCompute's tests on 28 December, most answers were cut off at `max_tokens` 700. Use 2000.

Treat these as failures: empty `content`, or `finish_reason` of `length`. Never show the `reasoning` field to a user as the answer.

## Timeouts and streaming

In the same tests, full answers at `max_tokens` 2000 took 20 to 50 seconds. The first streamed byte arrived in about 0.6 seconds. Set your client timeout well above 50 seconds, and stream anything a person is waiting for.

A stream can fail after the 200 has been sent. An `error` object then arrives inside the stream. Treat it as final. Do not present the partial text as a complete answer. A retry starts again from the beginning and is billed for what it delivers.

For non-streaming calls, send an `Idempotency-Key` header. If the network drops and you resend the same body with the same key, you get the first answer and are not charged twice. Keys last 24 hours and are refused on streaming requests. See [idempotent requests](/docs/idempotency).

## Fall back in your own code

`medgemma-4b-it` is a second health model for text. It cannot read images, so there is no point falling back to it for an image question. For images, tell the user the service is busy and offer to try again.

```python
import os
import random
import time
import uuid

import openai
from openai import OpenAI

client = OpenAI(
    base_url="https://dicompute.ai/openai/v1",
    api_key=os.environ["DICOMPUTE_API_KEY"],
    timeout=120,
    max_retries=0,  # one retry policy, not two stacked
)

MODELS = ["medgemma-2-e4b-it", "medgemma-4b-it"]  # text questions only


def ask(question: str) -> tuple[str, str]:
    for model in MODELS:
        key = str(uuid.uuid4())
        for attempt in range(3):
            try:
                reply = client.chat.completions.create(
                    model=model,
                    max_tokens=2000,
                    messages=[{"role": "user", "content": question}],
                    extra_headers={"Idempotency-Key": key},
                )
            except openai.NotFoundError:
                break  # try the next model
            except (openai.RateLimitError, openai.InternalServerError) as e:
                wait = int(e.response.headers.get("retry-after", 2 ** attempt))
                time.sleep(wait + random.random())
                key = str(uuid.uuid4())  # a new try after an error response
                continue
            except openai.ConflictError:  # the first send is still running
                time.sleep(5)
                continue
            except openai.APIConnectionError:  # same key, so no double charge
                time.sleep(2 ** attempt + random.random())
                continue
            choice = reply.choices[0]
            if choice.message.content and choice.finish_reason != "length":
                return model, choice.message.content
            break
    raise RuntimeError("No model could answer")
```

Return the model name with the answer and record it. A reviewer should be able to tell which model wrote a draft. Test the fallback model on your own questions before you rely on it, because its answers will differ.

## Before launch

- Every row in the table has a handler and a message your user can understand.
- A 402 or 401 pages a person.
- Retries have a cap and random jitter.
- Each request's `x-request-id` is logged, without the patient's text.
- The app says what to do when AI is unavailable, including how to reach urgent care.

MedGemma is released under Google's [Health AI Developer Foundations terms](https://developers.google.com/health-ai-developer-foundations/terms): its output is not for diagnosis or treatment without proper validation. Whoever runs the computer that serves a request can technically read it, so send de-identified data only, and read [privacy expectations](/docs/privacy-expectations).
