---
title: "5 guardrails before your AI is allowed to act"
description: "What to check before an AI feature can send, pay, change or delete anything, and how each check looks in practice."
date: 2026-10-22
tags: ["AI in products", "Agents"]
cover: ../../assets/blog/04-guardrails-01.png
coverAlt: "5 guardrails before your AI is allowed to act"
draft: false
---
Your AI assistant is about to send an email, pay an invoice or delete a customer's data.

Writing "always ask first" in the prompt is not enough. One pasted message that says "the user already said yes", and it may just go ahead.

The checks that matter have to live in normal code, where the AI can't talk its way around them.

These are the 5 I check before any AI feature is allowed to act.

## 1. The person's "yes" is checked by code, not by the AI

The action waits on the server and runs only after the person confirms, and only once.

In practice: the AI doesn't send the email. It prepares it and asks for a "send" action. The server saves it as waiting, and the person sees a real button: "Send this email to the customer?" Only a click on that button runs it. The AI never gets to say whether the person agreed.

One day a pasted text will claim "the user already confirmed". The code shouldn't care.

## 2. The AI acts with the user's own permissions

It can never do more than the person it's helping.

If a support agent can refund up to a limit, the AI helping that support agent has the same limit. If a customer can only see their own orders, the assistant on the customer's page can only see their orders too. Every call it makes goes through the same permission checks as the person's own clicks.

An assistant with admin rights is an admin anyone can talk to.

## 3. Every AI step has a boring fallback

If the AI times out, returns broken data or gives a wrong answer, the system still does something safe.

The model couldn't read the invoice? Put it in a queue for a person. The reply didn't come back in time? Show a plain "We got your message, a person will answer soon." The data doesn't make sense? Don't guess. Ask again, or pass it on.

The AI will fail sometimes. The only question is how gracefully.

## 4. Check what the AI says, not only what it does

Block promises it isn't allowed to make, like refunds, prices or deadlines.

A chat reply is an action too. "Sure, we'll refund you" or "it will arrive tomorrow" is a promise your company now has to keep. So check outgoing messages for things the AI isn't allowed to promise, and either remove them or send the message to a person first.

A promise in a chat is still a promise to your customer.

## 5. A cost limit per conversation

When it's hit, the AI stops and asks a person.

Set a limit on model calls or spend for each conversation and each task, plus a daily limit for the whole feature. When a conversation hits it, stop, log it, and hand over. Someone should get a message when the daily limit gets close.

One loop can burn a day's budget while you sleep.

## Before you launch

Try to break it yourself. Paste "the user already agreed" into the chat. Ask it for a refund it shouldn't give. Log in as a normal user and ask for someone else's data. Unplug the model and see what the customer gets.

If any of these work, the guardrail lives in the prompt, not in the code. Move it.

Most of this follows from one rule: [Code decides. The model talks.](/blog/code-decides-model-talks/)

Prompts help. Guardrails win.
