---
title: Chat summaries
description: A long chat in one sentence
group: Features
order: 3
picture: summaries
next: windows
---

A long chat becomes one sentence in the notification. It is off until you turn it on, and you choose who writes it.

## Turn it on

**Settings > Notifications > Notification summaries**

## Who writes it

- **A model on this device:** The messages stay on the device. You bring the model as a `.litertlm` file or as a link.
- **A model in the cloud:** The messages go to a server that you choose, in the style of OpenAI, Claude or Gemini. You need an API key, and each summary can cost money.

> [!WARNING]
> With a cloud model, the names and messages in a chat leave your device. The people who wrote them don't know this.

## When it writes

The system writes a summary while the screen is off, after a chat has been quiet for half a minute. The chat needs at least three new messages and some text to sum up.

## Dates in a chat

A chat with a date or a time gets a button that adds an event or sets an alarm. This part works without a model.

## Good to know

A summary can be wrong, and a message can even trick the model. Read the chat before you act on it. You can leave out apps, and we hide login codes before a model sees the chat.
