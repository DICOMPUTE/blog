---
title: "Add a health assistant to your app in 15 minutes"
description: "One Node and TypeScript route that sends a health question to MedGemma 2 on DiCompute and returns a safe, tidy JSON answer."
date: 2026-12-28
authors: [DiCompute team]
tags: [health, api, node, typescript, tutorial]
categories: [engineering]
cover: /blog-assets/blog/add-a-health-assistant-in-15-minutes/banner.webp
coverAlt: "Duotone editorial illustration: a tilted orbit ring around a solid point, with a second point travelling the ring, picked out in accent; a cyan accent on a deep ink field."
---

An app like [Shealth AI](https://shealth.ai) needs a model that can explain health questions in plain language. You do not have to host one. This guide adds a single server route that calls MedGemma 2 on DiCompute. Your web or mobile app then calls your route.

## Before you start

1. Sign in at [dicompute.ai](/) and add credit in Settings, Billing.
2. Create an API key, as described in [API keys](/docs/api-keys). It is shown once.
3. Community computers is on by default. If you turned it off, switch on **Allow community computers** in Settings, Privacy. MedGemma runs on computers shared by DiCompute members. Read [privacy expectations](/docs/privacy-expectations) first.

The model ID is `medgemma-2-e4b-it`. The price on 28 December is $0.05 per million input tokens and $0.20 per million output tokens. The [model page](/models/medgemma-2-e4b-it) shows the current price and availability.

## Install

You need Node 20 or later.

```bash
npm install express openai
npm install -D tsx
export DICOMPUTE_API_KEY="your key"
```

DiCompute speaks the OpenAI API, so the OpenAI SDK works with a different base URL.

## The route

Save this as `server.ts`.

```ts
import { randomUUID } from "node:crypto";
import express from "express";
import OpenAI from "openai";

const dicompute = new OpenAI({
  baseURL: "https://dicompute.ai/openai/v1",
  apiKey: process.env.DICOMPUTE_API_KEY,
  timeout: 90_000, // answers can take 50 seconds
});

const SYSTEM =
  "You are a health education assistant. Explain in plain language. " +
  "Do not diagnose or prescribe. Say when to see a clinician. " +
  "Keep the answer under 200 words.";

const app = express();
app.use(express.json({ limit: "16kb" }));

app.post("/api/health-chat", async (req, res) => {
  const question = String(req.body?.question ?? "").trim();
  if (!question || question.length > 2000) {
    res.status(400).json({ error: "Send a question of 1 to 2000 characters." });
    return;
  }

  try {
    const { data, request_id } = await dicompute.chat.completions
      .create(
        {
          model: "medgemma-2-e4b-it",
          max_tokens: 2000,
          messages: [
            { role: "system", content: SYSTEM },
            { role: "user", content: question },
          ],
        },
        { headers: { "Idempotency-Key": randomUUID() } },
      )
      .withResponse();

    const choice = data.choices[0];
    console.log(request_id, choice.finish_reason, data.usage?.total_tokens);

    if (!choice.message.content) {
      res.status(502).json({ error: "No answer was produced. Please try again." });
      return;
    }
    res.json({
      answer: choice.message.content,
      truncated: choice.finish_reason === "length",
      notice: "General information, not a diagnosis.",
    });
  } catch (err) {
    if (err instanceof OpenAI.APIError) {
      console.error(err.requestID, err.status, err.code);
      const busy = err.status === 429 || (err.status ?? 0) >= 500;
      res.status(busy ? 503 : 500).json({
        error: busy ? "The assistant is busy. Try again shortly." : "Something went wrong.",
      });
      return;
    }
    throw err;
  }
});

app.listen(3000, () => console.log("listening on http://localhost:3000"));
```

## Run it

```bash
npx tsx server.ts
```

In a second terminal:

```bash
curl -s http://localhost:3000/api/health-chat \
  -H 'Content-Type: application/json' \
  -d '{"question":"What does an HbA1c of 7.8% mean?"}'
```

The reply is JSON with `answer`, `truncated` and `notice`. Expect to wait. In DiCompute's tests on 28 December, full MedGemma 2 answers took 20 to 50 seconds.

## Why the code looks like this

- **`max_tokens: 2000`.** The model thinks before it answers, and the thinking counts against the limit. In the same tests, a limit of 700 cut off most answers.
- **A short system message.** It sets the tone and the boundaries. It reduces bad answers but cannot guarantee they never happen.
- **A 90 second timeout.** The SDK's default is much longer than a user will wait.
- **An `Idempotency-Key`.** The SDK retries some failures by itself. With the same key, a retried request is not run and charged twice. See [idempotency](/docs/idempotency).
- **A log line with no health data.** It records the request ID, why the model stopped and the token count. Quote the request ID if you need help.

## Errors you may meet

| Status from DiCompute | Meaning | What to do |
| --- | --- | --- |
| `401` | Wrong or missing key | Check the environment variable |
| `402` | Not enough credit, or a spend cap | Add credit. Do not retry on a timer |
| `403` `community_consent_required` | The account turned Community computers off | Turn them on in Settings, Privacy |
| `404` `model_not_found` | Wrong ID, or no computer is serving the model | Check the model list, then retry later |
| `429` | A rate limit, or capacity is full | Wait for `retry-after` |

The [rate limits page](/docs/rate-limits) lists every scope.

## Before real users arrive

This route has no sign-in and no rate limit. Anyone who can reach it can spend your credit. Put your own authentication and per-user limits in front of it.

Remove names, dates of birth and record numbers before the question leaves your server. Whoever runs the computer that serves a request can technically read it.

MedGemma is offered under Google's [Health AI Developer Foundations terms](https://developers.google.com/health-ai-developer-foundations/terms). Its output is not for diagnosis or treatment without proper validation. Say so in your app, and keep a clinician in the loop for anything that affects care.

To check your key and balance setup step by step, see the [quickstart](/docs/quickstart).
