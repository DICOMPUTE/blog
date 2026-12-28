---
title: "What MedGemma 2 can and can't do: a plain guide"
description: "What Google's open medical model is good for on DiCompute, where it got images wrong in our tests, and how to use it without being misled."
date: 2026-12-28
authors: [DiCompute team]
tags: [health, models, vision, chat]
categories: [product]
cover: /blog-assets/blog/what-medgemma-2-can-and-cannot-do/banner.webp
coverAlt: "Duotone editorial illustration: a tilted orbit ring around a solid point, with a second point travelling the ring, picked out in accent; an amber accent on a deep ink field."
---

MedGemma 2 is a medical AI model made by Google. On DiCompute you can use the E4B version in the [web chat](/console), where you can type a question or attach a picture. This guide is for anyone who wants to know how far to trust it.

The short answer: it is useful for explaining things. It is not reliable enough to tell you what is wrong with you.

## What it is good for

- **Explaining words.** A term in a letter from your clinic, or the name of a test.
- **Explaining numbers.** What a lab value measures, and why a doctor might check it.
- **Preparing for a visit.** Turning a worry into a short list of questions.
- **Describing a picture.** A first, plain description of an image, to be checked by someone qualified.
- **Drafting.** Health teams can use it to draft explanations that a clinician then reviews.

In DiCompute's tests on 28 December, its text answers to health questions were mostly sound. "Mostly" matters. A sound-looking answer can still contain a mistake.

## What happened with images

We showed MedGemma 2 E4B six medical images. It did well on some and badly on others.

| Image | What happened |
| --- | --- |
| Normal chest X-ray | Right |
| Skin lesion | Right |
| Photo of a lab report | Right |
| Chest X-ray with pneumonia | Under-called: it did not give the problem its real weight |
| Hand with a fracture | Missed |
| Eye with early diabetic damage | Missed |

This is a small test, not a clinical study. It does not tell you how often the model is right in general. It does tell you something important: the three it got wrong or only partly right were cases where something was there to find.

So if MedGemma 2 says an image looks normal, do not take that as reassurance. A real problem can be in the picture and not in the reply.

## What it cannot do

- **Diagnose you.** Google releases MedGemma under its [Health AI Developer Foundations terms](https://developers.google.com/health-ai-developer-foundations/terms). Its output is not meant for diagnosis or treatment without proper validation. DiCompute's [terms](/terms) also say not to use model output as the only basis for a medical decision.
- **Decide about your medicines.** Do not start, stop or change a dose because of an answer.
- **Examine you.** It sees only what you type or attach. It does not know your history unless you describe it, and it cannot touch, listen or run a test.
- **Handle an emergency.** If you have chest pain, trouble breathing, signs of a stroke, heavy bleeding or thoughts of harming yourself, call your local emergency number. Do not wait for a chat reply.
- **Keep your secrets from the computer running it.** See the next section.

## Before you type anything personal

MedGemma 2 on DiCompute runs on computers shared by DiCompute members. Whoever runs the computer that handles your request can technically read it. DiCompute's current [privacy policy](/privacy) says: "You may send de-identified health data to health models such as MedGemma. Do not send identifiable health data: names, dates of birth, record numbers, faces, addresses or other direct identifiers."

In practice, ask general questions. Leave out names, dates of birth, record numbers and anything else that points to a person. [Privacy expectations](/docs/privacy-expectations) explains who can see what.

## What to expect when you use it

- A full answer usually took 20 to 50 seconds in our tests.
- If a reply stops halfway or comes back empty, ask again with a shorter, single question.
- The model may not be available at every moment, because it depends on members sharing their computers. The [model page](/models/medgemma-2-e4b-it) shows its current state and price.

## A simple rule

Use it to understand and to prepare. Use a clinician to decide.

A good way to check yourself: before you act on an answer, ask whether you would act on the same words from a well-read friend who is not a doctor and has not examined you. If not, take the question to someone who can.

To try it, open the [web chat](/console) and choose MedGemma 2 E4B in the model picker.
