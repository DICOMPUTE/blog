---
title: "Build a medical imaging sandbox: upload, describe, review"
description: "A pattern for apps like Shealth AI: a user uploads an image, MedGemma 2 drafts a description on DiCompute, and a clinician reviews it before anyone relies on it."
date: 2026-12-28
authors: [DiCompute team]
tags: [health, vision, api, models, tutorial]
categories: [product]
cover: /blog-assets/blog/build-a-medical-imaging-sandbox/banner.webp
coverAlt: "Duotone editorial illustration: a tilted orbit ring around a solid point, with a second point travelling the ring, picked out in accent; an amber accent on a deep ink field."
---

[Shealth AI](https://shealth.ai) lists an imaging sandbox among its products. This post shows one way an app like that could be built on DiCompute. It is a general pattern, not a description of Shealth's own code.

The idea has three steps: upload an image, get a draft description, and have a clinician review it. The third step is not optional.

## Why review comes first

In DiCompute's tests on 28 December, MedGemma 2 E4B was right on a normal chest X-ray, a skin lesion and a photo of a lab report. It under-called pneumonia, missed a hand fracture and missed early diabetic eye damage. A draft that reads confidently can still be wrong.

MedGemma is released under Google's [Health AI Developer Foundations terms](https://developers.google.com/health-ai-developer-foundations/terms). Its output is not for diagnosis or treatment without proper validation. Offering it through your own app also brings duties under those terms, such as passing on the use restrictions to your users. Read them.

## Step 1: accept the upload

On your server:

- Accept JPEG or PNG only, and check the file content, not just the name.
- Remove metadata. Photos can carry location and device details. Medical image files often carry patient names.
- Remove names, dates of birth and record numbers printed in the picture.
- Resize to about 1024 pixels on the long side.

A base64 data URL may hold at most 1,150,000 characters, which is about 860 KB of image. [Vision](/docs/vision) gives the limits.

## Step 2: ask for a description

Create a key as in [API keys](/docs/api-keys) and keep it on the server. Then send one image with a precise instruction.

```ts
import OpenAI from "openai";

const dicompute = new OpenAI({
  baseURL: "https://dicompute.ai/openai/v1",
  apiKey: process.env.DICOMPUTE_API_KEY,
  timeout: 120_000,
});

export async function draftDescription(jpeg: Buffer, kind: string) {
  const url = `data:image/jpeg;base64,${jpeg.toString("base64")}`;
  if (url.length > 1_150_000) throw new Error("Image too large, resize it");

  const reply = await dicompute.chat.completions.create({
    model: "medgemma-2-e4b-it",
    max_tokens: 2000,
    messages: [{
      role: "user",
      content: [
        {
          type: "text",
          text: `This is ${kind}. List the visible findings, say what is uncertain, ` +
            "and say what a clinician should check. Do not give a diagnosis.",
        },
        { type: "image_url", image_url: { url } },
      ],
    }],
  });

  const choice = reply.choices[0];
  if (choice.finish_reason === "length" || !choice.message.content) {
    throw new Error("Incomplete answer, do not show it");
  }
  return { id: reply.id, model: reply.model, draft: choice.message.content };
}
```

Keep `max_tokens` at 2000. In the same tests, most answers were cut off at 700. A cut-off description can leave out the finding that matters, so reject it.

## Step 3: review

Store each result as a draft with a status: waiting, approved, corrected or rejected. Keep the request `id`, the model name, the reviewer and the final text.

In the review screen:

- Show the image next to the draft, at full quality.
- Label the draft as machine-written and unverified.
- Let the clinician edit or reject it, not only approve it.
- Keep drafts away from patients until reviewed.

Count how often drafts are corrected, by image type. That tells you where the model helps and where to turn it off. It does not replace formal validation.

## Handle failures plainly

Requests take time, often 20 to 50 seconds, so show progress. If the API returns `model_not_found` or `model_warming` (no computer free yet), offer to retry later. `medgemma-4b-it` is not a fallback here, because it reads text only. A `community_consent_required` error means the account has not allowed community computers in Settings, Privacy.

## Where the image goes

MedGemma runs on computers shared by DiCompute members, and whoever runs one can technically read what it serves. That includes the image. Use de-identified or test images in a sandbox, and say so on the upload screen. [Privacy expectations](/docs/privacy-expectations) has the detail.

Try the model on a sample image in the web chat first. See the [model page](/models/medgemma-2-e4b-it) for price and availability.
