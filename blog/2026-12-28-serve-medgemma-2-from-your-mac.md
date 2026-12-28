---
title: "Serve MedGemma 2 from your Mac with DiCompute Desktop"
description: "Share a Mac's spare capacity and serve MedGemma 2 E4B from the desktop app, step by step: what you need, what each screen asks, and what to expect from earnings."
date: 2026-12-28
authors: [DiCompute team]
tags: [providers, models, health, mac, desktop]
categories: [providers]
cover: /blog-assets/blog/serve-medgemma-2-from-your-mac/banner.webp
coverAlt: "Duotone editorial illustration: a tilted orbit ring around a solid point, with a second point travelling the ring, picked out in accent; a blue accent on a deep ink field."
---

DiCompute Desktop has a Share compute screen. It runs a model on your computer and serves requests from the network, with no terminal needed. This guide covers MedGemma 2 E4B (`medgemma-2-e4b-it`), Google's open medical model, on a Mac.

## What you need

- A Mac with Apple silicon. 16 GB of memory is a sensible starting point. The catalog asks for 9 GB for this model, and the agent keeps a further 2 GB in reserve, so about 11 GB must be free.
- About 6.2 GB of download and disk space: the model file and the file that lets it read images.
- A DiCompute account and a stable internet connection.

Intel Macs have a build too, but the model runs on the processor there and is much slower.

## Install the app

The Mac build is a beta. Download it from the [desktop download page](/desktop), which offers the Apple silicon version on a Mac and links the Intel one. The files are also on the [DiCompute Desktop release page](https://github.com/DICOMPUTE/Open/releases), in the newest release.

The build is not notarized by Apple and does not update itself. The release notes give a one-line Terminal installer and a manual `.dmg` route. With the `.dmg`, open the app once, then go to System Settings, Privacy & Security and choose Open Anyway. Install each new version by hand.

## Start sharing

1. Open DiCompute, then Settings, **Share compute**.
2. Choose **Start sharing**. The first time, a dialog asks "Share this computer's compute?" and says what will happen: a model is downloaded and run here, and it serves requests from other DiCompute users.
3. The dialog shows the model picked for your computer. If it is not MedGemma 2 E4B, choose **Change** and select it. Each entry shows whether it fits, its download size and whether the network offers it.
4. Confirm with **Start sharing**. If you are not signed in, you sign in to your DiCompute account first. The app may ask you to approve the computer in your browser and check a code.
5. Wait for the download and the connection. The app shows each step and ends on "Sharing".

If the app measures the model below the network's minimum speed, it says so before you continue. The [provider page](/provide) gives that minimum as 15 tokens per second. You can pick a smaller model or choose **Share anyway**, but you may get few requests.

## Keep your Mac usable

The same screen has settings for this:

- **Only share on AC power** pauses sharing on battery. It is on by default for laptops.
- **Pause while I use this computer** and **Only share during these hours** are off by default.
- **Use at most this much memory for sharing** sets a limit. Below what the model needs, sharing pauses.
- **Keep sharing when the window is closed** keeps the app in the tray.

You can pause or stop at any time.

## What about earnings?

Do not plan on income. Three facts as of today:

- Your computer serves your own account's requests. Other accounts can reach it unless they turned **Community computers** off; it is on by default. You may get few requests or none.
- Served requests can be credited to your account as earnings.
- Payouts are not available yet, so a balance stays in your account. [Operate](/operate) shows the current state.

The model's list price is $0.05 per million input tokens and $0.20 per million output tokens. That is what callers pay, not what you receive. Power, heat and fan noise are your cost.

## Your responsibility as a provider

You can technically read every request your Mac serves. Some will be about someone's health. Do not collect, copy or share them.

MedGemma is released under Google's [Health AI Developer Foundations terms](https://developers.google.com/health-ai-developer-foundations/terms). Its output is not for diagnosis or treatment without proper validation. Read the terms before you serve it, and read the [provider agreement](/provider-agreement), which is still a draft.

## If something looks wrong

- **"Does not fit"**: close other apps and check again.
- **"Online, no requests"**: the app explains why, for example that the network does not offer the model you chose.
- **Sharing stopped with an error**: choose **View log**, then **Try again**.

More on the provider side is in the [provider quickstart](/docs/provider/quickstart).
