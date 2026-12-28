---
title: "How to build a health companion app on DiCompute"
description: "An architecture for apps like Shealth AI: the app talks to your server, your server talks to DiCompute. Safety wording, emergency redirects, streaming and errors."
date: 2026-12-28
authors: [DiCompute team]
tags: [health, api, models, streaming, tutorial]
categories: [product]
cover: /blog-assets/blog/health-companion-app-architecture/banner.webp
coverAlt: "Duotone editorial illustration: a tilted orbit ring around a solid point, with a second point travelling the ring, picked out in accent; an amber accent on a deep ink field."
---

A health companion answers everyday questions: what a lab value means, what to ask a doctor, how a medicine is usually taken. [Shealth AI](https://shealth.ai) lists a health companion among its products. Here is how an app like that could be built on DiCompute. It is a pattern, not a description of Shealth's own system.

## Three parts, one rule

1. **The app** shows the chat. It holds no API key.
2. **Your server** signs users in, checks each message, removes identifying details and calls DiCompute.
3. **DiCompute** routes the request to a computer serving the model and streams the answer back.

The rule: the app never calls DiCompute directly. A key inside a phone app or web page can be copied, and your server is where the safety checks live. See [API keys](/docs/api-keys).

## Check for emergencies before calling the model

A model that takes many seconds to answer is the wrong tool for someone in danger. Check the message on your server first and reply at once with fixed text.

```ts
const URGENT = [/chest pain/i, /can'?t breathe/i, /suicid/i, /overdose/i, /stroke/i];

export const URGENT_REPLY =
  "This may be an emergency. Call your local emergency number now, " +
  "or go to the nearest emergency department. This app cannot help with emergencies.";

export const isUrgent = (text: string) => URGENT.some((re) => re.test(text));
```

This list is only a starting point. Word matching misses things and raises false alarms. Have clinicians write it, cover your users' languages, and add crisis line numbers for your country. Keep the emergency advice visible on the chat screen too.

## Stream the answer

```ts
import OpenAI from "openai";

const dicompute = new OpenAI({
  baseURL: "https://dicompute.ai/openai/v1",
  apiKey: process.env.DICOMPUTE_API_KEY,
  timeout: 120_000,
});

const SYSTEM =
  "You give general health information in plain language. You do not diagnose " +
  "or prescribe. Say when you are unsure and when to see a clinician. " +
  "If the message suggests an emergency, say to call emergency services first.";

export async function* answer(question: string) {
  if (isUrgent(question)) {
    yield URGENT_REPLY;
    return;
  }
  const stream = await dicompute.chat.completions.create({
    model: "medgemma-2-e4b-it",
    max_tokens: 2000,
    stream: true,
    messages: [
      { role: "system", content: SYSTEM },
      { role: "user", content: question },
    ],
  });
  for await (const chunk of stream) {
    const choice = chunk.choices[0];
    if (choice?.delta?.content) yield choice.delta.content;
    if (choice?.finish_reason === "length") yield "\n\n(This answer was cut off.)";
  }
}
```

Forward the pieces to the app as server-sent events. Show a "working on it" state until the first text of the answer arrives. In DiCompute's tests on 28 December, the first streamed byte came in about 0.6 seconds and full answers took 20 to 50 seconds. A first byte is not the same as the first word of the answer.

A system prompt guides a model. It does not guarantee behaviour. Test it with hard questions before release.

## Say what the app is

Put short wording near the input box, not only in the terms:

> This gives general information, not medical advice. It can be wrong. Talk to a clinician about your own health. In an emergency, call your local emergency number.

MedGemma is released under Google's [Health AI Developer Foundations terms](https://developers.google.com/health-ai-developer-foundations/terms). Its output is not for diagnosis or treatment without proper validation. If you offer it to others through your app, the terms also ask you to pass on their use restrictions.

## Plan for errors and limits

- `model_not_found` or `model_warming` (no computer free yet): wait and retry. For text, `medgemma-4b-it` is an alternative. Test it separately, as it is a different model.
- `insufficient_quota`: the account is out of credit. Alert your team.
- `community_consent_required`: the account turned Community computers off. Turn them on in Settings, Privacy.
- `429`: wait for the time in the `retry-after` header. See [rate limits](/docs/rate-limits).

## Privacy

MedGemma runs on computers shared by DiCompute members. Whoever runs one can technically read the request. Send only what the answer needs. Strip names, contact details and record numbers, and do not send a whole health history by default. Tell users where their words go. [Privacy expectations](/docs/privacy-expectations) explains what DiCompute keeps.

Start with the [quickstart](/docs/quickstart) and check live availability on the [model page](/models/medgemma-2-e4b-it).
