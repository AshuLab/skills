---
name: diagnose
description: Diagnose a hard bug or performance regression - a flaky failure, a slowdown since a known-good state, behavior that doesn't add up - by building a reliable feedback loop before theorizing. Finds and explains the cause; fixes only once approved. Use it when you start from a bug, not a new idea.
---

# diagnose - build the loop, then theorize

Diagnose finds and explains; the code stays untouched until a person approves a fix (step 4).

## 1. Build a reproduction loop

A loop the agent runs on its own that reproduces the bug **on demand**, **fast** (seconds), with an unambiguous **red / green**.
- **Flaky** -> red = any failure in N runs, N large enough that the bug always shows; green = N/N. State the rate.
- A manual step (a human must click) -> script everything around it.
- **Performance** -> red is a metric outside the known-good state's spread across runs.
- The script lives in `$TMPDIR`, not the repo.
- **No loop possible** -> say why and what would make one. Someone to answer -> ask before going on; unattended -> go on, theorizing only as a last resort, and step 4 reports the cause as unconfirmed. Steps 2 and 5 run only as far as they don't need the loop.

## 2. Localize

Bisect between the last known-good state and the broken one - commits or input - until the cause is cornered.

## 3. Theorize - with the loop running

Confirm or kill each hypothesis against the loop, one change at a time. Probes (logging, a temporary tweak) are fine - revert each before moving on.

## 4. Report, then stop

First leave the repo as you found it: every probe reverted, any bisect you started reset, `git status` clean of your changes.

Report, in this order:
- the **cause** - one or two sentences, and the evidence from the loop,
- what you **ruled out**, briefly,
- the **fix** - what to change and where; real alternatives with a lean,
- the **risk** - what else the fix touches.

Cause not confirmed -> say so and name what would confirm it; never dress a guess up as a diagnosis.

Then wait: no edit, commit or push until a person picks a fix or has explicitly delegated the pick. An agent running this skill hands the report to whoever invoked it; it approves a fix only with that delegation. Nobody can answer (unattended) -> the report is the result: hand it over and stop - never pick a fix on the person's behalf.

## 5. Fix and lock it

Once approved, turn the reproduction into a regression test via `tdd` - red becomes green and stays green. No seam -> test through the existing boundary; ask before extracting anything.

## 6. Short post-mortem

Why didn't an existing test catch it? "There was no seam to test it" is a design gap worth fixing, not just a bug to close.

Give the gap a home, not a chat note: a decision that passes `vocab`'s ADR test -> an ADR via `vocab`; work someone has to do -> a raw issue via `file-issue`; neither -> say so and drop it.
