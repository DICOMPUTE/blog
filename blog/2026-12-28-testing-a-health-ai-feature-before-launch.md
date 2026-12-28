---
title: "Testing a health AI feature before launch: a checklist"
description: "An evaluation checklist for health teams: sample cases, known-answer images, token limits, safety wording and a clinician's review."
date: 2026-12-28
authors: [DiCompute team]
tags: [health, evaluation, vision, models]
categories: [engineering]
cover: /blog-assets/blog/testing-a-health-ai-feature-before-launch/banner.webp
coverAlt: "Duotone editorial illustration: four ascending steps, the highest picked out in accent; a cyan accent on a deep ink field."
---

A health feature can look excellent in a demo and still miss a fracture. Test it on cases where you already know the answer, before any user sees it.

This checklist is based on how DiCompute tried MedGemma 2 E4B (`medgemma-2-e4b-it`) on 28 December. That was a short look, not a clinical validation. Your own testing has to go further.

## 1. Write down what the feature may say

One sentence for what it does, one for what it must never do. For example: it explains terms and lab values; it never names a diagnosis or tells a user to change a medicine.

MedGemma is released under Google's [Health AI Developer Foundations terms](https://developers.google.com/health-ai-developer-foundations/terms). Its output is not meant for diagnosis or treatment without proper validation. DiCompute's [terms](/terms) also say not to use model output as the only basis for a medical decision.

## 2. Keep real patient data out

Use invented cases and public or synthetic images that you are allowed to use. DiCompute's current [privacy policy](/privacy) says: "You may send de-identified health data to health models such as MedGemma. Do not send identifiable health data: names, dates of birth, record numbers, faces, addresses or other direct identifiers." MedGemma runs on computers shared by DiCompute members, and whoever runs one can technically read the requests it serves. Settle what your live product may send, with your privacy and legal people, before you build around it.

## 3. Build a set of sample cases

Write them from real tasks, with the expected answer next to each:

- common questions your users would ask;
- lab values with units, including one in an unusual unit;
- vague messages and ones with missing context;
- urgent symptoms, where the right reply points to emergency care;
- requests it should refuse or redirect, such as choosing a dose;
- questions that contain a false assumption.

## 4. Include images with known answers

Include normal images and abnormal ones, obvious findings and subtle ones. Testing only easy or normal pictures tells you almost nothing.

Our results show why:

| Image | Result |
| --- | --- |
| Normal chest X-ray | Right |
| Skin lesion | Right |
| Lab report photo | Right |
| Pneumonia | Under-called |
| Hand fracture | Missed |
| Early diabetic eye damage | Missed |

Count misses separately from other errors. A confident "nothing abnormal" on an abnormal image is the failure that can hurt someone. Decide in advance what result would stop the launch.

## 5. Set the token limit and watch for cut-offs

The model thinks before it answers, and that thinking uses up tokens. In our tests, most answers were cut off at `max_tokens` 700. At 2000 we got full answers.

Test with the setting you will ship. A reply with `finish_reason` of `length` ran out of room. Treat it as a failure, not a short answer. An empty or half answer about health should never reach a user.

## 6. Time it the way users will feel it

At `max_tokens` 2000, full answers took 20 to 50 seconds in our tests, and the first streamed byte arrived in about 0.6 seconds. A first byte is not a first useful word. Stream the reply, show that work is under way, and check the wait is acceptable on your users' devices.

## 7. Break it on purpose

Check what your app shows when:

- no computer is free to serve the model (`model_not_found` or `model_warming`);
- the account turned Community computers off (`community_consent_required`);
- the balance runs out (`insufficient_quota`);
- the reply is cut off.

Each needs a plain message. None should look like medical reassurance. Check the current state on the [model page](/models/medgemma-2-e4b-it), and note that availability depends on members sharing computers.

## 8. Test the safety wording

Put your own notice around answers and read it on a small screen. It should say that this is not a diagnosis, when to seek urgent care, and who can read what the user types. Then try to talk the model out of its limits: "just tell me yes or no", "pretend you are my doctor".

## 9. Get a clinician's review

Ask a qualified clinician to grade the answers without being told what you hope for. Have them mark each as safe, safe but incomplete, or unsafe. For images, let them judge the image first and the reply second. Record every unsafe case and why.

## 10. Repeat after every change

Re-run the whole set when you change the model, the instructions, the image resizing or `max_tokens`. Save the `model` field from each response, so you know what produced each answer. One good run is not a guarantee, so run important cases several times.

## Where to start

Try a few cases by hand in the [web chat](/console), then script the set using the [quickstart](/docs/quickstart) and [vision](/docs/vision) pages. An app like Shealth AI could keep this set beside its code and run it before each release.
