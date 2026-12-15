---
title: "7 mistakes in AI agent projects"
description: "Seven common mistakes in AI agent projects, none of them about the model, and what to do instead."
date: 2026-12-15
tags: ["Agents"]
cover: ../../assets/blog/05-agent-mistakes-01.png
coverAlt: "7 mistakes in AI agent projects"
draft: false
---
Seven mistakes I keep seeing in AI agent projects. I've made most of them myself, and none of them are about the model.

When an agent project goes badly, the first instinct is to blame the model and try a bigger one. It rarely helps. The problem is almost always in the engineering around it.

## 1. Giving the agent dozens of tools "just in case"

Every extra tool is one more thing the agent can pick by mistake. It also makes every call longer and more expensive, because the model has to read about all of them each time.

**Instead:** give it only what this job needs. A support agent that answers order questions needs "find order" and "find customer". It doesn't need "delete customer". If a job really needs many tools, split it into smaller agents, each with a few.

## 2. Trusting valid JSON

The answer came back in the right shape, so it must be right? No. A perfectly formatted answer can still have the wrong date, the wrong customer, or a number the model made up.

**Instead:** check what you do with the answer, not only its shape. Does that order exist? Is the date in the future? Does the amount match the invoice? If the model read it from a document, is that text really in the document?

## 3. No way to hand off to a human

When the agent is stuck, it should pass the case to a person, with the full context. Not loop. Not guess.

**Instead:** decide up front when it gives up. It doesn't understand the request after two tries. The customer asks for a person. The task touches money above a limit. Then hand over with a short summary, so the person doesn't have to ask the customer everything again.

## 4. Testing only with tidy examples

This is the one I see most often. The team writes twenty clean test messages, everything passes, and the first real customer writes: "hi so the thing from last week still not working?? also can i change my address".

**Instead:** test with real conversations, anonymized. Half sentences, typos, two questions in one message, the angry ones, the ones in another language. Keep collecting the ones that went wrong. They're your best tests.

## 5. Treating prompt edits as "not code"

A prompt change is a behavior change. One new sentence can fix one case and quietly break three others. And because it "isn't code", it often goes live without review or tests.

**Instead:** keep prompts in the repository, review changes to them like code, and run your test conversations after every edit.

## 6. No audit log

If you can't see what the agent did and why, you can't fix it. And when a customer asks what happened, you can't prove anything.

**Instead:** log every step. What came in, what the model understood, which tools it called with what, what came back, and what it replied. When something goes wrong, you can replay the whole story instead of guessing.

## 7. Measuring by feeling

"It seems better now" is not a measurement. You try three messages, they look good, you ship. A week later something else is worse and nobody knows when it changed.

**Instead:** keep a fixed set of test cases with the answers you expect, and score every change against it. Model change, prompt change, new tool: run the set, compare the score.

## Where to start

If you only fix two, fix 4 and 7 together. A set of real conversations with expected answers, run after every change, catches most of the others too.

The model is rarely the problem. The engineering around it is.

[Download the slides (PDF)](/05-agent-mistakes.pdf)
