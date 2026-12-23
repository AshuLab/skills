# solve - skills for the app development cycle

A set of skills that take an idea from raw to shipped, through phases with clear boundaries - a system where each skill has one responsibility and composes with the others, not a bag of loose commands.

The value is upstream, in thinking well. The set doesn't orchestrate the coding itself - the model already does that well. It gives you structure to *think* (sharpen -> to-spec -> to-tickets) and optional discipline to *execute* (tdd, code-review, code-post, code-resolve).

## Getting started

Claude Code:

```
/plugin marketplace add AshuLab/skills
/plugin install solve@ashulab
```

Codex native plugin, from the repository root:

```
codex plugin marketplace add .
codex plugin add solve@ashulab-local
```

Codex and other agents, skills-only:

```
npx skills@latest add AshuLab/skills
```

Examples use Claude Code's `/solve:<name>`; the native Codex plugin uses `$solve:<name>`, a skills-only install `$<name>`. Restart the session so the skills load, then:

1. **`/solve:setup`** - optional: creates the `solve:*` labels, picks how slices are delivered (a PR each, or a local merge) and where a parallel batch's lane worktrees go and how they boot, and writes `docs/agents/solve.md` (tracker, branching, lane worktrees) and `docs/agents/solve-flow.md` (the flow). Skipped, the lane defaults apply, but only `solve:raw` gets created on first use - the other `solve:*` labels come from `setup`, so run it once before `to-spec` publishes. Either way the repo needs a GitHub remote.
2. **`/solve:sharpen <your idea>`** - checks it isn't already built, captures the thinking as glossary entries and ADRs, and leaves a brief at `docs/specs/<feature>.md`. A raw idea gets grilled first by `/follow:pushback` (install `follow`, or `sharpen` walks the questions itself).
3. **`/solve:to-spec`** - turns the brief into a PRD - each story with how it's verified and where it's tested - asks the product calls before writing, and publishes it as the epic issue.
4. **`/solve:to-tickets`** - cuts the PRD into vertical slices, each citing the story it delivers, with a definition of done and blocking edges. Its last step is the **hand-off**: the epic branch goes to the remote with the design artifacts as its first commit, the tree goes back where it was, and the epic is marked `solve:ready`.
5. **`/solve:ship <ticket>`** - claims it, builds it, closes the loop. Hand it the **epic** and it drains every slice in dependency order, unattended, ending at a draft integration PR.
6. **`/solve:land <epic>`** - after *you* read the integration PR and accept it: merges it and cleans up what the drain left (lane worktrees, epic and slice branches, the epic issue). `ship` stops short of this on purpose; `land` is where a person says go.

Not sure which step you're on? **`/solve:guide`**. Just want to be grilled, with nothing written down? **`/follow:pushback`**.

## The map

```
guide | router - tells you which skill to reach for

Setup (once per repo, optional; safe to run again)
  | setup - labels, slice delivery (github|local), lane-worktree path and bootstrap,
      docs/agents/solve.md + solve-flow.md

Main flow | idea -> shipped
  sharpen -> to-spec -> to-tickets -> ship -> land
    | sharpen - reality-check, grill a raw idea (via follow:pushback), keep the trail, leave a brief
    | to-spec - the brief becomes a PRD and the epic issue - no new interview; its real call
      is where each story gets tested
    | to-tickets - vertical slices + blocking edges + definitions of done; then the hand-off
    | ship - carry a ticket to done, or drain a whole epic into a draft integration PR
    | land - you accept the integration PR: merge it, clean up. The one step a person starts.
  -> build the middle freely, or hand it to a specialized skill; reach for
    tdd / code-review / code-resolve when they earn it

  | pre-check - optional gate when there's distance (time passed, or it didn't come from
    sharpen): still applies? + labels/milestone. Skip it when you just sharpened.

Cross-cutting | invoke anytime
  | vocab - domain glossary + architecture decision records (ADRs)
  | tdd - red -> green at an agreed seam; optional, never mandatory
  | code-review - adversarial review on spec, standards and risk, plus experience (UX,
    accessibility) when the diff has UI; re-reviews open threads against the fixes
  | code-post - deliver that review: inline comments, a ticket, an ADR, or thread closes
  | code-resolve - judge, fix and reply to the review comments on your PR, unattended;
    closes Suggestions and Nitpicks, leaves Blockers and open questions to their reviewer

Feed the thinking | evidence for sharpen
  | research - primary sources, in the background, saved in the repo
  | prototype - a throwaway thing (code, mockup, draft) to settle a design question

On-ramps | you don't always start from a new idea
  | diagnose - hard bug / performance regression
  | triage - route an issue for unattended preparation

Parking | found along the way, not for now
  | file-issue - one raw GitHub issue (approved first), then back to work;
      sharpen or diagnose picks it up later
```

Each boundary is a **guard**: it forces you to close the previous phase before moving on - that's what stops you coding a half-baked idea.
The `sharpen` / `to-spec` boundary earns its keep twice. `to-spec` runs no new interview, so a gap it finds while writing comes back as a question - or goes back to `sharpen` - instead of getting patched over mid-draft. And it's the last stop before the work becomes **visible to other people**: `to-spec` publishes the epic issue, so the brief gets a human read before anything lands in your team's repo.

## Unattended triage

`triage` records the route and the reason in an issue comment and applies its matching label. The route depends on scope and who can make the decisions.

| Label | When it applies | What happens next |
| --- | --- | --- |
| `solve:triage:contained` | The change is clear and narrow enough to prepare directly. | `triage` writes the spec, publishes one ticket and runs the `to-tickets` hand-off. |
| `solve:triage:needs-shaping` | The work needs more definition, and Solve can make the decisions within a written envelope. | `sharpen`, `to-spec` and `to-tickets` use that envelope to prepare the work. |
| `solve:triage:needs-human` | A person needs to make a decision before preparation can continue. | `triage` leaves the question on the issue and stops. |

Both preparation routes set `solve:ready` after the tickets are published and the design artifacts are verified on the remote. Run `setup` to create the route labels and `solve:ready`.

## Design principles (non-negotiable - otherwise it's a collection, not a system)

- **One responsibility per skill.** If `to-spec` starts creating tickets, the guard breaks.
- **The value is upstream.** The set structures *thinking*, not coding. There's no build orchestrator - a good ticket is the instruction.
- **Less, on purpose.** Reuse before building, delete before adding, three lines before an abstraction. Every phase biases toward *not* writing code - never toward not caring: safety and correctness aren't negotiable.
- **Composition over monolith.** `sharpen` calls `vocab` for ADRs and `follow:pushback` for the grill; skills compose instead of duplicating.
- **Optional by design.** `pre-check`, `tdd`, `code-review`, `code-post` and `code-resolve` are invoked when they earn it, never forced as pipeline steps.
- **State lives in artifacts, not the conversation.** Glossary, ADRs, specs, research and tickets are files or issues, so the flow survives across sessions.
- **Written for a caller, not a user.** The caller is whoever invokes a skill - a person, or an agent acting for one. A person is named only where accountability matters (an explicit delegation, a decision that must stay human). A skill never assumes someone is there to answer: without an answer it hands over what it prepared and stops - it never picks a person's call for them.
- **Primary sources.** Decisions rest on official docs, source code and specs, not memory.
- **Reality-check before sharpening.** A cheap look at the code *and* the docs comes first.

## Running on Claude Code and Codex

The skills name capabilities, not provider tools, so each harness uses its own:

- **Questions.** Closed, tactical choices use the harness's choice UI when there is one, prose otherwise; `sharpen` always asks in prose when its read overturns the framing.
- **Subagents.** `research` runs in a background subagent when supported; `code-review` runs its axes as independent passes (parallel when supported, sequential with sealed notes otherwise); `ship` builds each slice in a fresh subagent.
- **Web access.** `research` reads official docs and first-party sources directly.

## Artifacts

```
docs/
  agents/solve.md           <- setup: tracker, branching, lane worktrees for THIS repo (CLAUDE.md/AGENTS.md points here)
  agents/solve-flow.md      <- setup: the flow, who does what (CLAUDE.md/AGENTS.md points here)
  glossary.md               <- vocab: index, one line per topic
  glossary/<topic>.md       <- vocab: the terms of one topic
  adr/README.md             <- vocab: index of ADRs, grouped by topic
  adr/<topic>/NNNN-title.md <- vocab: one ADR, numbered globally
  specs/<feature>.md        <- sharpen (brief) -> to-spec (PRD, published as the epic issue)
  research/<topic>.md       <- research: findings, every claim cited
```

All of it is committed and versioned, not scratch. Epics and tickets are GitHub Issues:

- `to-spec` publishes the PRD as the epic issue (`solve:epic`). The file stays canonical - re-runs publish the issue body from it - and each Scope story carries its "done when" and its testing seam.
- `to-tickets` publishes each slice as a sub-issue (`solve:ticket` + `solve:refined`) with real `blocked-by` edges - native GitHub features via `gh`, no Projects v2. Each ticket quotes the story it delivers and names that story's seam.
- The **hand-off** (end of `to-tickets`) publishes the design artifacts (spec, ADRs, glossary edits, research findings) as the first commit on the epic branch and verifies the push. Once the tickets are published and the artifacts are on the remote, `to-tickets` sets `solve:ready` on the open issue. `setup` creates the label.
- `ship` merges each slice into the feature's **epic branch** - off it, or off its blocker when stacked - **merge-only**, never squash or rebase. Once every slice is closed: one draft integration PR (epic -> destination), labelled `solve:epic`, with `Closes #<epic>`, any **Unresolved slice checks**, any **Issues to file** an unattended drain found but didn't publish, and the lane cleanup for `land`.
- `file-issue` publishes a raw issue (`solve:raw`) - a parked finding, not a ticket.
- `vocab` keeps the glossary and ADRs as files, sorted by topic with an index each, so a reader opens only the part that matters.

A **GitHub remote is required**: issues, the epic branch and the integration PR live there in both delivery modes, and no branch is deleted before its merge is proven. Also needed: git 2.40+, `gh` 2.94+ with triage permission on the repo, and on GitHub Enterprise Server 3.19+ (below it, blocking edges fail silently).

Also:

- **Slice delivery is a mode: `github` (default) or `local`.** `github`: each slice is its own PR, merged server-side. `local`: no slice PRs - `ship` merges each slice with a merge commit and pushes only the epic branch, for repos where a CI run per slice is the cost. Each mode is one whole file of `ship` (`SLICES-GITHUB.md`, `SLICES-LOCAL.md`), read instead of the other.
- **Epics drain in the shared tree; only a parallel batch uses worktrees.** `ship` builds up to 3 slices at once, each in a **lane** worktree (`~/.solve/worktrees/<repo>/<feature>--lane-<N>/` by default), reused round after round; path and bootstrap come from `docs/agents/solve.md`. Two epics don't drain in one clone - `ship` stops when it finds another epic's lanes or branch; use another clone for the second. `ship` never removes a lane; it lists them in the integration PR for `land`.
- **A drain can resume.** Re-run on the same epic, `ship` picks up its own unfinished slices (claimed and with a branch or PR) before new ones.
- `code-review` and `diagnose` persist no file - their output is feedback. `code-resolve` writes to the PR (replies, a summary, deferred items) and files out-of-scope comments as issues. `code-post` turns findings into PR comments, a ticket or an ADR. A design gap from `diagnose` becomes an ADR via `vocab`, or a raw issue via `file-issue`.
- **Agent scratch** - repro scripts, intermediate output, reports, throwaway drafts - goes to `$TMPDIR`, never the repo. A repro worth keeping becomes a regression test.

## Skills

| Skill        | Layer         | Invoked by              |
|--------------|---------------|-------------------------|
| setup        | infra         | you (once)              |
| vocab        | cross-cutting | sharpen / prototype / diagnose / you |
| sharpen      | main          | you                     |
| to-spec      | main          | you                     |
| to-tickets   | main          | you                     |
| ship         | main          | you                     |
| land         | main          | you (after reviewing)   |
| pre-check    | gate          | you / ship              |
| tdd          | cross-cutting | you / diagnose / ship   |
| code-review  | cross-cutting | you                     |
| code-post    | cross-cutting | you (after reading it)  |
| code-resolve | cross-cutting | you                     |
| research     | feed          | you / sharpen           |
| prototype    | feed          | you / sharpen           |
| diagnose     | on-ramp       | you                     |
| triage       | on-ramp       | you / an orchestrator   |
| file-issue   | parking       | you / code-resolve / ship |
| guide        | router        | you                     |

## Status

All 17 skills drafted; the grill (`pushback`) lives in the `follow` set.
The thinking chain (sharpen -> to-spec -> to-tickets) was dogfooded against real repos, before `sharpen` handed its grilling to `follow:pushback`.
Every skill has been exercised in dry-run scenarios. Still unproven on real code: the execution skills (ship, land, tdd, code-review, code-post, code-resolve), plus diagnose, file-issue, prototype, pre-check and guide.
