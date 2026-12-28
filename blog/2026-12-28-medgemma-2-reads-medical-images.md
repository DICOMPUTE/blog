---
title: "MedGemma 2 is live: medical images and health questions on DiCompute"
description: "MedGemma 2 E4B now reads X-rays, skin photos and lab reports and answers health questions, in the web chat and through the OpenAI-compatible API. How to start, and the limits to know."
date: 2026-12-28
authors: [DiCompute team]
tags: [models, health, vision, api, chat]
categories: [product]
cover: /blog-assets/blog/medgemma-2-reads-medical-images/banner.webp
coverAlt: "Duotone editorial illustration: a tilted orbit ring around a solid point, with a second point travelling the ring, picked out in accent; an amber accent on a deep ink field."
---

MedGemma 2 E4B is now live on DiCompute with image input turned on. It is Google's open medical model: it describes medical images and explains health questions in plain language. You can use it in the web chat with no code, or through the same OpenAI-compatible API as every other model here.

This post is for health teams who want to try it end to end: what it does, how to connect, how to get good answers, and where its limits are.

## What you can use

| Model | Model ID | Reads images | Status on 28 December |
| --- | --- | --- | --- |
| MedGemma 2 E4B | `medgemma-2-e4b-it` | Yes | Live, the recommended health model |
| MedGemma 2 26B | `medgemma-2-26b-a4b-it` | Yes | Coming: not offered until a provider serves it |
| MedGemma 4B | `medgemma-4b-it` | No | Live, for text questions |

Prices, context length and live availability are on each [model page](/models/medgemma-2-e4b-it) and in the [model list](/models). Typical uses: describing a chest X-ray, a skin or retina photo, or a scan; reading a photographed lab report; and explaining symptoms, medicines and lab values.

## Before you start

1. Sign in or create an account at [dicompute.ai](/).
2. Add credit in Settings, Billing.
3. For the API, create a key as described in [API keys](/docs/api-keys). It is shown once, so store it in a secret store.
4. MedGemma runs on computers shared by DiCompute members. Community computers is on by default. If you turned it off, switch on **Allow community computers** in Settings, Privacy. [Privacy expectations](/docs/privacy-expectations) explains what that means.

## Try it in the web chat

1. Open the chat and pick **MedGemma 2 E4B** in the model picker.
2. Attach a JPEG or PNG image, or drag it into the message box. One image per message gives the clearest answer.
3. Ask, for example: "Describe this chest X-ray and what a clinician would check next."

MedGemma 2 thinks before it answers, so replies take a few seconds longer than a general chat model. The thinking is shown separately above the answer.

## Connect through the API

The base URL is `https://dicompute.ai/openai/v1`, your key is a Bearer token, and the model ID is `medgemma-2-e4b-it`. Any OpenAI SDK works by changing the base URL; the [quickstart](/docs/quickstart) covers the basics.

A text question:

```bash
curl -s https://dicompute.ai/openai/v1/chat/completions \
  -H "Authorization: Bearer $DICOMPUTE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "medgemma-2-e4b-it",
    "max_tokens": 2000,
    "messages": [{"role": "user", "content": "Explain an HbA1c of 7.8% in plain language."}]
  }'
```

An image, in Python. The image goes in the message as a base64 data URL next to the text, as described in [vision](/docs/vision):

```python
import base64
from openai import OpenAI

client = OpenAI(base_url="https://dicompute.ai/openai/v1", api_key="<your key>")

with open("chest-xray.jpg", "rb") as f:
    image = base64.b64encode(f.read()).decode()

reply = client.chat.completions.create(
    model="medgemma-2-e4b-it",
    max_tokens=2000,
    messages=[{
        "role": "user",
        "content": [
            {"type": "text", "text": "Describe this chest X-ray and what a clinician would check next."},
            {"type": "image_url", "image_url": {"url": f"data:image/jpeg;base64,{image}"}},
        ],
    }],
)
print(reply.choices[0].message.content)
```

The response's `model` field names the model that answered. When a `reasoning` field is present, it holds the model's thinking; show your users `content`.

## Getting good answers

- **Set `max_tokens` to 2000.** A low limit can end the reply while the model is still thinking, leaving `content` empty with `finish_reason: "length"`.
- **Send one image, cropped to what matters**, at most about 1024 pixels on the long side.
- **Say what the image is**: "adult PA chest X-ray", "dermoscopy photo of a forearm lesion".
- **Ask for findings, not a verdict**: "describe the findings and what a clinician would check next" works better than "is this cancer?"
- **Remove identifying details first**: names, dates of birth, record numbers, and faces where they are not needed.

## Limits to know

- **It does not make clinical decisions.** MedGemma is released under Google's [Health AI Developer Foundations terms](https://developers.google.com/health-ai-developer-foundations/terms), and its output is not meant for diagnosis or treatment without proper validation. Use it to describe, explain and draft; a qualified clinician decides.
- **Capacity is growing.** MedGemma 2 is served by providers who share their computers, and only a few serve it so far. If a request returns `model_not_found` (no computer is serving it right now) or `model_warming`, wait a minute and retry. For text questions, `medgemma-4b-it` is an alternative.
- **Privacy.** Whoever runs the computer that serves a request can technically read it. Send de-identified data only, and read [privacy expectations](/docs/privacy-expectations) before using it with real cases.

## Help us grow it

If you have an Apple Silicon Mac or a GPU with spare memory, you can serve MedGemma 2 from the desktop app's Share compute screen. MedGemma 2 26B in particular has no providers yet. Questions and problems go to [help](/help); what shipped and when is in the [changelog](/changelog).
