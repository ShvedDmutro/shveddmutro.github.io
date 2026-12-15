---
title: "Three waves of software, and what stayed the same"
description: "Tools change completely with every wave. The basics of good engineering don't, and AI makes them matter more."
date: 2026-10-27
tags: ["AI coding"]
draft: false
---
I've worked through three big waves in software.

2009: websites built by hand, one browser bug at a time.
Then React, mobile apps, big backends.
Now AI.

Each time the tools changed completely. The basics didn't.
Clear requirements. Small steps. Tests. Someone who owns the decision, and someone who checks the result.

## Wave one: by hand

When I started, a website was HTML, CSS and a bit of jQuery. Every browser had its own bugs. A page that looked fine in one could fall apart in another, and you often found out when a customer sent a screenshot.

What it taught me: check the real thing. Not the code, not your idea of it. Open it in the browser your user has, and look.

## Wave two: frameworks and big systems

Then came React, mobile apps, APIs, and backends that many teams worked on at once. The tools got much better. The projects got much bigger.

The risk changed shape. It was no longer one broken page. It was one change that quietly broke something three teams away. So we got serious about code review, automated tests, small pull requests and clear tickets. Not because they were in fashion. Because without them, nobody could ship safely.

## Wave three: AI writes the code

Now an AI agent can write in ten minutes what used to take me a day. It's the biggest tool change I've seen in 17 years.

And it makes the old basics matter more, not less.

An agent does exactly what you wrote, very fast. Give it a vague task, and you get a vague result in ten minutes instead of two days. Skip the tests, and you have a lot of code nobody has proven works. Let it change twenty files at once, and the review turns into guesswork.

## The basics, in AI terms

Every basic from the earlier waves has a direct AI version.

- **Clear requirements** → a task with a goal, limits and a "done when". The agent can't ask you what you meant over coffee.
- **Small steps** → one change per task, small enough that you can read every line that comes back.
- **Tests** → proof that the agent's work does what it claims. "Done" from an agent is a claim until a test says so.
- **Someone who owns the decision** → you. What to build and what to leave out is still a human call.
- **Someone who checks the result** → also you, or a reviewer that has to show its findings, not argue them.

None of this is new. That's the point.

## Who gets the most out of it

The engineers I see getting the most out of AI agents aren't the ones with the cleverest prompts. They're the ones who kept the basics, and now use them with a teammate that types very fast and never gets tired.

The tools will change again, probably soon. The basics will still be there when they do.
