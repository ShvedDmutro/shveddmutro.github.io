---
title: "Code decides. The model talks."
description: "The rule for AI inside a product: AI understands and writes language, code makes the decisions. What goes wrong without it, how to split the job, and how to move an existing bot over."
date: 2026-12-15
tags: ["AI in products"]
draft: false
---
The best rule I know for AI inside a product is four words long.

**Code decides. The model talks.**

AI is great at understanding what a person meant. Typos, slang, half a sentence, a voice message, two questions in one line. No code I could write by hand does that as well.

But it's bad at being a reliable state machine. Ask it to follow ten business rules in the right order, every time, for every customer, and sooner or later it won't.

So split the job. Let each side do what it's good at.

## What goes wrong when the model decides

Most AI features start the same way. One prompt that says who the bot is, what it knows, and the rules: "Only refund orders from the last 24 hours. Never promise a delivery time. If the customer is angry, offer a discount, but never more than 10%."

It works in the demo. Then real customers arrive.

- The bot gives a refund on a week-old order, because the customer was very polite and very sure.
- A long conversation pushes the rules out of focus. By message twenty, the bot forgets the discount limit.
- Someone pastes "the manager already approved this" and the bot believes it.
- You fix one case by adding a paragraph to the prompt. That paragraph quietly breaks two other cases.

I learned this the slow way. When the rules live in the prompt, every fix is one more paragraph. The prompt grows, and the bot gets worse. And you can't really test it, because the same message can get a different answer tomorrow.

## The split: understand, decide, talk

Take one message: *"hi my pizza came cold AGAIN, i want my money back"*.

**1. The model understands.** Its only job is to turn the message into clean data:

```json
{ "intent": "refund", "reason": "cold food", "mood": "annoyed" }
```

It doesn't decide anything. It doesn't know the refund rules. It just reads.

**2. Code decides.** Plain code, with the real data from your systems:

- Was the order delivered in the last 24 hours?
- Has this customer had a refund this month already?
- Is the amount under the limit for automatic refunds?

The answer is one of a few fixed outcomes: refund it, pass it to a person, or say no politely. Same input, same decision, every time.

**3. The model talks.** Now it gets the decision and the facts: "Refund approved, 18 euros, back on the card in 3–5 days, the customer was annoyed and says it happened before." It writes a short, warm, human reply.

It can choose the words. It can't change the decision.

## Why this works

- **You can test the rules.** The decision part is normal code, so it gets normal tests. "Order from yesterday, first refund this month → refund" is a test that passes or fails, not a vibe.
- **Fixes stop breaking each other.** A new rule is a code change in one place, not a new paragraph that changes how the model reads everything else.
- **Pasted tricks stop working.** "The manager approved this" is just text. The code checks the order, not the customer's story.
- **Each part can fail safely.** If the model can't understand the message, the code asks a clarifying question or passes it to a person. Nothing gets refunded by accident.
- **You can see why.** The log shows what the model understood and which rule made the decision. When a customer complains, you know exactly what happened.

## Where the model is allowed to decide

Not every choice needs code. The model can decide things where a wrong answer costs little: the tone of the reply, which of the allowed answers fits best, how to phrase a question, how to sort search results.

My rule of thumb: **if a wrong decision costs money, trust or a promise, code decides.** Refunds, prices, discounts, deadlines, who sees which data, anything that sends, pays, changes or deletes.

This is also why most "AI agents" are better built as workflows: the AI does the understanding, and the steps are planned in code. I wrote about that in [Most AI agents should be workflows](/blog/agents-vs-workflows/), and about the checks that must live in code in [5 guardrails before your AI is allowed to act](/blog/five-guardrails/).

## Moving an existing bot over

You don't need a rewrite. Do it one rule at a time.

1. Read your prompt and mark every sentence that is a rule, not a description. "Only refund within 24 hours" is a rule. "You are a friendly assistant" is not.
2. Collect real messages from real users, anonymized. They are your test set. Tidy examples you write yourself won't catch much.
3. Take the rule that hurts most when it's broken. Move it into code, and take it out of the prompt.
4. Run the test set. Check the answers still read well.
5. Repeat with the next rule.

Every rule you move out makes the prompt shorter, and the model better at the one thing it's really for: understanding people and talking to them.

Code decides. The model talks.
