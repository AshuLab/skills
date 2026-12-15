# Spec format

One file, `docs/specs/<feature>.md`, matures in stages: `sharpen` writes the **brief** (`Status: sharpening`) to hold the thinking; `to-spec` consumes it into the final **PRD** (`Status: spec`) and publishes it as the epic issue. `land` closing that issue once the epic merges is the terminal signal; the file's `Status:` never changes after that.
The PRD carries no scaffolding, only the result; what lost along the way is recorded in Decisions, since the brief is rewritten before anything is committed. The file is canonical - the epic issue's body is published from it.

**Prose style** - flowing prose, one line per paragraph, never hard-wrapped to a fixed width.

## Brief (`Status: sharpening`) - by `sharpen`

Under the title: `Status: sharpening`, plus `Source: owner/repo#NNN` if it came from an existing issue.

- **Problem** - who hurts and how we know.
- **Direction** - the chosen shape of the solution, not the detail; with the alternatives that lost, and why.
- **Out of scope** - what we are explicitly NOT doing.
- **Open questions** - what's unresolved (candidates for `research` / `prototype`).

## PRD (`Status: spec`) - by `to-spec`, consuming the brief

- **Problem** - kept as-is.
- **Solution** - the detailed fix; absorbs Direction.
- **Scope** - numbered user stories, small and verifiable, one per line: `N. <story> - done when <observable> - seam: <interface>` (or `- no tests: <why>`).
- **Decisions** - implementation calls (link ADRs, don't restate), and a **Lost** list: every alternative Direction cut, plus any ruled out since, each with why. A decision clearest **as code** - a type shape, schema, signature or state machine - goes inline, trimmed to the decision (not a working demo); the ticket inherits it.
- **Out of scope** - kept as-is.
- **Open questions** - only if still genuinely open (see the skill).

## Template

```
# <feature>

Status: spec

## Problem
## Solution
## Scope
1. <story> - done when <observable> - seam: <interface>
## Decisions
## Out of scope
## Open questions   (only if genuinely still open - otherwise omit)
```
