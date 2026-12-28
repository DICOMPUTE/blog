---
title: "Controlling the cost of a health AI feature: tokens, limits and caps"
description: "How tokens are billed, why max_tokens matters more with a thinking model, how to read live prices, and which spend limits to set before launch."
date: 2026-12-28
authors: [DiCompute team]
tags: [billing, costs, health, api]
categories: [engineering]
cover: /blog-assets/blog/control-health-ai-costs/banner.webp
coverAlt: "Duotone editorial illustration: ruled ledger lines crossed by small tally groups, one group picked out in accent; a cyan accent on a deep ink field."
---

You can control the cost of a model feature with four things: what you send, how long the reply may be, how often it is called, and a hard stop when something goes wrong. Here is each one for MedGemma on DiCompute.

## Read the live prices

Prices come from the public model list, with no key needed:

```bash
curl -s https://dicompute.ai/openai/v1/models \
  | jq '.data[] | select(.id | startswith("medgemma")) | {id, pricing, context_length}'
```

Prices are in micro-USD per million tokens, so `50000` means $0.05. On 28 December the list showed:

| Model ID | Input per million tokens | Output per million tokens | Context |
| --- | --- | --- | --- |
| `medgemma-2-e4b-it` | $0.05 | $0.20 | 32,768 |
| `medgemma-4b-it` | $0.05 | $0.20 | 131,072 |

Read the list again before you budget. The [pricing page](/pricing) shows the same information.

## Price a request before sending it

The estimate endpoint takes a model and two token counts:

```bash
curl -s https://dicompute.ai/openai/v1/estimate \
  -H "Content-Type: application/json" \
  -d '{"model":"medgemma-2-e4b-it","input_tokens":1500,"output_tokens":2000}'
```

On 28 December this returned an estimate of 475 micro-USD, or $0.000475. At that size, 100,000 requests come to $47.50. Real usage differs, so measure your own prompts. Every charged request has a minimum of $0.0001.

Images count as input tokens. When a model publishes no per-image figure, the platform assumes 1,024 tokens per image for its estimate, as [vision](/docs/vision) explains. The final charge uses the `usage.prompt_tokens` in the response.

## max_tokens and thinking

MedGemma 2 thinks before it answers. The thinking counts as output tokens and counts against `max_tokens`. This changes the usual advice to keep the limit low.

In DiCompute's tests on 28 December, most answers were cut off at `max_tokens` 700. You pay for those tokens and get nothing useful: `content` can be empty, with `finish_reason` set to `length`. Then you pay again for the retry. Use 2000.

A higher limit does not by itself cost more. Before the model runs, DiCompute holds a worst-case amount based on `max_tokens`. When the request ends, you are charged for the tokens used and the rest is released. A very high limit can get a request refused with a 402 when the balance is low, even if the real answer would have been cheap.

Track two numbers from every response:

- `usage.completion_tokens`, to see how much room answers need.
- the share of replies with `finish_reason: "length"`, which should stay near zero.

## Spend less on input

- Send the fields the question needs, not the whole patient record. This is better for privacy too.
- Do not resend a long chat history every turn. Keep the recent turns and a short summary.
- Ask for a short format, such as "findings, then what a clinician would check next".
- Send one image, cropped to what matters.
- Do not call the model for things code can do, such as checking whether a lab value is inside its reference range.

## Set the stops

Put these in place before real users arrive.

**A cap per key.** Create one key for each environment in [Settings, Keys](/settings/keys), and give each a spend cap. A cap can be lifetime or reset daily, weekly or monthly. Past it, requests are refused with a 402 and `spend_cap_exceeded`. See [API keys](/docs/api-keys).

**A reply ceiling per key.** A key can carry a maximum `max_tokens`, set through the keys API with `request_policy: {"max_tokens_ceiling": 2000}`. A bug that asks for far more is lowered to the ceiling. Do not set it under 2000 for MedGemma 2.

**A limit for the whole account.** [Settings, Billing](/settings/billing) has an account spend cap, on top of any key caps. Past it, requests are refused with `account_spend_limit_exceeded`.

**Warnings before the wall.** Billing also has a low-balance alert and usage alerts for daily tokens or requests. Settings, Notifications has an unusual-spend alert. Alerts only warn. Caps block.

**Auto-reload** adds credit when the balance runs low. It needs a monthly cap, so set one you are comfortable with.

A cap stops the feature for everyone, so decide what your app shows when it is reached. Also limit each of your own users on your server, so one person or one loop cannot spend the whole budget.

## Watch what you spend

[Settings, Usage](/settings/usage) charts spend, requests and tokens, with breakdowns by key and model. Compare it with your own count of user questions. If cost per question climbs, look for longer histories, retries and cut-off answers first.

Cost is only one side. MedGemma is released under Google's [Health AI Developer Foundations terms](https://developers.google.com/health-ai-developer-foundations/terms), so budget for clinical validation and human review too. Its output is not for diagnosis or treatment without it. Whoever runs the computer that serves a request can technically read it, so send de-identified data only.

Details of holds, refunds and caps are in the [billing docs](/docs/billing).
