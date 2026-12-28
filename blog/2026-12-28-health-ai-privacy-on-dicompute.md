---
title: "Your privacy when you use health AI on DiCompute"
description: "Who can read a health question, what community computers are, what not to send, and how to switch them off or stop saving chats."
date: 2026-12-28
authors: [DiCompute team]
tags: [health, privacy, chat]
categories: [product]
cover: /blog-assets/blog/health-ai-privacy-on-dicompute/banner.webp
coverAlt: "Duotone editorial illustration: a tilted orbit ring around a solid point, with a second point travelling the ring, picked out in accent; an amber accent on a deep ink field."
---

Health questions are personal. Before you ask one, you should know who can read it. Here is the plain version, and the settings that change it.

## The rule to know first

DiCompute's [privacy policy](/privacy) says: "You may send de-identified health data to health models such as MedGemma. Do not send identifiable health data: names, dates of birth, record numbers, faces, addresses or other direct identifiers." The [terms](/terms) say the same.

So do not treat the chat as a private consulting room. General health questions, with nothing that points to a real person, are a very different thing from your medical file.

## What community computers are

Some models do not run on DiCompute's own computers. They run on computers that DiCompute members share. MedGemma, the medical model, is one of these.

The person who runs the computer that handles your request can technically read it, including your question, any picture and the reply. Connections are encrypted on the way, but the computer doing the work has to read the text to answer it. DiCompute cannot check what that person keeps.

Using DiCompute's own computers is not the same as nobody seeing it. DiCompute, and Cloudflare, which carries the connection, can also see a normal request. [Privacy expectations](/docs/privacy-expectations) lays out each step.

## What to share and what not to

Reasonable to ask:

- "What does this medical word mean?"
- "What is an HbA1c test for?"
- "What questions should I ask before a knee scan?"

Do not send:

- names, addresses, dates of birth, phone numbers or emails;
- patient, insurance or record numbers;
- discharge letters, medical files or full report pages;
- photos showing a face, a name label or a distinctive mark;
- anything about another person that they have not agreed to share.

Remember what hides in pictures. X-rays and scans often have a name and date printed in a corner. A screenshot can include your inbox or browser tabs. If you could not accept a stranger seeing it, leave it out.

## Turning community computers on and off

Community computers are on unless you turn them off. If you have turned them off and you pick a model that only community computers are serving, the chat asks first. Choosing **Continue** turns them on for your whole account, so they may also run your other requests. **Not now** leaves them off.

To change your choice:

1. Sign in and open **Settings**, then **Privacy**.
2. Find the card called **Community computers**.
3. Switch **Allow community computers** on or off.

When it is off, the card reads: "Off: chats from this account run on DiCompute's own computers." Models that only community computers serve, including MedGemma 2 today, will ask you again before they answer.

Turning it off affects what you send from then on. It cannot take back something already sent.

## What gets saved

Where a model runs and whether your chat is saved are two separate things.

For a signed-in account, chats are saved on the server by default. You can change that:

- **Temporary chat.** Turn it on with the button by the message box before you start. A temporary chat is not saved on the server.
- **Settings, Privacy, Chat history.** Switch off **Save my chats on the server**. New messages are no longer saved, and a refresh loses the chat. It does not delete old ones.
- **Chat history retention.** On the same page, you can have chats deleted after 30, 90, 180 or 365 days.
- **Delete.** A deleted chat disappears for you at once. By default it is removed from the server 30 days later.

None of these stop the computer that answers from reading the message while it works on it.

## A short checklist before you ask

1. Could this text or picture identify me or someone else?
2. Would I be comfortable if the person running the computer read it?
3. Can I ask the same thing in general terms?
4. Is temporary chat on, if I do not want it saved?

If the answer to the second is no, do not send it. Ask your doctor or pharmacist instead.

And remember the other limit: MedGemma's answers are not meant for diagnosis or treatment without validation, under Google's [Health AI Developer Foundations terms](https://developers.google.com/health-ai-developer-foundations/terms).
