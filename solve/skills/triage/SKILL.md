---
name: triage
description: Route a GitHub issue for unattended preparation as contained (clear, narrow scope), needs-shaping (refine within a written envelope) or needs-human (a person decides first). Records the route in a comment and an issue label.
---

# triage - route before anyone spends

Nobody answers this run. Never ask; every path ends in a route.

## The envelope

An agent may decide:

- wording, placement and casing of text the issue asks to change, inside the repo's copy rules;
- layout of a screen that shows the same data;
- code structure, names, refactors that serve the change;
- tests: where and what;
- slicing, and publishing tickets without approval;
- reusing an existing token, component, helper or pattern as the repo uses it;
- moving an existing literal into a token with the same value.

Always a person's call:

- security, auth, secrets, personal data;
- an API contract change clients would notice;
- data model or storage;
- a new dependency, service or infrastructure;
- a new visual value (colour, size, spacing, font) not already a token, or a token that breaks an accessibility rule;
- options that differ in what a user gets, not in cost to build;
- a requested change that doesn't solve the problem the issue states.

In doubt -> outside.

## 1. Read

- `gh issue view <n> --comments`; the repo's `AGENTS.md`/`CLAUDE.md`, ADRs, glossary, `docs/agents/solve.md`; the code it touches. Look facts up.
- Overlap: `gh issue list --state open --search "<2-3 keywords>"`. Same ask open -> `needs-human`, question "duplicate of #N?". Never close an issue.
- Earlier triage comment -> this is a re-run: a person's replies since settle the questions they answer; route again from there and post a new comment.

## 2. Bug -> diagnose

Reports broken behaviour -> run `diagnose` unattended first; its report goes in the comment, and its fix options are decisions for step 3. New or changed behaviour -> skip.

## 3. Decisions

List every decision the change needs, with options, each marked inside or outside the envelope.
A request that breaks a repo rule (ADR, accessibility, convention) is a decision too.

## 4. Route

- **`needs-human`** - any decision falls outside the envelope or you are unsure whether you can make it. Leave the decision as a question for a person.
- **`contained`** - all decisions are inside the envelope and the change has clear, narrow scope (one area, one PR, no new term or ADR). Prepare it as a one-slice epic.
- **`needs-shaping`** - all decisions are inside the envelope and the work needs more definition (several areas, a new term, an ADR-worthy choice, or more than one slice). Leave a written envelope for `sharpen`, `to-spec` and `to-tickets`.

If a `contained` candidate already has an epic branch (`to-tickets`' *Hand off the epic*, step 2) or a sub-issue, use `needs-human` and say which exists.

## 5. Comment

One comment (`gh issue comment <n> --body-file <file>`):

- **Route** - write `contained`, `needs-shaping` or `needs-human` verbatim, and give one line explaining why.
- **Diagnosis** - bugs only.
- **Decisions** - each *decided* (choice, why) or *for a person* (options, trade-off one line each, no lean on product calls).
- **Envelope** - `needs-shaping` only: both lists above, verbatim, plus "sharpen, to-spec and to-tickets decide everything inside without stopping and stop on anything outside".

Then set the matching route label: remove any other `solve:triage:*` and `solve:raw` the issue carries, and add `solve:triage:contained`, `solve:triage:needs-shaping` or `solve:triage:needs-human`.

## 6. Contained -> one-slice epic, ready

1. Spec: `docs/specs/<feature>.md` in `to-spec`'s `SPEC-FORMAT.md`, a seam per story, `Status: spec`, `Source: owner/repo#<n>`.
2. Epic: publish it as `to-spec`'s *Publish the epic* does (update this issue).
3. Slice: one ticket in `to-tickets`' *Ticket format*, published as its *Publish the slices* does, no blockers.
4. Hand off and mark ready: `to-tickets`' *Hand off the epic*.

Never commit to the base branch. Write no code.

## Done

Report the route and the comment link. For `contained`, include the spec path, slice number and epic branch.
