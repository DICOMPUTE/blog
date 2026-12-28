---
title: "De-identify patient data before it reaches an AI model"
description: "Practical patterns for removing names, dates, record numbers, image metadata, burned-in text and faces before your server calls a model."
date: 2026-12-28
authors: [DiCompute team]
tags: [health, privacy, engineering, vision]
categories: [engineering]
cover: /blog-assets/blog/de-identify-patient-data-before-ai/banner.webp
coverAlt: "Duotone editorial illustration: three stacked offset layers seen at an angle, the top face picked out in accent; a cyan accent on a deep ink field."
---

A model rarely needs to know who the patient is. It needs the finding, the value, the age band and the question. Everything else is risk with no benefit. This post shows patterns for stripping identity on your own server, before the request leaves it.

This is engineering guidance, not legal advice, and it does not tell you whether you meet any law or standard. Ask the people in your organisation who own that question.

## Know where the request goes

MedGemma on DiCompute runs on computers shared by DiCompute members. Whoever runs the computer that serves a request can technically read it. DiCompute's current [privacy policy](/privacy) says: "You may send de-identified health data to health models such as MedGemma. Do not send identifiable health data: names, dates of birth, record numbers, faces, addresses or other direct identifiers." Read that page before you decide what your app sends. Removing obvious identifiers lowers risk. It does not make data anonymous, and rare conditions or unusual combinations of facts can still point to one person.

## Send less, not just cleaner

The strongest pattern is an allow list. Build the prompt from fields you chose, not from the whole record.

```python
def build_prompt(record: dict) -> str:
    return (
        f"Adult, age band {age_band(record['age'])}, sex {record['sex']}.\n"
        f"HbA1c: {record['hba1c_percent']}%.\n"
        "Explain this result in plain language."
    )


def age_band(age: int) -> str:
    if age >= 90:
        return "90 or over"
    low = age // 10 * 10
    return f"{low}-{low + 9}"
```

A new column in your database cannot leak this way, because nothing is sent unless someone added it on purpose.

## Free text: names, dates and IDs

Notes and chat messages are harder. Use layers:

1. **Match patterns.** Catch emails, phone numbers, dates and ID formats that your systems use. Do this first, so a name inside an email address does not leave the domain behind.
2. **Replace what you already know.** Your app has the patient's name, address and record number. Remove those exact values, including first and last name separately.
3. **Add a name finder** if notes mention relatives or clinicians. A named-entity model that runs on your own server can help. It will miss some.
4. **Turn dates into intervals.** "Symptoms started 12 days before the scan" keeps the clinical meaning without the calendar date.

```python
import re

PATTERNS = {
    "EMAIL": r"[\w.+-]+@[\w-]+\.[\w.-]+",
    "DATE": r"\b\d{1,4}[-/.]\d{1,2}[-/.]\d{1,4}\b",
    "PHONE": r"\+?\d[\d ()-]{7,}\d",
    "MRN": r"\bMRN[:# ]*\w+\b",
}


def scrub(text: str, known_values: list[str]) -> str:
    for label, pattern in PATTERNS.items():
        text = re.sub(pattern, f"[{label}]", text, flags=re.I)
    for value in sorted(known_values, key=len, reverse=True):
        if len(value) > 1:
            text = re.sub(rf"(?<!\w){re.escape(value)}(?!\w)", "[REDACTED]", text, flags=re.I)
    return text
```

These patterns are a starting point. Written-out dates, nicknames and local ID formats will get through. Keep a set of made-up test notes with planted identifiers, and fail your build if any survive.

## If the answer needs the name back

Do not send it. Let the model write "the patient", then add the greeting in your own code. If you must keep references apart, use placeholders such as `[PERSON_1]` and keep the mapping on your server, never in the prompt or the logs.

## Image metadata

Photos from phones can carry EXIF data such as capture time, device and GPS position. Scans exported from medical systems can carry much more. Do not forward the original file. Decode the pixels and write a new image.

```python
from PIL import Image, ImageOps


def clean_image(source: str, target: str) -> None:
    image = ImageOps.exif_transpose(Image.open(source)).convert("RGB")
    fresh = Image.new("RGB", image.size)
    fresh.paste(image)
    fresh.save(target, "JPEG", quality=90)
```

Apply the rotation before you drop the metadata, or some photos arrive sideways. Rename the file too. A filename such as `smith-chest-2026.jpg` is an identifier in your logs.

DICOM files hold patient details in their headers. The API takes ordinary images, so you will export pixels anyway. Export only the pixels.

## Text burned into the picture

Cleaning metadata does nothing for a name printed on an X-ray, a wristband in a photo or the header of a photographed lab report. Crop to the region the question is about. For fixed layouts, paint over the header with a box. For anything else, show the user the cropped image and ask them to confirm it has no identifying text.

## Faces and other features

A skin question rarely needs the whole face. Ask for a close-up, crop before upload, or cover the eyes and other features that are not under examination. Tattoos, scars and backgrounds can identify people too.

## Check it in the pipeline

- Run de-identification on your server, not only in the client.
- If a step fails, block the request. Never fall back to sending the original.
- Do not log the text before or after scrubbing.
- Review a sample of made-up and consented test cases whenever the pipeline changes.
- Scrub the model's reply before storing it if it could repeat input text.

One last point for health apps. MedGemma is released under Google's [Health AI Developer Foundations terms](https://developers.google.com/health-ai-developer-foundations/terms): its output is not for diagnosis or treatment without proper validation. Good de-identification protects the patient's identity. It does not make the answer correct.

Next, see how to prepare pictures for [vision models](/docs/vision) and check what DiCompute can see in [privacy expectations](/docs/privacy-expectations).
