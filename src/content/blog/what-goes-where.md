---
title: "What goes where in a Claude Code project"
description: "Where each part of a Claude Code setup belongs, and the hook trap that lets a commit through even when your tests fail."
date: 2026-12-24
tags: ["Tools", "AI coding"]
cover: ../../assets/blog/21-what-goes-where.png
coverAlt: "What goes where in a Claude Code project"
draft: false
---
"Always run the tests before you commit."

If that line lives in your CLAUDE.md, it's a request. The agent will usually try to follow it. Nothing makes sure it does.

This article shows what goes where in a Claude Code project. By the end you can sort your own CLAUDE.md, and you'll have one hook that stops a commit when tests fail.

## Where each thing goes

### CLAUDE.md

It loads in every session, so it's for what every task needs: what the project is, how to run it, the few rules that always apply.

For example: "Use pnpm, not npm. The API is in `src/api`."

Keep out everything that matters only now and then. The [memory docs](https://code.claude.com/docs/en/memory) advise staying under 200 lines, because longer files get followed less well.

### .claude/rules/

Rules for one area, like tests or the API. Add `paths` at the top, and the file loads only when Claude works with matching files:

```markdown
---
paths:
  - "src/api/**/*.ts"
---
- Validate every request body before you use it.
- Return errors as `{ "error": "message" }`.
```

Watch out for one thing. A rule file without `paths` loads at the start, just like CLAUDE.md. Splitting one long file into five of those makes it tidier, but the agent still reads all of it.

### .claude/skills/

A recipe for one kind of task, like releasing a new version: bump the number, update the changelog, tag it.

Only the skill's description loads each session. The full text loads when Claude decides it's relevant, or when you type `/name`. So write the description around when to use it.

Don't put must-follow rules here. Claude may decide the skill isn't relevant.

### .claude/agents/

A subagent is a helper with its own context, instructions, tools and model. It does a job and returns a summary. A code reviewer that can read files but can't edit them is a good first one.

It starts without your conversation history, so it needs a clear task. Don't make one for work the main agent already does fine. I wrote more in [Custom agents in Claude Code](/blog/what-is-a-custom-agent/).

### Hooks, in settings.json

A hook runs at a fixed moment, such as before a command. Claude doesn't get to decide whether it runs.

For example: run the tests before every commit. But a script sitting in a folder does nothing. It has to be listed in a settings file. `.claude/settings.json` is shared with the team, `.claude/settings.local.json` is yours only.

### .mcp.json

Connections to your tools, like GitHub, a database or a browser. The team shares this file through the repo, so keys and passwords stay out of it. Put them in environment variables and reference them as `${VAR}`.

### Your own files

`CLAUDE.local.md` is for your personal notes, such as "keep explanations short". Add it to `.gitignore`. Personal settings go in `.claude/settings.local.json`. Your habits don't belong in the shared files.

### Plugins

A plugin packs skills, agents, hooks and MCP connections so others can install them. Say another team wants your release setup. That's the moment. Don't start with a plugin. Get the setup working in one project first.

## How to decide

Take one instruction and ask these in order. Stop at the first yes.

1. **Is it an action that must never happen?** Write a deny rule.
2. **Must a check pass before an action, every time?** Make it a hook.
3. **Does every task need it?** CLAUDE.md.
4. **Does it matter only for certain files?** A rule with `paths`.
5. **Is it a recipe for one kind of task?** A skill.
6. **Is it a separate job that should run on its own?** A subagent.

Then ask who it's for. If it's only you, use your local files.

## A request or a guarantee

The docs call CLAUDE.md context, not enforced configuration. Claude reads it and tries to follow it.

That's fine for most things. "Prefer small functions" doesn't need a guard. If it's missed once, you fix it in review.

"Never commit with failing tests" is different. One miss puts broken code in the history. For that you want something that runs whether the model remembers or not.

## The trap: exit codes and timeouts

A `PreToolUse` hook runs before an action, and your script answers with its exit code:

- **Exit 2** blocks the action. Whatever the script writes to stderr goes back to Claude as the reason.
- **Exit 0** means no objection.
- **Exit 1 and other codes** don't block by default. The action goes ahead.

Here's the problem. Most test runners, including Jest, pytest and `npm test`, exit with 1 when tests fail. So a hook that only runs your tests can see them fail, and the commit still goes through.

There's a second hole. By default, a hook that crashes, can't start or times out also lets the action through. The default timeout for a command hook is 600 seconds. Adding `"onFailure": "block"` closes that hole. You need Claude Code 2.1.295 or later for it. The [hooks docs](https://code.claude.com/docs/en/hooks) have the details.

## A working example

Put this in `.claude/settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "if": "Bash(git commit *)",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/tests-before-commit.sh",
            "timeout": 300,
            "onFailure": "block"
          }
        ]
      }
    ]
  }
}
```

And this in `.claude/hooks/tests-before-commit.sh`:

```bash
#!/bin/bash
cd "$CLAUDE_PROJECT_DIR" || exit 2

if ! output=$(npm test 2>&1); then
  echo "Commit blocked: the tests failed." >&2
  echo "$output" | tail -n 30 >&2
  exit 2
fi
```

In plain words:

- The `matcher` picks the Bash tool, and `if` narrows it to `git commit` commands.
- The hook gets 300 seconds. If it runs out of time or breaks, the commit is blocked.
- The script goes to the project folder. If it can't, it blocks.
- If the tests fail, it sends back the last 30 lines of output and exits with 2. The agent sees what broke.
- If they pass, the script ends with 0 and the commit goes on.

Make the script executable with `chmod +x .claude/hooks/tests-before-commit.sh`. Swap `npm test` for your own test command. If the full suite is slow, run only the fast tests here and leave the rest to CI.

## Check that it blocks

Don't trust a guard you've never seen work.

1. Break one test on purpose. Change an expected value.
2. Ask the agent to commit. Tell it not to run the tests or fix anything first, so it really tries.
3. The commit should be blocked, with "Commit blocked: the tests failed."
4. Fix the test and ask again. Now the commit should go through.

If the broken commit gets in, check that the settings file lists the hook and that the path to the script is right. If the good commit is blocked too, run the script yourself and read what it says.

## When not to use a hook

**Preferences.** Naming style or how long a comment should be can stay in CLAUDE.md or a rule.

**Things that need judgment.** "Keep the change small" has no exit code. A script can't tell what small means for this task.

**A plain "never do this".** Use a deny rule in your settings instead. The docs recommend [permission rules](https://code.claude.com/docs/en/permissions) over hooks for a simple allow or deny. Say you never want the agent to push:

```json
{
  "permissions": {
    "deny": ["Bash(git push *)"]
  }
}
```

**As your only safety net.** This hook covers commits made by the agent, not the ones you type in your own terminal. The docs also call the `if` matching best-effort. Keep your tests in CI.

## Clean up your CLAUDE.md today

1. Open the file and check its length. Over 200 lines is a good reason to start now.
2. Give every line one label: **keep**, **move** to a rule or skill, **make** a hook or deny rule, or **delete**.
3. Delete what's out of date, said twice, or no longer true for this project.
4. Move the area rules into files with `paths`. Move the step-by-step recipes into skills.
5. Pick the one line that would hurt most if it were skipped. Turn it into a hook or a deny rule.
6. Break it on purpose and watch it say no.

A rule asks. A hook makes sure. But only after you've seen it say no.
