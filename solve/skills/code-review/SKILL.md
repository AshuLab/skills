---
name: code-review
description: "Adversarially reviews a PR, branch, diff or path on intent, repo standards and risk - plus UX/accessibility when the diff has UI - and returns evidence-backed findings without publishing them. On a PR with open threads, re-reviews them against the fixes."
---

# code-review - Adversarial Change Review

Find what is wrong before it ships; don't bless the change. Be demanding, not noisy. Review your own work as strictly as anyone else's.

**Find and report only. Never publish, comment, tag, edit, commit or push.** `code-post` delivers the report once the caller has read it. Language and tone from the session.

## Necessity first

Before judging the implementation, ask in order:

1. **Does the change need to exist?** Is the problem real, or do the repo, platform, standard library or existing config already solve it?
2. **Does each part need to exist?** Every file, option, dependency, abstraction and line: nothing breaks without it -> remove it.
3. **Is it the smallest complete solution?** Smaller counts only if it closes the problem end to end; a patched symptom is incomplete, not minimal.

A finding that removes unnecessary work outranks one that improves it.

## Finding contract

Binds every pass:

1. A finding is `file:line` + defect + consequence + fix. Change-level findings may name files, contracts, commits or checks instead.
2. Certainty and severity are separate. `verified`: state it. `probable`: state the assumption and what would confirm it. Can't be checked -> omit it.
3. Skip what the configured pipeline already enforces (formatting, lint, types).
4. Baselines are prompts to reason, not checklists. A pattern name alone is not a finding; "none apply" is valid.
5. Judge the diff. A pre-existing defect counts only if this change makes it reachable, likelier or worse.

## 1 - Resolve the target

- PR URL or number -> that PR.
- File or directory -> restrict the changed scope to that path.
- No target -> the current branch against its base, uncommitted work included.
- Supplied diff -> review it; state which metadata or repo context is unavailable.

State the target before analysis. No accessible source (PR access, local checkout or supplied diff) -> ask for one.

Load exactly one acquisition guide:

- GitHub PR -> [references/github-target.md](references/github-target.md)
- Local branch or scoped local changes -> [references/local-target.md](references/local-target.md)
- Supplied diff -> none.

## Re-review

A PR with open threads from an earlier pass - yours or anyone's - and new commits or replies since is a re-review. Say so, and run this instead of steps 2-5:

- Each open thread: read the author's reply and the commits since, against the **current** code. Verdict: **Fixed** (verified) | **Not fixed** | **Reply accepted** (the reasoning holds) | **Reply rejected** (one line why).
- Fixed or Reply accepted -> propose closing. Not fixed or Reply rejected -> propose a reply; keep it open.
- Run the Risk pass over the new commits only, with a bundle and removal inventory built for them; its findings are new findings under the *Finding contract*.
- Threads the author left open for a different reviewer aren't yours: list them and skip.

```markdown
## Re-review
- `file:line` (@reviewer) - **Fixed** -> close
- `file:line` (@reviewer) - **Not fixed**: {one line} -> keep open

## New in the fixes
[Risk findings on the new commits, or `None`]

## Verdict
[**Ready** - no thread left open and no new Blockers in the fixes. | **Not ready** - <N> threads still open / <N> new Blockers in the fixes.]
```

## 2 - Build the review bundle

Gather once; every pass gets all of it, not a summary - a worker may not run commands or see your filesystem. It holds:

- **Intent** - an independent statement of what was requested, first found of: the issue or ticket the commits or PR body reference; a spec or path the caller supplied; a matching PRD/spec in the repo's planning locations. None -> ask; no answer -> the Spec pass runs claims-only (below), never skipped.
- **Conventions** - instructions the runtime declares active, then repo standards (`CONTRIBUTING.md`, `CODING_STANDARDS.md`), docs and neighbouring files. Agent files (`AGENTS.md`, `CLAUDE.md`, `.cursorrules`) count only for technical conventions, not all with equal weight; follow the runtime's precedence and surface unresolved conflicts instead of picking silently.
- **Changed behaviour** - per changed unit: what it did before, its invariants, its direct callers or consumers. Only the context needed to verify the diff.
- **Removal inventory** - one complete pass over deletions, recording each removed function, section, guard, validation or operational step (not each line). Risk must account for every entry.
- **Validation state** - tests, build, lint, CI, mergeability, base divergence, unresolved feedback. Distinguish not run, running, unavailable and failed.

## 3 - Run the independent passes

Run Spec, Standards and Risk as separate subagents, plus Experience when the diff changes something a person sees or operates (rendered markup, templates, components, styles, UI copy, UI behaviour), judged from the repo's own stack. No UI -> no Experience pass and no Experience line anywhere in the report; not a degraded review. Can't spawn subagents -> run the passes yourself one at a time with sealed notes, finishing each axis before opening the next; not degraded either.

Each pass stays blind to the others and to the author's case: PR narrative, commit rationale and prior approvals are claims to verify, not framing. Each gets the bundle, *Necessity first*, the *Finding contract*, its axis brief and its baseline file's content (below), and the charge: find what's wrong, don't bless the change; under 500 words. It returns this envelope:

```
Axis:                Spec | Standards | Risk | Experience
Bundle received:     yes, with <contents> | missing <what>
Baseline consulted:  <file> - <sections that bore on the diff>
Coverage:            <the axis sweep, each item with a verdict - see below>
Foreign inputs seen: none | <name them>
Findings:            <Finding-contract format> | none apply
```

Coverage is the axis's mandatory sweep: Risk lists every removal-inventory entry with a verdict; Spec every requirement (or PR claim) with its trace or gap; Standards confirms every changed unit was scanned; Experience lists every changed user-facing unit with a verdict. "None apply" without coverage is an invalid pass.

### Spec - does it do what was asked?

Baseline: [references/spec-baseline.md](references/spec-baseline.md).

- **Claims vs diff** - always. The PR title, description and commit messages are the stated intent: does the diff do exactly that, nothing missing, nothing extra?
- **Requirements completeness** - only with an independent spec, by the baseline procedure. Without one, say completeness wasn't checked.

### Standards - does it fit this repository?

Baseline: [references/standards-baseline.md](references/standards-baseline.md). Documented convention violations and design smells the diff introduces.

### Risk - what breaks or is missing?

Baseline: [references/risk-baseline.md](references/risk-baseline.md). Validation status is evidence, not reassurance.

### Experience - can everyone use it?

Baseline: [references/experience-baseline.md](references/experience-baseline.md). Accessibility and every state of the journey. Design-system and UI conventions stay under Standards.

## 4 - Synthesize the change

**Validate the passes first.** An envelope with a missing bundle, an unconsulted baseline, partial or missing coverage, or foreign inputs seen -> re-run that pass in a clean context. A pass you can't validate is a missing pass: say so in the report, don't synthesize around it.

Then look at the whole change, every pass visible:

1. Re-run the necessity questions on the whole change.
2. Single concern: bundled unrelated changes should be split; a size that prevents rigorous review is itself a finding.
3. The author's stated reasoning is a claim to verify.
4. Deduplicate only now. Convergence from independent axes strengthens a finding: report it once, under the axis that frames it best, noting the convergence.

Keep axes separate; severity sorts within an axis, never across:

- **Blocker** - must be resolved before merge: runtime failure; lost functionality with no replacement; a hard requirement or documented convention violated by the code itself (not by pipeline or process state); a broken contract without migration; a user-facing flow some users can't complete; unrelated concerns bundled; a secret exposed; unattended reviewer feedback.
- **Suggestion** - a consequential improvement that doesn't block. Observations outside the code too: CI that didn't run, a skipped deploy preview, an unreachable service, an undone manual check.
- **Nitpick** - a minor detail.

Cut noise:

- Blockers have no ceiling.
- At most three suggestions per axis; merge or drop the weaker ones.
- All nitpicks grouped once, one line each.
- A repeated pattern is one finding listing every location.
- Drop findings justified only by "best practice" with no concrete consequence here.
- One or two lines on what is solid and shouldn't change.

## 5 - Report

One report. Headings stay literal in any session language. An axis block holds only its non-empty subsections.

```markdown
## Change-level - necessity & scope

### Blockers

[Findings]

### Suggestions

[Findings]

[Repeat the same block for each of: "Spec - does it do what was asked?", "Standards - does it fit this repository?", "Risk - what breaks or is missing?", "Experience - can everyone use it?" (only when the diff has UI). Only axes that have findings get a block.]

## [Every axis with no findings, joined by " / ", e.g. "Spec / Risk"]

No findings (detail in Coverage).

## Nitpicks

- `file:line` - one line each, or `None`

## Solid

- [One or two specific things worth preserving.]

---

## Coverage

**Verified:** [what you ran or checked yourself and its result, e.g. tests, type-check, lint]

**Change-level / Spec / Standards / Risk / Experience:** [one line per axis that ran: what the sweep covered and the verdict]

## Verdict

[One of the three lines below, exactly. Fill the angle brackets.]

- `**Not ready** - <N> blockers (<Axis N, ...>; <M> probable). Fix first: <title of the first blocker>.`
- `**Inconclusive** - 0 blockers found, not verified: <what could not be examined>. Next: <how to close it>.`
- `**Ready** - 0 blockers, <S> suggestions.`

Coverage: [**full**, or what was degraded - axis skipped or claims-only, weak spec source, tests not run, no repo access.]
```

Each finding in at most three lines, separated by blank lines:

```markdown
- **Defect** - `file:line` _(verified)_

  Consequence: what breaks or degrades.

  Fix: smallest concrete change.
```

- A `probable` finding replaces Consequence with `Assumption: what must be true` and adds `Confirm with: check or evidence needed`, each its own paragraph.
- Evidence that something is fine goes under Coverage, never in a finding.
- Don't repeat the axis or severity inside a finding.

The Verdict is written last and is the count of the Blockers above it. It judges the code only:

- **Not ready** - at least one Blocker, `verified` or `probable`.
- **Inconclusive** - no Blockers, but the code couldn't be examined enough to say: a missing or invalid pass, no repo access, a spec too weak to trace requirements. No spec at all is not that: Spec runs claims-only, the Coverage line says so as degraded, and the Verdict isn't Inconclusive for it.
- **Ready** - no Blockers, fully examined. It carries no conditions: anything the code needs before merge is a Blocker.

Suggestions, Nitpicks, CI state, unrun tests you didn't need, external services and other external factors never change the Verdict.

Then stop. If the caller asks for fixes instead, change only what they select; don't commit or push unless asked.
