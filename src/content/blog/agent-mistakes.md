---
title: "7 mistakes in AI agent projects"
description: "Seven common mistakes in AI agent projects, and none of them are about the model."
date: 2026-12-15
tags: ["Agents"]
cover: ../../assets/blog/05-agent-mistakes-01.png
coverAlt: "7 mistakes in AI agent projects"
draft: false
---
Seven mistakes I keep seeing in AI agent projects. I've made most of them myself, and none of them are about the model.

**1. Giving the agent dozens of tools "just in case".** Every extra tool is one more thing it can pick by mistake. More tools means slower, pricier and more confused. Give it only what this job needs.

**2. Trusting valid JSON.** The format is right, so the answer must be right? No. A perfectly shaped answer can still have the wrong date, the wrong customer or a made-up number. Check what you do with the answer, not only its shape.

**3. No way to hand off to a human.** When the agent is stuck, it should pass the case to a person, with the full context. Not loop. Not guess.

**4. Testing only with tidy examples.** This is the one I see most often. Real users write half sentences, typos, two questions in one message. Test with real conversations, anonymized, not the clean ones you wrote yourself.

**5. Treating prompt edits as "not code".** A prompt change is a behavior change. One new sentence can fix one case and break three others. Test it like any other change.

**6. No audit log.** If you can't see what the agent did and why, you can't fix it. And when a customer asks what happened, you can't prove anything.

**7. Measuring by feeling.** "It seems better now" is not a measurement. Keep a fixed set of test cases and score every change against it.

The model is rarely the problem. The engineering around it is.

[Download the slides (PDF)](/05-agent-mistakes.pdf)

Which one did you learn the hard way?
