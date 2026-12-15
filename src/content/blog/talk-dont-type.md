---
title: "Talk, don't type"
description: "My tasks for coding agents got much better when I started dictating them. Why it works, what to say, and the downsides."
date: 2026-10-20
tags: ["Tools", "AI coding"]
draft: false
---
My tasks for AI coding agents got much better when I stopped typing them and started talking.

When I type, I'm lazy. I write one line:
"Fix the signup form."

When I talk, I explain it like I would to a colleague. It takes about 30 seconds:
"The signup form lets people in with an empty email. Fix that check. Don't touch the page design, it was just approved. When you're done, try it with an empty email and show me it gets blocked."

Same task. But the second one has the goal, what not to touch, and how we'll know it works.

## Why talking works

Typing has a cost for every word, so we cut. We leave out the context because it's "obvious". It's obvious to us. The agent wasn't in the meeting.

Talking is cheap. Thirty seconds of speaking is a full paragraph. And when you explain something out loud, you naturally say why, what to be careful with, and what you expect. That's exactly what the agent is missing.

The agent can only work with what you tell it. Talking makes you tell it more.

## What to say

You don't need a template. But if you're stuck, cover four things:

1. **What's wrong or what you want.** "People can sign up with an empty email."
2. **What you know already.** "I think the check runs on the page but not on the server."
3. **What not to touch.** "Leave the design alone."
4. **How you'll check it.** "Show me an empty email gets blocked."

Rambling is fine. Agents handle "um, actually, no, the other form" much better than you'd expect. Just read the text once before you send it, and fix any word the dictation got wrong.

## Where else it helps

Once you get used to it, you'll dictate more than tasks:

- explaining a bug you just saw, while it's still fresh
- giving feedback on what the agent built ("the button works, but the text is too small")
- describing a feature before you plan it
- writing the description of a change for your team

## The downsides

It's not perfect, and it's fair to say so.

- **Open offices.** Talking to your laptop all day isn't for every room. A headset helps a little.
- **Code words.** Function names and odd file names often come out wrong. Say them slowly, or type just those parts.
- **Privacy.** Most dictation tools send your voice to a server. Check what your company allows before you dictate anything sensitive.

I use Wispr Flow for this, but any dictation tool works. The one built into your computer is enough to try it.

Try it for one day. Dictate every task you give your AI, and notice how much you used to leave out.
