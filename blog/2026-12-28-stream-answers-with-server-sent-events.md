---
title: "Stream answers to a web page from your own server"
description: "An Express route that turns a MedGemma 2 stream into simple server-sent events, so the browser shows progress and never sees your key."
date: 2026-12-28
authors: [DiCompute team]
tags: [streaming, frontend, node, health, tutorial]
categories: [engineering]
cover: /blog-assets/blog/stream-answers-with-server-sent-events/banner.webp
coverAlt: "Duotone editorial illustration: four ascending steps, the highest picked out in accent; a cyan accent on a deep ink field."
---

MedGemma 2 thinks before it answers, so a full reply takes a while. In DiCompute's tests on 28 December it took 20 to 50 seconds, with the first streamed byte after about 0.6 seconds. Streaming lets your page show that work has started.

This post has your server read DiCompute's stream and send the browser a smaller one of its own, with four events: `thinking`, `token`, `done` and `error`.

## Why not call the API from the page

A key in browser code is a key anyone can copy and spend. DiCompute's chat route also sends no CORS headers, so a browser cannot call it from your site. The key stays on your server.

## The server

Install the packages with `npm install express openai` and `npm install -D tsx`. Set `DICOMPUTE_API_KEY` from an [API key](/docs/api-keys). MedGemma runs on members' computers. Community computers is on by default; if you turned it off, switch on **Allow community computers** in Settings, Privacy. Save this as `server.ts` and run `npx tsx server.ts`.

```ts
import express from "express";
import OpenAI from "openai";

const dicompute = new OpenAI({
  baseURL: "https://dicompute.ai/openai/v1",
  apiKey: process.env.DICOMPUTE_API_KEY,
});

const app = express();
app.use(express.json({ limit: "16kb" }));
app.use(express.static("public"));

app.post("/api/stream", async (req, res) => {
  const question = String(req.body?.question ?? "").trim();
  if (!question || question.length > 2000) {
    res.status(400).json({ error: "Send a question of 1 to 2000 characters." });
    return;
  }

  res.writeHead(200, {
    "Content-Type": "text/event-stream",
    "Cache-Control": "no-cache, no-transform",
    "X-Accel-Buffering": "no", // stops nginx from buffering the stream
  });
  res.flushHeaders();

  const send = (event: string, data: object) =>
    res.write(`event: ${event}\ndata: ${JSON.stringify(data)}\n\n`);

  const abort = new AbortController();
  res.on("close", () => abort.abort()); // the reader left: stop generating
  const heartbeat = setInterval(() => res.write(": ping\n\n"), 15_000);

  try {
    const stream = await dicompute.chat.completions.create(
      {
        model: "medgemma-2-e4b-it",
        max_tokens: 2000,
        stream: true,
        messages: [{ role: "user", content: question }],
      },
      { signal: abort.signal },
    );

    let thinking = false;
    let answered = false;
    let finish: string | null = null;

    for await (const chunk of stream) {
      const choice = chunk.choices?.[0];
      if (!choice) continue; // the usage chunk has no choices

      const delta = choice.delta as { content?: string; reasoning?: string; reasoning_content?: string };
      if ((delta.reasoning || delta.reasoning_content) && !thinking) {
        thinking = true;
        send("thinking", {});
      }
      if (delta.content) {
        answered = true;
        send("token", { text: delta.content });
      }
      finish = choice.finish_reason ?? finish;
    }

    if (abort.signal.aborted) return;
    if (!answered) send("error", { message: "No answer was produced. Please try again." });
    else send("done", { truncated: finish !== "stop" });
  } catch (err) {
    if (abort.signal.aborted) return;
    console.error(err instanceof OpenAI.APIError ? `${err.status} ${err.code} ${err.requestID}` : err);
    send("error", { message: "The assistant is busy. Please try again." });
  } finally {
    clearInterval(heartbeat);
    res.end();
  }
});

app.listen(3000, () => console.log("listening on http://localhost:3000"));
```

## The browser

`EventSource` can only send `GET` requests. A health question does not belong in a URL, so use `fetch` and read the body. Save this as `public/client.js`.

```js
export async function ask(question, handlers, signal) {
  const res = await fetch("/api/stream", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ question }),
    signal,
  });
  if (!res.ok || !res.body) throw new Error(`Request failed: ${res.status}`);

  const reader = res.body.pipeThrough(new TextDecoderStream()).getReader();
  let buffer = "";
  let finished = false;

  for (;;) {
    const { value, done } = await reader.read();
    if (done) break;
    buffer += value;

    const frames = buffer.split("\n\n");
    buffer = frames.pop(); // keep the unfinished frame

    for (const frame of frames) {
      const event = /^event: (.*)$/m.exec(frame)?.[1];
      const data = /^data: (.*)$/m.exec(frame)?.[1];
      if (!event || !data) continue; // a ": ping" comment
      if (event === "done" || event === "error") finished = true;
      handlers[event]?.(JSON.parse(data));
    }
  }
  if (!finished) handlers.error?.({ message: "The connection dropped." });
}
```

Use it from a page in `public/`, with `<script type="module">`:

```js
import { ask } from "./client.js";

const output = document.querySelector("#answer");
const status = document.querySelector("#status");
const controller = new AbortController(); // controller.abort() is your Stop button

await ask("Why fast before a blood test?", {
  thinking: () => (status.textContent = "Thinking..."),
  token: ({ text }) => (output.textContent += text),
  done: ({ truncated }) =>
    (status.textContent = truncated ? "The answer was cut short." : "Not a diagnosis."),
  error: ({ message }) => (status.textContent = message),
}, controller.signal);
```

Answers often contain Markdown. `textContent` shows it as raw text, which is safe. If you render it, use a library that sanitises the result.

## Details that matter

- **Guard `choices`.** Some frames from DiCompute carry no `choices`, only usage or a request receipt. The `?.` keeps the loop alive.
- **Do not show the thinking.** It arrives in a separate field from the answer. The server only tells the page that it started.
- **Keep `max_tokens` high.** Thinking counts against it. At 700, most test answers were cut off.
- **Send a heartbeat.** A comment line every 15 seconds keeps proxies from closing a quiet connection. The client ignores it.
- **Turn off buffering.** Compression or proxy buffering can hold the whole stream back. If tokens arrive all at once, look there first.
- **Handle Stop.** When the reader leaves, the server aborts its request. DiCompute can keep generating for a short grace period, 30 seconds by default, and you pay for what was delivered. See the [migration guide](/docs/migration).
- **Do not resume.** A retry is a new request and a new charge. Keep the partial text, mark it incomplete and let the user decide. Streaming requests do not accept an `Idempotency-Key`.

## Before you ship

Add sign-in and a per-user limit to `/api/stream`. Remove identifying details from the question, because whoever runs the computer serving it can technically read it. See [privacy expectations](/docs/privacy-expectations).

MedGemma falls under Google's [Health AI Developer Foundations terms](https://developers.google.com/health-ai-developer-foundations/terms). Its answers are not for diagnosis or treatment without proper validation. Keep that notice next to the answer, not only in your terms page.
