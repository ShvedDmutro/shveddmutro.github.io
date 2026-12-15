---
title: "Your AI coding setup is a dependency"
description: "Keep rules and workflows portable, so losing one AI account, or wanting a better tool, doesn't stop your work."
date: 2026-10-06
tags: ["AI coding", "Tools"]
draft: false
---

Your AI coding setup is a dependency. Treat it like one.

A while ago I read a post from a developer who lost access to his AI account overnight. No warning, no explanation, and his whole workflow lived inside that one tool.

Whatever happened in that case, the risk is real for all of us.

## What your "setup" really is

Over the last year many of us moved a lot of real engineering work into our AI tools. Not just a subscription. Things like:

- project rules: how to run the app, what not to touch, how we name things
- repeated instructions: how to write a bug report, how to review a change
- custom agents and skills for jobs we do every week
- connections to GitHub, the database, the issue tracker

That's months of learning, written down. If all of it only works in one tool, behind one login, it's a single point of failure. Same as a library you can't replace, or a server with no backup.

And losing an account isn't the only way it breaks. Prices change. Limits change. A better model shows up in another tool, and you can't move, because your whole way of working is stuck where it is.

## What I changed

So I checked my own setup. It only worked in one tool.

Now the rules live in one plain file that Claude Code and Codex both read. Each tool has a small file of its own, with only the parts that really are tool-specific. It took half a day.

## Three cheap habits

**1. Plain files, next to your code.** Rules and workflows live in the repository, in plain text, under version control. Not only in a tool's settings screen. Many coding tools now read a file called AGENTS.md, so that's a good home for the shared part.

**2. Write for any capable agent.** Plain instructions first: what the project is, how to run it, what the rules are. Tool-specific tricks only where you need them, and kept apart, so they're easy to swap.

**3. Test the backup.** Once in a while, open your project in a second tool and give it a real task. Watch what it misses. That's the part of your setup that only exists in one place.

## What's fine to keep tool-specific

Not everything has to be portable. Hooks, permission settings and special agent features work differently in every tool, and that's OK.

The goal isn't a setup that's identical everywhere. It's one where losing a tool costs you an afternoon, not a month.

The model is replaceable. Your way of working shouldn't depend on one login.
