---
title: "Reading your lab report with AI, safely"
description: "What a health AI can explain about lab results, what to check yourself, what to leave out, and how to take it to your doctor."
date: 2026-12-28
authors: [DiCompute team]
tags: [health, chat, privacy]
categories: [product]
cover: /blog-assets/blog/reading-your-lab-report-with-ai/banner.webp
coverAlt: "Duotone editorial illustration: three flowing bands crossing the upper frame, the middle one picked out in accent; an amber accent on a deep ink field."
---

A lab report is a page of abbreviations, numbers and arrows. An AI model can help you understand the words. It should not be the one that tells you what they mean for you.

This guide uses MedGemma 2 in the DiCompute [web chat](/console). Its output is not meant for diagnosis or treatment without validation, under Google's [Health AI Developer Foundations terms](https://developers.google.com/health-ai-developer-foundations/terms).

## Decide what you are willing to send

Your results are health data. DiCompute's current [privacy policy](/privacy) says: "You may send de-identified health data to health models such as MedGemma. Do not send identifiable health data: names, dates of birth, record numbers, faces, addresses or other direct identifiers." MedGemma runs on computers shared by DiCompute members, and whoever runs one can technically read the requests it serves.

The careful way is to type only the lines you want explained, with nothing that identifies you. Do not upload the whole page. A report usually carries your name, date of birth, record number and your doctor's name. [Privacy expectations](/docs/privacy-expectations) explains who can see what.

You can also ask about a test in general, without giving your value at all.

## What it is good at

- Spelling out an abbreviation.
- Explaining what a test measures.
- Describing common, everyday reasons a value can be higher or lower.
- Explaining how two tests relate.
- Helping you write questions for your appointment.

In DiCompute's tests on 28 December, MedGemma 2 E4B also read a photo of a lab report correctly, and its text answers were mostly sound. That was one report photo. It does not mean every report will be read correctly, and the same tests showed it missing findings in other kinds of medical images.

## How to ask

Copy each line as printed: test name, value, unit and the reference range. An example with made-up values:

> Explain these results in plain language. Say what each test measures. Do not diagnose.
> Ferritin 14 µg/L (range 15 to 150).
> Haemoglobin 12.4 g/dL (range 12.0 to 15.5).
> What questions should I ask my doctor?

Ask about a few related tests at a time rather than the whole page.

## What to double-check

Read the reply next to your paper report and check these.

1. **Numbers.** Are they the ones you typed? Look at decimal points.
2. **Units.** mg/dL and mmol/L are not interchangeable. Make sure the reply did not convert or confuse them.
3. **Ranges.** The reply should use your lab's range, not a different one.
4. **High or low.** Confirm the direction of every flag.
5. **Names that look alike.** HDL and LDL cholesterol are different things.
6. **Certainty.** "This can have several causes" is honest. "You have this condition" is not something a chat can establish from a few numbers.

## Keep a result in proportion

A value just outside a range is not automatically a problem. A value inside the range is not proof that all is well. Doctors read results together with your symptoms, history, medicines and earlier results. The model has none of that unless you describe it, and even then it has not examined you.

Some results do need quick action. If your lab or clinic has contacted you urgently, or you feel very unwell, do not spend time in a chat. Call your clinic or your local emergency number.

## Take the explanation to your doctor

Treat the answer as preparation. Before the visit, write down:

- the results you want to discuss, from the original report;
- the two or three questions that matter most to you;
- any symptoms, and when they started;
- the medicines and supplements you take.

Then ask your doctor directly:

- What does this result mean for me?
- Does anything need to be repeated or followed up?
- Should I change anything, and when should we check again?

If the doctor's explanation differs from the chat's, follow your doctor. Do not change a medicine, diet supplement or dose because of an AI reply.

## Try it

Open the [chat](/console) and choose MedGemma 2 E4B. A full answer can take 20 to 50 seconds. If you do not want the conversation saved, turn on temporary chat before you type. It does not hide the message from the computer that answers it.
