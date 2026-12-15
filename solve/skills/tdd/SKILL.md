---
name: tdd
description: Write code test-first in an agreed seam - the red->green loop, what makes a good test, and the anti-patterns to avoid. Optional and conditional - reach for it when the behavior is clear and a seam exists, not as a mandatory step. Also how you turn a reproduced bug into a regression test.
---

# tdd - red -> green, one behavior at a time

Optional by design: reach for it when the behavior is specifiable up front and a seam exists.
Skip it for exploration, throwaway code, or pure-visual UI - there the loop lies to you.

## The loop

1. **Red** - a test for behavior that doesn't exist yet. Run it and watch it fail because the behavior is missing, not because the test is broken.
2. **Green** - the least code that makes it pass.
3. **Refactor** - clean up now that the test has your back. Policing the refactor is `code-review`'s job, not this loop's.

## Seams first

No test until you've agreed *where* it goes.
The seam comes from `to-spec` - on the story's line in the spec's Scope (the ticket points to it); "this story ships without tests" is a decision too - skip the loop.
None recorded -> agree it with the user before the first test: the existing boundary by default, extracting a new seam only with their yes. Nobody to answer -> the existing boundary, extract nothing, and note it wherever your work is reported.
Either way, the **broadest** seam that still isolates the behavior.

## What a good test is

Tests **behavior, not implementation** - one that breaks on a refactor that doesn't change behavior is a bad test. And it can actually fail: one that can't go red proves nothing.

Anti-patterns: **implementation-coupled** (asserts on internals), **tautological** (restates the code, green no matter what), **horizontal** (tests a layer instead of a behavior end to end).

## No test infrastructure yet?

Then TDD can't start - there's no red to run.
Build the feedback loop first (a runner, one passing case), or write characterization tests for legacy seams.
Don't fake it.

## Bugs

A reproduced bug is a red test: write the repro as a failing test, make it green, and it stays as a regression test.
This is how `diagnose` closes the loop.
