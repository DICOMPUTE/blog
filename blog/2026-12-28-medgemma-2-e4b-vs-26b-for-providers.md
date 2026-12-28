---
title: "MedGemma 2 E4B or 26B: which should your machine serve?"
description: "Download sizes, memory needs and list prices for the two MedGemma 2 models on DiCompute, which computers fit each one, and how to choose."
date: 2026-12-28
authors: [DiCompute team]
tags: [providers, models, health, hardware]
categories: [providers]
cover: /blog-assets/blog/medgemma-2-e4b-vs-26b-for-providers/banner.webp
coverAlt: "Duotone editorial illustration: a tilted orbit ring around a solid point, with a second point travelling the ring, picked out in accent; a blue accent on a deep ink field."
---

DiCompute has two MedGemma 2 models in its catalog. Both are from Google and both take images. One is small and serving today. The other is larger and is waiting for its first provider.

## The numbers

| | MedGemma 2 E4B | MedGemma 2 26B A4B |
| --- | --- | --- |
| Model ID | `medgemma-2-e4b-it` | `medgemma-2-26b-a4b-it` |
| Parameters | 8B in total, about 4.5B effective | 25.2B in total, 4B active |
| Download | about 6.2 GB | about 18.4 GB |
| Memory the catalog asks for | 9 GB | 23 GB |
| Context | 32K tokens | 32K tokens |
| List price per million tokens, input / output | $0.05 / $0.20 | $0.10 / $0.30 |
| Status on 28 December | Serving | Waiting for providers |

Both downloads are a Q4 quantized model file plus a second file that handles images. Sizes, memory and prices come from the [E4B model page](/models/medgemma-2-e4b-it) and the [26B model page](/models/medgemma-2-26b-a4b-it). Prices are what callers pay. They are not what a provider receives.

## Active parameters are not memory

The 26B model is a mixture of experts. Only about 4B parameters work on each token, which helps speed. All 25.2B still have to be loaded. Plan memory around the 23 GB figure, not around "4B".

## Which machines fit

The DiCompute agent, which the desktop app runs for you, keeps 2 GB in reserve by default. A model fits when its memory figure is no more than what is available minus that reserve.

What counts as available depends on the machine:

- **Apple silicon Mac:** the memory free right now, shared by the system and the model. E4B needs about 11 GB free, so 16 GB is a sensible minimum. 26B needs about 25 GB free, so think of 32 GB or more.
- **PC with a graphics card:** free video memory. About 11 GB free suits E4B, and about 25 GB suits 26B. With less, the agent may split the model between the card and system memory, which is slower.
- **PC with no usable graphics card:** installed system memory. The model can fit and still be too slow to get much work.

These are fit rules, not speed promises. The app marks each model "Fits", "Fits, but may be slow on this computer" or "Does not fit", and measures speed before you share. The [provider page](/provide) says the network sends requests to machines that decode at 15 tokens per second or faster.

## How to choose

**Serve E4B** if you have a 16 GB Mac or a mid-range graphics card. It is the model that callers can use today, it is the smaller download, and it leaves room for your own work.

**Consider 26B** if you have 32 GB or more on a Mac, or a large graphics card. No one serves it yet, so requests to it currently fail. A first provider would make it usable.

There is a catch to know about. The live [model list](/models) is what callers can request. While 26B has no provider, the desktop app may mark it as not offered by the network. If you want to try it, start sharing, then check the model page to see that your machine appears as capacity. If it does not get requests, go back to a model the network offers.

Being first is no guarantee of traffic. Requests from other accounts can reach your machine unless those accounts turned Community computers off. Payouts are not available yet, as [Operate](/operate) shows.

## Speed, as a caller sees it

MedGemma 2 E4B is not instant. In DiCompute's tests on 28 December, the first streamed byte arrived in about 0.6 seconds, and full answers took 20 to 50 seconds with `max_tokens` at 2000. We have no test figures for 26B.

## Before you serve either

Both are released under Google's [Health AI Developer Foundations terms](https://developers.google.com/health-ai-developer-foundations/terms). Their output is not for diagnosis or treatment without proper validation.

As a provider you can technically read the requests your computer serves. Treat them as private health information, even when callers have removed names.

Ready to start? [Download the desktop app](/desktop) or read the [provider quickstart](/docs/provider/quickstart).
