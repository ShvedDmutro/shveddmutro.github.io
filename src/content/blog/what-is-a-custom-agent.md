---
title: "Custom agents in Claude Code: what, why and how"
description: "What a custom agent is, why it helps, how to make one in a few minutes, and the mistakes to avoid."
date: 2026-11-11
tags: ["Agents", "AI coding"]
draft: false
---
Custom agents in Claude Code: what they are, why they're useful, and how to make one.

## What it is

A specialist your main agent can hand work to. It gets one job, its own instructions, its own tools and its own model. It does the job in a separate space and sends back a short report.

Think of the main agent as the developer you work with, and custom agents as colleagues it can ask for help: "Can you review this?" "Can you run the tests and tell me what failed?"

## Why it's useful

1. **Your main chat stays clean.** The specialist can read 50 files, and only its summary comes back. Long sessions stay sharp.
2. **It stays in its lane.** A reviewer without edit tools can't "fix" things behind your back. It can only report.
3. **You pay less.** Simple jobs like running tests go to a fast, cheap model. Careful review gets the strongest one.
4. **It does the job the same way every time.** You explain it once, not in every chat.

Good first agents: a code reviewer, a test runner, a docs researcher.

## What the file looks like

A custom agent is one small text file in your project's `.claude/agents/` folder. Here's a simple reviewer:

```markdown
---
name: code-reviewer
description: Reviews code changes for real bugs. Use after every code change, before committing.
tools: Read, Grep, Glob
model: sonnet
---
You review code changes. You never edit files.

For each problem, give the file, the line, what goes wrong and how to make it happen.
If you can't show how it breaks, don't report it.

End with "No problems found" or the list of problems, most serious first.
```

The top part is the settings. The rest is the instructions, written like a note to a colleague.

## How to make one

1. Type `/agents` in Claude Code and choose to create a new agent.
2. Pick project (this repo only) or personal (all your projects).
3. Describe the job in plain words. Claude drafts the file for you.
4. Fix the description. The main agent reads it to decide when to call the specialist. "Use after every code change" works. "Code reviewer" doesn't.
5. Remove every tool it doesn't need.
6. Try it on a real task: "Use the code-reviewer agent on my last change." Read the result and tighten the instructions.

The first version is never the last. Expect to adjust it two or three times after real use.

## The handoff matters most

One thing people miss: the agent doesn't see your chat. It only knows what the main agent tells it.

If the main agent sends "review the changes", the reviewer has to guess which changes and what they were for. If it sends "review the change to the signup form; the goal was to block empty emails; the design must not change", the reviewer knows exactly what to look for.

Vague handoff, weak result. If an agent keeps disappointing you, look at what it was given before you rewrite its instructions.

## Common mistakes

- **Too many agents.** A folder of twenty agents nobody calls is just more to maintain. Start with one. Add the next when you miss it.
- **Overlapping jobs.** Two agents that both "help with code" confuse the main agent about which one to call.
- **Every tool, just in case.** The whole point is a specialist with limits. Without them, it's just a second copy of the main agent.
- **No format for the report.** "Tell me what you found" gets you an essay. Say exactly what to return.

Start with a reviewer. It's the one that pays off fastest.
