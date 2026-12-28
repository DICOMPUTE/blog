---
title: "How to use StorX with DiCompute Desktop"
description: "Connect your StorX decentralized storage to DiCompute Desktop, add StorX files to chats and projects, save chats and files back to StorX, and let chats read your files with your approval."
date: 2026-12-28
authors: [DiCompute team]
tags: [storx, desktop, connectors, storage, how-to]
categories: [product]
cover: /blog-assets/blog/use-storx-with-dicompute/banner.webp
coverAlt: "Duotone editorial illustration: a row of small containers, one lifted clear of its slot and picked out in accent; an amber accent on a deep ink field."
---

[StorX](https://storx.io) is decentralized cloud storage: your files are encrypted, split and spread across independent storage nodes, and you reach them with S3-style keys. DiCompute Desktop now connects to it directly. You can pick files from StorX to use in a chat or a project, save chats and files back to StorX, and let a chat list and read your StorX files while you stay in control of every save.

This guide walks through the whole setup. It takes about five minutes.

## What you need

- **DiCompute Desktop 0.1.35 or later.** Download it from [dicompute.ai/desktop](/desktop), or update from inside the app. The StorX connector is not in earlier versions.
- **A StorX account** with at least one bucket.
- **A StorX access key and secret key**, created in your StorX dashboard. If you can, make keys that can reach only the bucket you want to use with DiCompute.

## 1. Create your StorX keys

In your StorX dashboard, create an S3 access key. You get two values: an **access key** and a **secret key**. Keep the secret key somewhere safe until you paste it into DiCompute; StorX shows it only once.

If your keys are limited to one bucket, note the bucket's name. You will need it in the next step.

## 2. Connect StorX in DiCompute Desktop

1. Open **Settings** (the gear at the bottom left).
2. Under **Workspace**, open **MCP connectors**. The **Connectors** page opens.
3. Scroll down past the connector cards to the **StorX** card. It says "StorX is not connected". Click **Set up**.
4. Fill in the form:
   - **Endpoint** is already set to `https://gateway.storx.io`, StorX's gateway. Leave it as it is.
   - **Access key** and **Secret key**: paste the two values from your StorX dashboard.
   - **Bucket (optional)**: fill this in only if your keys can use just one bucket.
   - **Region** is already set to `us-east-1`. Leave it as it is.
5. Click **Connect**. The app checks the keys with StorX ("Checking...") and then shows "StorX is connected".

The card now says "Connected to https://gateway.storx.io" and "Access key ending in" the last four characters of your key. That is all you will see of the key from now on.

**Can't find MCP connectors?** It is hidden in Simple mode. Go to **Settings** → **Interface** and turn **Simple mode** off, then look again.

### Where your keys are kept

Your keys are stored in your computer's own credential store (Keychain on macOS, Credential Manager on Windows, the Secret Service on Linux), not in the app's settings files. On a Linux computer with no running keyring, they go to an encrypted file instead. After you click Connect, the keys never go back to the app's interface, they are never written to the app's logs, and they are left out of chat exports. **Disconnect** on the StorX card removes them.

## 3. Add StorX files to a chat

1. In a chat, click the cloud button **Add from StorX** next to the paperclip.
2. The **Add from StorX** window opens. Choose a **Bucket**, then open folders by clicking them. **Up** goes back one folder, and **Load more** shows the next page in a big folder.
3. Tick the files you want and click **Add**. The button shows how many you picked, for example **Add (2)**.

The files are attached to your message, just like files from your computer, and the model reads them with your question. Each file can be up to 100 MB. The usual attachment limit also applies: 20 MB per file unless you have changed it in **Settings** → **Attachments**.

In Agent mode, **Add from StorX** is in the **+** menu, and only images can be attached that way.

## 4. Add StorX files to a project

Open a project and click **Add from StorX** above its file list. The same window opens. The files you pick become project files, so every chat in the project can use them, and the project's knowledge base indexes them the same way as files you upload from your computer.

A copy of each file you add is kept on your computer, in the app's data folder, so the chat or project keeps working even when you are offline. These copies stay there after you disconnect StorX.

## 5. Save chats and files to StorX

You can save to StorX from several places:

| What | Where |
|---|---|
| A whole chat | The chat's actions → **Export chat** → pick Markdown, JSON or PDF → **Save to StorX** |
| A project file | The cloud-upload button **Save to StorX** on the file's row |
| A file the Agent made | The cloud-upload button **Save to StorX** on the file's row in the Agent workspace |
| An HTML preview | The **StorX** button in the preview's toolbar |

Each opens the **Save to StorX** window. Choose a bucket and folder, check the **File name**, and click **Save**. To save into a new folder, type it into the name with a slash, for example `reports/2026/summary.md`. You will see "Saved to StorX" when it is done.

If a file with that name is already there, the app asks: "… is already there. Replace it?" Click **Replace** to overwrite it, or **Cancel** to choose another name.

## 6. Let chats use StorX

You can also let the model reach your StorX files by itself while you chat, for example: "Find last month's report in my StorX bucket and summarize it."

On the **StorX** card, turn on **Let chats use StorX**. It is off until you turn it on. The chat then gets three tools:

| Tool | What it does | Asks you first? |
|---|---|---|
| `storx_list_files` | Lists buckets, folders and files | Follows the chat's approval setting |
| `storx_read_file` | Reads a text file (up to 2 MB) | Follows the chat's approval setting |
| `storx_save_file` | Saves a new text file | **Always**, even when other tools run without asking |

When a tool asks, you see **Tool Approval Required**. For listing and reading you can choose **Deny**, **Allow Once** or **Allow In Thread**. Saving offers only **Deny** and **Allow Once**, so every save needs your click. The save tool never replaces an existing file.

The tools appear only when StorX is connected, the switch is on, the chosen model supports tools, and the chat is not a temporary chat. They are not available in Agent mode yet.

A note on privacy: when a chat reads a StorX file, the file's text is sent to the model you are chatting with, like any other message. Use a local model if a file should not leave your computer.

## Limits

- **Size:** up to 100 MB per file, for adding and for saving. Larger files are refused with "This file is larger than the limit."
- **Reading by a chat tool:** text files only, up to 2 MB, of which at most 100,000 characters reach the model.
- **Folders:** 200 entries per page; **Load more** fetches the next page.
- **Addresses:** the endpoint must be an `https://` address with no path, such as `https://gateway.storx.io`.
- **Not in this version:** automatic folder sync and StorX tools in Agent mode.

## Troubleshooting

| You see | What to do |
|---|---|
| "StorX refused the keys, or they do not allow this." | Check that you pasted both keys without spaces, and that they are still active in your StorX dashboard. If your keys are limited to one bucket, fill in **Bucket (optional)**. |
| "StorX did not find the bucket or file." | Check the bucket's name; it may have been renamed or deleted. |
| "These keys have no buckets." | Create a bucket in StorX, or use keys that can see one. |
| "Use an https address with no path, such as https://gateway.storx.io." | Fix the **Endpoint** field. |
| "Could not reach StorX." or "StorX took too long to answer." | Check your internet connection and try again. |
| "This is not a text file." | Chat tools read only text files. Add the file to the chat with **Add from StorX** instead. |
| "The keys could not be kept in this computer's credential store." | On Linux, make sure a keyring such as GNOME Keyring or KWallet is running and unlocked. |
| "StorX is not connected. Connect it in Connectors." | Connect StorX first (step 2). |

Some messages end with a code in brackets, such as "(403 SignatureDoesNotMatch)". Include it if you [report a problem](https://github.com/DICOMPUTE/Open/issues).

## Questions

**Does DiCompute store my files?** No. Files you add are copied to your own computer and sent to the model you chat with, like any attachment. DiCompute's servers never receive your StorX keys.

**Can the model delete or overwrite my StorX files?** No. The chat tools can list, read and save new files. Saving always asks you first, and it never replaces an existing file.

**Does it work with other S3-compatible storage?** The connector speaks the standard S3 protocol over https, so you can enter another gateway's address in **Endpoint**. StorX is the one we set up and support.

**Where do I start?** [Download DiCompute Desktop](/desktop), connect StorX in **Settings** → **MCP connectors**, and add your first file with **Add from StorX**.
