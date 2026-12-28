---
title: "AI answers in mobile apps: keep the key on your server"
description: "A job-and-poll pattern for slow answers on phones, with your own sign-in, per-user limits and timeouts in front of DiCompute."
date: 2026-12-28
authors: [DiCompute team]
tags: [mobile, api, security, health, typescript]
categories: [engineering]
cover: /blog-assets/blog/ai-answers-in-mobile-apps/banner.webp
coverAlt: "Duotone editorial illustration: a rounded gateway arch drawn in outline, a single accent block resting on its crown; a cyan accent on a deep ink field."
---

A phone is a hard place to wait for an AI answer. The user locks the screen, switches apps or walks into a lift. MedGemma 2 took 20 to 50 seconds for a full answer in DiCompute's tests on 28 December. This post shows a pattern that survives that.

## Never ship the key in the app

Anything inside an app package can be extracted. Hiding or encoding the key only slows someone down, because the app has to use it in the end. A leaked key spends your credit.

So the app talks to your backend, and your backend talks to DiCompute. Your server then controls who can ask, how often, which model answers and how much text comes back. It can also remove identifying details.

## Ask, then poll

One long request is fragile on a mobile network. Split it in two:

1. The app posts a question and gets an ID at once.
2. Your server calls DiCompute in the background.
3. The app checks the ID every few seconds until the answer is ready.

If the connection drops, the next check picks the answer up. The question is not sent to the model again.

## The backend

Install `express` and `openai`, set `DICOMPUTE_API_KEY` from an [API key](/docs/api-keys). Community computers is on by default; if you turned it off, switch on **Allow community computers** in Settings, Privacy. To try it, also set `DEMO_SESSION_TOKEN` to any test string and run the file with `tsx`.

```ts
import { randomUUID } from "node:crypto";
import express from "express";
import OpenAI from "openai";

const dicompute = new OpenAI({
  baseURL: "https://dicompute.ai/openai/v1",
  apiKey: process.env.DICOMPUTE_API_KEY,
  timeout: 100_000,
  maxRetries: 2,
});

type Job = { owner: string; status: "working" | "done" | "failed"; answer?: string };
const jobs = new Map<string, Job>(); // use a database in production
const recent = new Map<string, number[]>(); // and a shared store for limits

// Replace with your real session or token check. Return a stable, opaque user id.
function userIdFrom(req: express.Request): string | null {
  const token = req.get("authorization")?.replace(/^Bearer /, "");
  return token && token === process.env.DEMO_SESSION_TOKEN ? "user-1" : null;
}

function allow(userId: string, perMinute = 5): boolean {
  const now = Date.now();
  const hits = (recent.get(userId) ?? []).filter((t) => now - t < 60_000);
  const ok = hits.length < perMinute;
  if (ok) hits.push(now);
  recent.set(userId, hits);
  return ok;
}

async function run(job: Job, id: string, question: string) {
  try {
    const reply = await dicompute.chat.completions.create(
      {
        model: "medgemma-2-e4b-it",
        max_tokens: 2000,
        user: job.owner,
        messages: [{ role: "user", content: question }],
      },
      { headers: { "Idempotency-Key": id } },
    );
    const answer = reply.choices[0].message.content;
    Object.assign(job, answer ? { status: "done", answer } : { status: "failed" });
  } catch (err) {
    console.error(id, err instanceof OpenAI.APIError ? `${err.status} ${err.code}` : err);
    job.status = "failed";
  }
}

const app = express();
app.use(express.json({ limit: "16kb" }));

app.post("/v1/questions", (req, res) => {
  const userId = userIdFrom(req);
  if (!userId) return void res.sendStatus(401);
  const question = String(req.body?.question ?? "").trim();
  if (!question || question.length > 2000) return void res.sendStatus(400);
  if (!allow(userId)) return void res.set("Retry-After", "60").sendStatus(429);

  const id = randomUUID();
  const job: Job = { owner: userId, status: "working" };
  jobs.set(id, job);
  void run(job, id, question);
  res.status(202).json({ id });
});

app.get("/v1/questions/:id", (req, res) => {
  const job = jobs.get(req.params.id);
  if (!job || job.owner !== userIdFrom(req)) return void res.sendStatus(404);
  res.json({ status: job.status, answer: job.answer });
});

app.listen(3000, () => console.log("listening on http://localhost:3000"));
```

## The app side

This uses only `fetch`, so it fits a TypeScript app such as React Native. In Swift or Kotlin, follow the same two calls.

```ts
const sleep = (ms: number) => new Promise((r) => setTimeout(r, ms));

export async function askAssistant(baseUrl: string, session: string, question: string) {
  const headers = { Authorization: `Bearer ${session}`, "Content-Type": "application/json" };

  const created = await fetch(`${baseUrl}/v1/questions`, {
    method: "POST",
    headers,
    body: JSON.stringify({ question }),
  });
  if (created.status === 429) throw new Error("Too many questions. Wait a minute.");
  if (!created.ok) throw new Error(`Could not send the question (${created.status}).`);
  const { id } = (await created.json()) as { id: string };

  const deadline = Date.now() + 120_000;
  while (Date.now() < deadline) {
    await sleep(3000);
    // A failed poll is normal on mobile networks. Try again on the next turn.
    const res = await fetch(`${baseUrl}/v1/questions/${id}`, { headers }).catch(() => null);
    if (!res?.ok) continue;
    const job = (await res.json()) as { status: string; answer?: string };
    if (job.status === "done") return job.answer!;
    if (job.status === "failed") break;
  }
  throw new Error("No answer this time. Please try again.");
}
```

## Limits and timeouts

**Per user.** The example allows five questions a minute per user. Your DiCompute account has its own limits, shared by all your users, so one busy user should not use them all. The [rate limits page](/docs/rate-limits) explains them.

The request also sends an opaque user ID in `user`. DiCompute can cap spend and rate per end user on a key with it, as [API keys](/docs/api-keys) describes. Never put an email address or a name there.

**Timeouts.** The server waits up to 100 seconds per attempt, and the SDK may retry. The app gives up after two minutes. Pick your own numbers, but keep the app's wait well above 50 seconds.

**No double charges.** The job ID doubles as the `Idempotency-Key`. A retry with the same key does not run the question again. See [idempotency](/docs/idempotency).

**Errors.** The app sees only `done` or `failed`. Your log keeps the status and code. Watch for `402`, which means credit or a spend cap, and `403` `community_consent_required`, which means the account turned Community computers off.

## Before production

The example keeps jobs and limits in memory. They vanish on restart and do not work across several servers. Use a database, delete old answers and replace the demo token with your real sign-in. Send a push notification when a job finishes if users are likely to leave.

## Health data

Whoever runs the computer that serves a request can technically read it. Send de-identified data only, and tell your users. See [privacy expectations](/docs/privacy-expectations).

MedGemma is provided under Google's [Health AI Developer Foundations terms](https://developers.google.com/health-ai-developer-foundations/terms). It is not for diagnosis or treatment without proper validation. Show that on the answer screen, and give users a clear way to reach a clinician.
