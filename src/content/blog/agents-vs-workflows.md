---
title: "Most AI agents should be workflows"
description: "Most business tasks need plain code with a few AI steps, not a free-running agent. How to tell which one you need."
date: 2026-10-16
tags: ["Agents"]
cover: ../../assets/blog/02-agent-vs-workflow.png
coverAlt: "Most AI agents should be workflows"
draft: false
---
Most of the "AI agents" I've been asked to build should have been workflows.

An agent means the AI decides every step on its own. Looks great in a demo. In real work, it's hard to trust.

## Two ways to build the same thing

Take a simple case. A customer emails: *"Can I move my booking to Friday?"*

**The agent way.** You give the AI the email and some tools: read the calendar, change a booking, send an email. It reads the message, decides to check the calendar, decides the slot is free, decides to move the booking, decides what to reply. Any of those steps can go wrong, and each one is a fresh decision.

**The workflow way.** The AI only reads the email and pulls out clean data: "change booking, new date Friday". Then normal code takes over. It finds the booking, checks that Friday is free, moves it and sends a confirmation. Same steps, same order, every time.

The AI does the one thing code can't: understand a messy human message. Code does the rest.

## Why the agent is hard to trust

- **Small risks add up.** If every step is right most of the time, a chain of five steps is wrong a lot more often. A workflow has one AI step, so there's one place to be wrong.
- **It's hard to test.** The same email can take a different path tomorrow. With a workflow, you test the AI step on its own, and the rest like any other code.
- **It's hard to explain.** When a booking moves to the wrong day, "the model decided to" is not an answer your customer will accept.
- **It costs more and runs slower.** Every decision is another model call. A workflow calls the model once.

## When a real agent is worth it

Agents are the right tool when nobody can plan the steps in advance:

- research, where the next search depends on what the last one found
- debugging a problem nobody has seen before
- coding agents, where the path through the code is different for every task

The test is simple. Can you draw the steps on a whiteboard before it starts? If yes, build a workflow. If the steps really depend on what it finds along the way, an agent may be worth it, with clear limits on what it can touch.

## The middle ground

It's not all or nothing. Most good systems are a workflow with one or two AI steps inside. One reads the message. Another writes the reply. Code decides everything in between.

I wrote more about that split in [Code decides. The model talks.](/blog/code-decides-model-talks/)

For most business tasks, you can plan the steps. So plan them.
