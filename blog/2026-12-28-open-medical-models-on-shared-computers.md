---
title: "Open medical models on shared computers: the trade-offs"
description: "Why a health AI company like Shealth AI might run MedGemma on DiCompute, and what it gives up: cost, openness, privacy limits, capacity and licence terms."
date: 2026-12-28
authors: [DiCompute team]
tags: [health, models, privacy, pricing]
categories: [product]
cover: /blog-assets/blog/open-medical-models-on-shared-computers/banner.webp
coverAlt: "Duotone editorial illustration: a single path splitting in two at a small accent node; an amber accent on a deep ink field."
---

[Shealth AI](https://shealth.ai), a health AI company, uses DiCompute's API to run MedGemma 2. Why might a company like that choose this route, and what should it weigh first?

The reasons below are ones any health team could have. They are not a statement of Shealth's own reasoning.

## Cost

[MedGemma 2 E4B](/models/medgemma-2-e4b-it) is listed at $0.05 per million input tokens and $0.20 per million output tokens. An answer that uses all of a 2000-token limit costs $0.0004 in output. A thousand such answers cost $0.40, plus input.

There is no server to rent and no model to host. That matters most while a product is small or its traffic comes in bursts.

The limit of the argument: price per token is only one cost. Review by clinicians, testing and compliance are likely to cost far more.

## An open model

MedGemma's weights are published. A team can read the model card, run the same model on its own hardware and compare. If it later moves in house, the prompts and tests carry over. The API is OpenAI-compatible, so the client code stays familiar. See the [quickstart](/docs/quickstart).

Open does not mean validated or unrestricted. The licence still applies, and the version served is quantized to run on ordinary machines. Test the model as served, not a different copy.

## Privacy: the biggest trade-off

MedGemma runs on computers shared by DiCompute members. Whoever runs the computer that serves a request can technically read it. Encryption in transit does not change that, because the machine must read the text to answer it.

The model list does not mark this model as zero data retention, and DiCompute cannot verify what a member's computer keeps. Treat it accordingly:

- Send de-identified data only.
- Do not send records you are required to keep within named systems or places.
- Tell your users that requests run on members' computers.

If your data cannot leave infrastructure you control, this route is not the right one for that data. Running the open weights yourself is. [Privacy expectations](/docs/privacy-expectations) sets out what DiCompute does and does not do.

## Capacity

Capacity depends on who is sharing a computer at the time. On 28 December, one provider was serving MedGemma 2 E4B, so that machine going offline would stop the model. The larger 26B model is in the catalog with none. `medgemma-4b-it`, a text model, had four.

Answers also take time. In DiCompute's tests on 28 December, full answers took 20 to 50 seconds. That suits drafting and review better than instant chat.

Build for this: retry on `model_not_found` and `model_warming`, show progress, and decide what your product does when the model is away. If you need a guaranteed service level, this is not yet it. You can follow [status](/status), or add capacity yourself by sharing a machine from the [desktop app](/desktop).

## Quality

In the same tests, text answers were mostly sound. Image reading was mixed: right on a normal chest X-ray, a skin lesion and a lab report photo, but wrong or partial on pneumonia, a hand fracture and early diabetic eye damage. These were a handful of checks, not a validation study. Run your own on your own cases.

## Terms

MedGemma is released under Google's [Health AI Developer Foundations terms](https://developers.google.com/health-ai-developer-foundations/terms). Read them in full. Among other things:

- Output is not for diagnosis or treatment without proper validation.
- Offering the model to others as a hosted service counts as distributing it. You must pass on the use restrictions, tell your users about them and give them a copy of the terms.
- You may need authorization from a health regulator, depending on what your product does and where.
- A [prohibited use policy](https://developers.google.com/health-ai-developer-foundations/prohibited-use-policy) applies.

This is a summary, not legal advice.

## Who this suits

It suits teams that are prototyping, building drafts that a professional reviews, or answering general health questions with no identifying details. It does not suit unreviewed clinical decisions, identifiable patient records or work that cannot tolerate downtime.

If that fits your case, start with the [model page](/models/medgemma-2-e4b-it) and try a few de-identified examples in the web chat.
