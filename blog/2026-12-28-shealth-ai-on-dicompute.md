---
title: "How Shealth AI runs MedGemma 2 on DiCompute"
description: "Shealth AI's health companion and imaging sandbox call MedGemma 2 through DiCompute's OpenAI-compatible API. The setup end to end: keys, streaming chat, images, errors and privacy."
date: 2026-12-28
authors: [DiCompute team]
tags: [health, models, vision, api, case-study]
categories: [product]
cover: /blog-assets/blog/shealth-ai-on-dicompute/banner.webp
coverAlt: "Duotone editorial illustration: a tilted orbit ring around a solid point, with a second point travelling the ring, picked out in accent; an amber accent on a deep ink field."
---

[Shealth AI](https://shealth.ai) builds AI tools for healthcare: a health companion, an imaging sandbox and tools for clinical research. Its models run on DiCompute. This post shows the setup end to end, so the Shealth team and anyone building a similar health app can repeat it.

The model is MedGemma 2 E4B (`medgemma-2-e4b-it`), Google's open medical model, which [went live on DiCompute](/blog/medgemma-2-reads-medical-images) with image input today. Shealth's app talks to it through DiCompute's OpenAI-compatible API, so no model hosting is needed on Shealth's side.

## How the pieces fit

1. A user asks a question or uploads an image in a Shealth AI app.
2. Shealth's own server removes identifying details and calls `https://dicompute.ai/openai/v1/chat/completions` with Shealth's DiCompute key.
3. DiCompute routes the request to a computer that serves MedGemma 2 and streams the answer back.
4. Shealth's server passes the answer to the app, with its own safety wording around it.

The key never reaches the browser or the phone. Every request goes through Shealth's server, which is also where de-identification, logging and rate limits live.

## Set up the account

1. Create the account at [dicompute.ai](/) and add credit in Settings, Billing.
2. Create one API key per environment (development, staging, production), as described in [API keys](/docs/api-keys), and keep each in the server's secret store.
3. Community computers is on by default. If you turned it off, switch on **Allow community computers** in Settings, Privacy. MedGemma runs on computers shared by DiCompute members; [privacy expectations](/docs/privacy-expectations) explains what that means.

## Streaming chat for the companion

A health companion should show text as it arrives. MedGemma 2 thinks before it answers, so streaming also lets the app show that work is under way. With the OpenAI Node SDK, on Shealth's server:

```ts
import OpenAI from "openai";

const dicompute = new OpenAI({
  baseURL: "https://dicompute.ai/openai/v1",
  apiKey: process.env.DICOMPUTE_API_KEY,
});

export async function* askHealthQuestion(question: string) {
  const stream = await dicompute.chat.completions.create({
    model: "medgemma-2-e4b-it",
    max_tokens: 2000,
    stream: true,
    messages: [{ role: "user", content: question }],
  });
  for await (const chunk of stream) {
    const text = chunk.choices?.[0]?.delta?.content;
    if (text) yield text;
  }
}
```

Keep `max_tokens` at 2000. The model's thinking counts against it, and a lower limit can end the reply before the answer starts. Show users the `content` stream only; the thinking arrives in a separate `reasoning` field.

## Images for the imaging sandbox

Images go in the message as a base64 data URL next to the text, as described in [vision](/docs/vision). One image per request, cropped to what matters and at most about 1024 pixels on the long side, gives the clearest description.

```ts
import { readFile } from "node:fs/promises";

export async function describeImage(path: string, kind: string) {
  const image = (await readFile(path)).toString("base64");
  const reply = await dicompute.chat.completions.create({
    model: "medgemma-2-e4b-it",
    max_tokens: 2000,
    messages: [{
      role: "user",
      content: [
        { type: "text", text: `This is ${kind}. Describe the findings and what a clinician would check next.` },
        { type: "image_url", image_url: { url: `data:image/jpeg;base64,${image}` } },
      ],
    }],
  });
  return reply.choices[0].message.content;
}
```

Telling the model what the image is ("an adult PA chest X-ray", "a dermoscopy photo") and asking for findings rather than a verdict both help.

## Handling errors

| Error code | What it means | What Shealth's server does |
| --- | --- | --- |
| `model_not_found` (404) or `model_warming` (503) | No computer serving MedGemma 2 is free, or it is still loading | Retry after a few seconds; for text, try `medgemma-4b-it` |
| `insufficient_quota` | The account is out of credit | Alert the team; show users a "try again later" message |
| `community_consent_required` | The account turned Community computers off | Turn them on in Settings, Privacy |
| `finish_reason: "length"` | The reply ran out of tokens | Raise `max_tokens` |

Log the response `id` (it starts with `chatcmpl-req_`) with each request, so a problem can be traced without storing the question itself.

## What to know before going live

- **It is a tool for clinicians and for health education, not a diagnosis.** MedGemma is released under Google's [Health AI Developer Foundations terms](https://developers.google.com/health-ai-developer-foundations/terms): its output is not meant for diagnosis or treatment without proper validation. In DiCompute's own tests, it described simple images well (a normal chest X-ray, a skin lesion, a lab report) but missed harder findings such as a fracture. Show its image descriptions as a draft for a clinician.
- **Answers take time.** A full answer usually takes 20 to 50 seconds because the model thinks first. Stream it, and show progress.
- **Privacy depends on what you send.** Requests run on computers shared by DiCompute members, and whoever runs a computer can technically read what it serves. Send de-identified data only, and say so in the app's own privacy notice.
- **Capacity is growing.** Only a few providers serve MedGemma 2 so far. Build in retries, and check live availability on the [model page](/models/medgemma-2-e4b-it).

Questions go to [help](/help), and new models and changes are in the [changelog](/changelog).
