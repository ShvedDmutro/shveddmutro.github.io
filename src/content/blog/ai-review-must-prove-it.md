---
title: "AI code review has to prove it"
description: "A bug finding is not real until it makes a test fail. Why AI reviewers sound sure and are often wrong, and how to make them prove it."
date: 2026-11-04
tags: ["AI coding"]
draft: false
---
AI code reviewers always sound sure.

A lot of their findings are well written, convincing and wrong. And every wrong one eats your time.

So for bugs, my reviewer has one rule.
A finding isn't real until it makes a test fail.

## Why AI reviews are so noisy

An AI reviewer reads your change and looks for things that *look like* bugs. And it's very good at that. A missing check, a value that could be empty, a loop that could run one time too many.

The problem is that "could" part. The reviewer often doesn't know that the value is checked two files away, or that this function is only ever called with a full list. So it writes a clear, confident paragraph about a bug that can't happen.

Then you spend ten minutes reading the code to find out it's fine. Do that five times per review and people stop reading the reviews at all. Then the one real bug gets ignored too.

## The rule: show me the red test

For every bug it reports, the reviewer has to:

1. write the smallest test that shows the bug,
2. run it,
3. show me the failing result.

No failing test, no bug report.

Here's how it changes things. Before: *"The discount function may crash if the cart is empty, because it divides by the number of items."* Sounds plausible. Is it real?

After: a five-line test that calls the discount function with an empty cart, and the output: the test fails with a division error. Now there's nothing to argue about. It's real, and you already have the test that proves the fix works.

And when the reviewer tries to write that test and it passes, the "bug" disappears by itself. That's the noise you never have to read.

## Read the test anyway

I still read the test. A test can be wrong too. It can set up data that real code never produces, or check the wrong thing.

But checking five lines of test is much faster than arguing with a paragraph. And a bad test is easy to spot: "this test passes a negative quantity, our form doesn't allow that" is a one-line answer.

## Where this doesn't fit

Not everything can be proven with a small test.

- **Design problems.** "This will be hard to change later" is a real concern, and no test shows it.
- **Security risks.** Some can be tested, many need a person who thinks like an attacker.
- **Timing problems.** Bugs that need two things to happen at the same moment are hard to reproduce on demand.

For those, a person still has to think. The rule is for everyday bugs, and that's most of what a reviewer reports.

## How to try it

You don't need a special tool. In whatever reviewer you use, add one instruction: "For every bug you report, write the smallest test that shows it, run it, and include the failing output. If you can't make it fail, don't report it."

For me, it cut the noise a lot, and almost everything left is worth fixing.

If your AI reviewer can't show you the bug, maybe it didn't find one.
