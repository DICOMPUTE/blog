---
title: "Trace every AI request without storing patient text"
description: "Use the request ID on every DiCompute response to debug failures and reconcile costs, while prompts and answers stay out of your logs."
date: 2026-12-28
authors: [DiCompute team]
tags: [logging, observability, health, privacy]
categories: [engineering]
cover: /blog-assets/blog/trace-ai-requests-without-patient-text/banner.webp
coverAlt: "Duotone editorial illustration: a tilted orbit ring around a solid point, with a second point travelling the ring, picked out in accent; a cyan accent on a deep ink field."
---

When a health feature misbehaves, you need to know which request failed, when, with what status and at what cost. You do not need the patient's words to answer that. Log identifiers and numbers, and leave the text out.

## The request ID

Every API response, success or error, carries an `x-request-id` header. It looks like `req_` followed by a UUID. The server creates it. An `x-request-id` that you send is ignored.

On a non-streaming chat completion, the body's `id` is `chatcmpl-` followed by the same request ID. For streams, read the header. It works for every response, including refusals.

To join your records to DiCompute's, create your own ID for the user's action and store both side by side.

## What to log

| Field | Why |
| --- | --- |
| Your own ID and `x-request-id` | Join your app to the API |
| Time and duration | Spot slowness |
| Model requested and model that answered | Know what produced a draft |
| HTTP status and `error.code` | Group failures |
| `finish_reason` | Catch cut-off answers |
| Prompt and completion tokens | Track cost |
| Attempt number | See retry storms |

Do not log the messages, the image data, the reply or the `reasoning` field. Thinking often restates the question, so it can hold the same details. Do not log the whole response body either. It also carries a signed receipt that can be far larger than the answer.

## A wrapper that logs only safe fields

```python
import json
import logging
import os
import time
import uuid

import openai
from openai import OpenAI

log = logging.getLogger("ai")
client = OpenAI(
    base_url="https://dicompute.ai/openai/v1",
    api_key=os.environ["DICOMPUTE_API_KEY"],
    max_retries=0,
)


def traced_chat(messages, model="medgemma-2-e4b-it"):
    record = {"trace_id": str(uuid.uuid4()), "model": model}
    started = time.monotonic()
    try:
        raw = client.chat.completions.with_raw_response.create(
            model=model, max_tokens=2000, messages=messages
        )
        reply = raw.parse()
        record.update(
            request_id=raw.headers.get("x-request-id"),
            status=raw.status_code,
            answered_by=reply.model,
            finish_reason=reply.choices[0].finish_reason,
            prompt_tokens=reply.usage.prompt_tokens,
            completion_tokens=reply.usage.completion_tokens,
        )
        return reply
    except openai.APIStatusError as e:
        record.update(request_id=e.request_id, status=e.status_code, error_code=e.code)
        raise
    except openai.APIConnectionError:
        record.update(error_code="connection_error")
        raise
    finally:
        record["seconds"] = round(time.monotonic() - started, 2)
        log.info(json.dumps(record))
```

The record is built field by field. Nothing is logged because it happened to be on an object.

## Look up a request later

Given a request ID, ask what happened to it:

```bash
curl -s https://dicompute.ai/openai/v1/account/usage/requests/$REQUEST_ID \
  -H "Authorization: Bearer $DICOMPUTE_API_KEY"
```

The response covers the model, outcome, HTTP status, time, token counts, the amount charged and each dispatch attempt. That is usually enough to explain a failure or a charge without any patient data. Quote the ID when you ask for [help](/help).

## Close the side doors

Your own log statements are only one path for text to escape.

- **Error trackers.** Many capture local variables and request bodies. Turn that off for the code that builds prompts.
- **HTTP debug logging.** SDK and proxy debug modes can print full bodies. Keep them off in production.
- **Exceptions.** Do not attach the prompt to an error message.
- **Analytics and session replay.** Mask the chat box and the answer area.
- **Proxies.** Do not log request bodies.

## What DiCompute keeps

According to [privacy expectations](/docs/privacy-expectations), DiCompute's request logs record the account, model and token counts, never prompt text. By default, chat completions retain no prompt or completion content.

Two things can change that, so check them:

- Request trace capture is opt-in. Leave it off for patient-facing traffic.
- A deterministic request (`temperature: 0` or a `seed`, not streamed, no tools) can have its answer cached for a short time. Send the header `X-DiCo-Cache: no-store` to skip the cache.

None of this changes who processes the request. MedGemma runs on computers shared by DiCompute members, and whoever runs one can technically read what it serves. Send de-identified data only. The current [privacy policy](/privacy) says: "You may send de-identified health data to health models such as MedGemma. Do not send identifiable health data: names, dates of birth, record numbers, faces, addresses or other direct identifiers." Read it before you go live.

## Keep a review trail, separately

A clinical team may want to review real drafts. That is a different thing from logs. If you keep them, decide who can read them, how long they stay and how they are deleted, and store them in your own protected system, keyed by your trace ID.

Reviews matter because MedGemma is released under Google's [Health AI Developer Foundations terms](https://developers.google.com/health-ai-developer-foundations/terms): its output is not for diagnosis or treatment without proper validation.

For the header and error rules, see [API conventions](/docs/api-conventions).
