---
name: guide
description: The router for the solve skill set - say what you're trying to do and it points you to the right skill. Use it when you're not sure where to start or which step comes next. It orients; it doesn't do the work.
---

# guide - which skill, when

Point to the next skill (and the one after it, when they go as a pair) and say why in a line; don't do its work. Torn between two -> ask the one question that decides. Nothing in the set fits -> say so.

## Where to enter

What you already know sets the entry, not whether it's a feature or a bug:

- **The problem isn't clear** - can't yet name what hurts, for whom, or how you'd know it's fixed -> `sharpen`. A fuzzy bug ("it feels slow") enters here too.
- **The problem is clear, the cause isn't** - it misbehaves and you don't know why -> `diagnose`.
- **An issue for unattended preparation** - `triage` chooses `contained`, `needs-shaping` or `needs-human` based on scope and who can make the decisions.
- **Both are clear, just work to cut** -> `to-tickets` to split it, or `ship` if it's already one startable slice. Came from outside (someone else's issue, a handed-down ticket)? `pre-check` first.
- **Configuring the repo** (first time or later) - labels up front, slice delivery, a custom lane-worktree path or bootstrap -> `setup`. Optional: without it the defaults apply; the repo needs a GitHub remote either way.

## Moving it forward

Each step consumes what the last one left, in order:

- A brief -> `to-spec`: the PRD; publishes the epic.
- A spec -> `to-tickets`: agent-ready slices.
- A startable ticket, or a whole epic to drain unattended -> `ship`; `tdd` / `code-review` when they earn it.
- An integration PR you've read and accept -> `land`: merges it, then closes out the lane worktrees, epic branch and epic issue. `ship` stops before this on purpose - accepting the feature is yours, so this is the one step you start.
- Sat a while, came from outside, or didn't come from `sharpen` -> `pre-check` before it advances. Otherwise skip it - in particular when you just sharpened and are building now.

## Reach for these any time

- Stress-test an idea, plan or decision, nothing written -> `follow:pushback` (`sharpen` invokes it for a raw idea).
- External facts before you can decide -> `research`.
- A design question talk can't settle -> `prototype`: throwaway, code or not; the output is a decision.
- Pin down a term or record a hard decision -> `vocab`.
- Drive a change test-first at a seam -> `tdd`.
- Review a diff or PR against standards and the spec -> `code-review`; post that review - inline comments, a ticket, an ADR -> `code-post`.
- Judge, fix and reply to review comments on your own PR -> `code-resolve`.
- Hit something that isn't this task's job, want it on record without fixing it -> `file-issue`: one GitHub issue, approved before publishing (unless `code-resolve` invokes it); `sharpen` or `diagnose` picks it up later.
