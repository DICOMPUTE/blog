---
title: "How to ask a health AI useful questions"
description: "Give context and units, ask one thing at a time, ask for findings rather than verdicts, and know when to stop and see a doctor."
date: 2026-12-28
authors: [DiCompute team]
tags: [health, prompting, chat]
categories: [product]
cover: /blog-assets/blog/how-to-ask-a-health-ai-useful-questions/banner.webp
coverAlt: "Duotone editorial illustration: a tilted orbit ring around a solid point, with a second point travelling the ring, picked out in accent; an amber accent on a deep ink field."
---

A health AI answers the question you typed, not the one in your head. A few habits make its answers clearer and easier to check. They work with MedGemma 2 in the DiCompute [web chat](/console), and most work anywhere.

One warning first. Health models can be wrong. MedGemma is not meant for diagnosis or treatment without validation, under Google's [Health AI Developer Foundations terms](https://developers.google.com/health-ai-developer-foundations/terms). Use answers to understand and prepare, not to decide.

## Give context, without giving your identity

The model knows nothing about you. A little background helps it answer the right question.

Weak:

> Is my blood pressure bad?

Better:

> An adult in their fifties, no known heart disease, measured 148/92 at home, sitting, on three mornings. What would a doctor usually ask or check next?

Useful context is often an age range, sex if it matters, how long something has gone on, and known conditions or medicines. Leave out names, addresses, dates of birth, record numbers and your employer. They add nothing to the answer.

Health details can still be sensitive without a name. DiCompute's current [privacy policy](/privacy) says: "You may send de-identified health data to health models such as MedGemma. Do not send identifiable health data: names, dates of birth, record numbers, faces, addresses or other direct identifiers." Ask in general terms where you can.

## Always include units

The same number can mean very different things in different units. Blood sugar is reported in mg/dL in some places and mmol/L in others. Weight may be in kilograms or pounds. A temperature may be Celsius or Fahrenheit.

Copy the value, the unit and the reference range exactly as printed. An example with made-up numbers:

> Fasting glucose 6.1 mmol/L, lab range 3.9 to 5.5. Explain what this test measures and what "slightly above range" can mean.

Reference ranges differ between labs, so give the one on your own report.

## Ask one question at a time

A long message with five questions tends to get five thin answers, and it is harder to spot the mistake among them. Ask one, read the reply, then ask the next.

1. What does this test measure?
2. What can make it higher than usual?
3. What should I ask my doctor about it?

Say how you want the answer. "In plain English, in under 150 words" is a fair request.

## Ask for findings, not a verdict

"Is this cancer?" invites a yes or no that the model cannot honestly give. Ask what it can see or explain, and what someone qualified would check.

- Instead of "Is my X-ray fine?", ask "Describe what is visible and what a clinician would check next."
- Instead of "Do I have diabetes?", ask "What tests do doctors use to check for diabetes, and how do they relate to this value?"
- Instead of "Should I stop this medicine?", ask "What side effects should I mention to the person who prescribed it?"

Be careful with pictures. In DiCompute's tests on 28 December, MedGemma 2 E4B described a normal chest X-ray, a skin lesion and a lab report photo correctly. It under-called pneumonia and missed a hand fracture and early diabetic eye damage. A reply that mentions no problem does not mean there is none.

## Check the answer

- **Does it repeat your numbers correctly?** A swapped digit or unit changes everything.
- **Does it say what it does not know?** Be wary of total certainty.
- **Ask for the other side.** "What would make this explanation wrong?" often brings out what was left out.
- **Compare with a trusted source.** Your clinic, your pharmacist or a national health service page.

Do not keep rephrasing until you get the answer you hoped for. That tells you about your phrasing, not your health.

## When to stop asking and see someone

Call your local emergency number for chest pain, trouble breathing, sudden weakness or difficulty speaking, heavy bleeding, a severe allergic reaction or thoughts of harming yourself. Do not type it into a chat first.

Book a doctor or nurse when:

- a symptom is new and does not go away, or is getting worse;
- a result is outside the lab's range and nobody has explained it;
- the question is about a child, a pregnancy or a change of medicine;
- you are still worried after reading the answer.

Bring your question list with you. That is often the most useful thing the chat produces.

## Try it

Open the [chat](/console), choose MedGemma 2 E4B, and start with one small question about a term you have wondered about. A full answer can take 20 to 50 seconds, as it did in our tests. The [chat guide](/docs/chat) covers the rest of the screen.
