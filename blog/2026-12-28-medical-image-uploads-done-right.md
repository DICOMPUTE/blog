---
title: "Image uploads done right for vision models"
description: "Accepted formats, resizing to about 1024 pixels, base64 data URLs and the real size limits, with code that keeps every upload inside them."
date: 2026-12-28
authors: [DiCompute team]
tags: [vision, api, health, images]
categories: [engineering]
cover: /blog-assets/blog/medical-image-uploads-done-right/banner.webp
coverAlt: "Duotone editorial illustration: a tilted orbit ring around a solid point, with a second point travelling the ring, picked out in accent; a cyan accent on a deep ink field."
---

Most image errors happen before the model sees anything. A phone photo is too big, a file is in the wrong format, or the image goes to a model that cannot read it. A small preparation step on your server fixes all three.

## Pick a model that reads images

Check the [model list](/models) for vision support, or read `capabilities.vision` from `GET /openai/v1/models`. For health images, use `medgemma-2-e4b-it`. `medgemma-4b-it` is text only, and sending it an image returns a 400 with `unsupported_content`.

## Know the limits

| What | Limit |
| --- | --- |
| Formats in a data URL | PNG, JPEG, WebP or GIF, base64 encoded |
| One data URL | 1,150,000 characters, about 860 KB of image |
| A remote `https` image URL | 2,048 characters |
| Request body with an image | 20 MiB |
| Request body with text only | 1 MiB |

The limit on one data URL is the one you will hit. Base64 makes a file about a third bigger, and the 20 MiB body limit does not raise the limit for a single image. Over it, you get a 400 such as `data: image url exceeds 1150000 chars`.

For MedGemma 2, send JPEG or PNG.

## Resize to about 1024 pixels

One image, cropped to what matters and about 1024 pixels on the long side, gives the clearest answer. Do not enlarge small images. This function rotates the photo correctly, drops the metadata, resizes it and checks the size:

```python
import base64
import io

from PIL import Image, ImageOps

MAX_CHARS = 1_150_000


def to_data_url(source) -> str:
    image = ImageOps.exif_transpose(Image.open(source))
    if image.mode.startswith(("I", "F")):
        raise ValueError("Convert high bit depth scans to 8 bit with a chosen window first")
    image = image.convert("RGB")
    image.thumbnail((1024, 1024), Image.Resampling.LANCZOS)
    fresh = Image.new("RGB", image.size)
    fresh.paste(image)

    for quality in (92, 85, 75):
        buffer = io.BytesIO()
        fresh.save(buffer, "JPEG", quality=quality)
        url = "data:image/jpeg;base64," + base64.b64encode(buffer.getvalue()).decode()
        if len(url) <= MAX_CHARS:
            return url
    raise ValueError("Image is still too large")
```

Two cautions. JPEG compression can soften fine detail, so keep the quality high and test PNG for lab reports with small print. High bit depth scans need a deliberate conversion, because a careless one can wash out the picture.

## Send it

```python
from openai import OpenAI

client = OpenAI(base_url="https://dicompute.ai/openai/v1", api_key="<your key>")

reply = client.chat.completions.create(
    model="medgemma-2-e4b-it",
    max_tokens=2000,
    messages=[{
        "role": "user",
        "content": [
            {"type": "text", "text": "This is a dermoscopy photo of a forearm lesion. "
                                     "Describe it and say what a clinician would check next."},
            {"type": "image_url", "image_url": {"url": to_data_url("lesion.jpg")}},
        ],
    }],
)
print(reply.choices[0].message.content)
```

Say what the image is, and ask for findings rather than a verdict. Keep `max_tokens` at 2000, because the model thinks before it answers.

The API also accepts a public `https` URL. For patient images, prefer the data URL. A public link can be copied, cached or logged by anything that sees it.

## Handle it in your app

- Check file type by opening the file, not by trusting its extension.
- Set your own upload size limit, and reject damaged files before processing.
- Show the user the cropped image before sending it, so they can spot a name or a face.
- Keep images out of your logs. A data URL is the whole picture in text form.
- If you get `no_capable_worker_for_model` or `model_not_found`, no provider may be able to take the image right now. Say so and let the user try again.

## What the model can and cannot do

In DiCompute's tests on 28 December, MedGemma 2 E4B was right on a normal chest X-ray, a skin lesion and a photo of a lab report. It under-called pneumonia, missed a hand fracture and missed early diabetic eye damage. A clear description is not proof that nothing is wrong.

MedGemma is released under Google's [Health AI Developer Foundations terms](https://developers.google.com/health-ai-developer-foundations/terms): its output is not for diagnosis or treatment without proper validation. A qualified clinician decides. It also runs on computers shared by DiCompute members, and whoever runs one can technically read what it serves. Send de-identified images only, and read [privacy expectations](/docs/privacy-expectations).

The full request shapes and errors are in the [vision docs](/docs/vision).
