# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## solve 0.35.0

- `triage`: **new skill - routes a GitHub issue for unattended preparation.** It lists the decisions the change needs, checks each against a fixed envelope of what an agent may decide, and records the route in an issue comment and a label: `solve:triage:contained` (it prepares a one-slice epic and hands it off), `solve:triage:needs-shaping` (it leaves a written envelope for the next skills) or `solve:triage:needs-human` (it leaves the question and stops). A bug goes through `diagnose` first. It writes no code.
- `sharpen`, `to-spec`, `to-tickets`: **an unattended path.** On an issue triaged `needs-shaping` with an envelope, they decide what falls inside it without asking; anything outside, or in doubt, becomes a **Stopped in <skill>** comment and the run stops.
- **Breaking: `solve:epic:ready` is now `solve:ready`.** Re-run `/solve:setup` in repos already configured: it creates `solve:ready` and the `solve:triage:*` labels, and `to-tickets` reports `solve:ready` missing until then. The old label is not removed or migrated; anything that reads it has to switch.
- `README`: documents unattended triage and the required `git` / `gh` versions, and drops the list of epic state labels owned by the external orchestrator.

## solve 0.34.1

- `ship`: the open-slices check reads `.subIssues.nodes[]`; the old filter always errored, because `gh` returns an object there, not a list.

## solve 0.34.0

- `ship`: **a freed lane drops its build output.** Once a slice merges and its lane is parked, the draining agent deletes the compiler and bundler output there, so lanes stop piling up gigabytes between rounds and until `land`. Dependencies, downloads and linked config stay; the lane's next slice compiles cold.

## solve 0.33.0

- **Every skill is rewritten shorter.** Most of the diff is prose tightening with no change in meaning: fewer rationale paragraphs, more bullets, shorter descriptions, the ASCII diagrams in `land` and `guide` gone, the multi-example report in `ship` cut to one example plus a field list. The two delivery-mode files in `ship` lose the policy they duplicated.
- `ship`: **a drain resumes its own unfinished work first.** Open slices of this epic assigned to `@me` that carry a ship marker (a slice branch or PR) are routed by how far they got and go before new ones. A slice assigned to someone else, or stacked on a blocker branch that doesn't exist, is not built.
- `ship`: **a refused merge that isn't a conflict is its own stop** (pending checks past the bound, required review, merge queue, protection rule, hook). The slice stays `ready-to-merge` and claimed; the drain stops at once if every merge into the epic branch is refused. In `github` mode a slice PR is reused when it exists, never merged with `--admin` or `--auto`, and waits on required checks (max 2h) before every merge.
- `ship`: **report contract.** A missing or malformed report counts as `stopped`. A `file-issue` draft in `note` is published when a person is present; otherwise it becomes a `<!-- ship:issue-draft -->` comment and the integration PR lists it under **Issues to file** (`land` shows it too). `uiImpact` is an optional report field.
- `ship`: **scope and verification.** The spec is read from the ticket's linked file on the epic branch. A bug the slice doesn't need is filed, not fixed; a base that is red on both sides isn't fixed either. Verified definition-of-done boxes are ticked in the issue before reporting. No slice of an epic edits the shared changelog - the epic's one entry lands with the integration PR.
- `land`: **an already-merged epic skips the gates and the merge** and still shows the plan. Several open or merged PRs ask which one. A suite that fails on the destination too is reported and proceeds. Cleanup proves the epic branch first and removes nothing if it isn't provably merged.
- `setup`: `git fetch` and the behind/diverged check run before anything is written. Bad answers to the slice-delivery question are re-asked, destination and branch type are validated with `git check-ref-format`, and a downloaded bootstrap needs its exact command confirmed. The *find the next startable slice* operation now returns the whole sorted set so a parallel batch can take up to 3.
- `to-spec`: **open questions that are the user's call are asked before the spec is rewritten** (unattended: commented on the epic, nothing published). Scope stories use `N. story - done when <observable> - seam: <interface>`; Decisions gain a **Lost** list. A spec sent back by `pre-check` or `to-tickets` is revised in place.
- `to-tickets`: each slice quotes its spec story in full and its tests box reads `tests at story N's seam: <interface>`. Slices get only `solve:ticket` + `solve:refined`.
- `code-review`: a re-review runs the Risk pass over the new commits. `Ready` carries no conditions, and a review with no spec runs claims-only and says "degraded" instead of `Inconclusive`. The baselines no longer carry per-prompt remedies.
- `code-post`: **an explicit five-rule delivery contract.** The `**Blocker:**` marker sits in its own paragraph, nitpicks are offered for dropping only in the stop package, and a Blocker raised by another reviewer is never closed on re-review.
- `code-resolve`: starts on the PR branch fast-forwarded and never touches pre-existing uncommitted changes. Pasted comments skip the ownership and tree checks and leave fixes uncommitted. A fix that can't be validated still lands, flagged. After a preview it reverts what wasn't approved and re-runs the combined check.
- `file-issue`: **duplicate handling.** With a go-ahead from `code-resolve` it comments on the closest open match; a closed match gets a new issue ending with `Previously: #<n>`; in doubt, a new issue.
- `diagnose`: loop rules for flaky bugs (N runs, state the rate) and performance bugs (metric outside the known-good spread). With no loop and nobody to ask, it proceeds and reports the cause as unconfirmed. The repo is left as found.
- `pre-check`, `research`, `prototype`, `sharpen`, `tdd`, `vocab`: `research` is one file per topic and names an unreachable source as a gap; `prototype` writes the question first and hands surprises back; `tdd` reads the seam from the story's Scope line and treats "no tests" as a valid decision; `vocab` adds the ADR status `rejected` (an agent writes `proposed`, never `accepted`); `pre-check` labels a handed-down spec `solve:epic` and a ticket `solve:ticket` + `solve:refined`.
- **Removed: the bundled `ship/scripts/solve-next-startable`.** It was already unused; the same query is the *find the next startable slice* operation in `solve.md`.

## solve 0.32.0

- **Breaking: the per-epic worktree is gone - an epic always drains in the shared tree.** `ship` no longer has a Worktrees `off`/`on` mode, a "worktree this epic" request, a `worktree` exit on the pre-flight halt, or the stash carry-over; `setup` stops asking the mode, and `land` removes only lane worktrees. **Lane worktrees are unchanged** - a parallel batch still builds in up to 3, always. The **Worktrees** section of `solve.md` keeps its path, bootstrap and linked config, and a leftover `off`/`on` line is ignored. Two epics can no longer drain in one clone: *Pick the tree* stops and says so, and the second epic uses another clone. ADR 0004.
- `ship`, `setup`: **slice delivery is a mode - `github` (default) or `local`.** `setup` asks once and records it in `solve.md` under **Slice delivery**. `local` skips the slice PRs and the pushed slice branches: `ship` merges each slice into its base with a merge commit in the shared tree and pushes only the epic branch after every merge, so a CI run per slice stops being the drain's cost. Issues, the epic branch and the integration PR stay on GitHub in both modes, and `land` needs no mode-specific path (it only learns that a never-pushed slice branch is proved from the local ref and deleted locally). The epic branch is pushed after every merge, so a workflow triggered `on: push` still runs once per slice - only `pull_request`-triggered CI is skipped. ADR 0003, which amends 0002 without bringing the local tracker back.
- `ship`: **one whole file per delivery mode.** *Close the loop* steps 2-6 move out of `SKILL.md` into `SLICES-GITHUB.md` and `SLICES-LOCAL.md`, read one at a time, instead of `if local` branches inside one file; `SKILL.md` keeps what is common plus the output contract both files meet, and the policy both modes share - the check before merging and the slice-merge conflict triage (`CONFLICTS.md` is folded in) - so each mode file carries only its commands. The `github` file is today's behavior, moved.
- `setup`: the `REFERENCE.md` template has the `local` variant of **Branching operations**; `setup` writes one list into `solve.md`, never both.

## solve 0.31.0

- `vocab`: **the glossary and the ADRs are sorted by topic, so no single file grows without bound.** The model picks the topic - a short name for an area of the domain, reusing a folder that already fits and creating one only when none does - and files both artifacts under it: `docs/glossary/<topic>.md` and `docs/adr/<topic>/NNNN-title.md`, one taxonomy for both. `docs/glossary.md` and the new `docs/adr/README.md` become indexes (a line per topic, a line per ADR) that `vocab` keeps in step and readers open first. ADR numbers stay global. New: look the term up before adding it, prune a term whose concept is gone, merge thin topics, and supersede an ADR instead of deleting it. A repo that predates topics keeps its ADRs where they are (indexed under their topic); its inline glossary is sorted into topic files the first time `vocab` touches it.
- `ship`: the pre-flight accepts new *or modified* files under `docs/adr/` and `docs/glossary/` as solve's own output - an index or a superseded ADR is a modified tracked file, which used to read as unaccounted-for dirt and stop the drain.
- `to-tickets`: the hand-off describes the design artifacts as uncommitted, not untracked - an index or a superseded ADR is a modified file - and a slice links an ADR or a term through the indexes.
- `sharpen`: reads `vocab`'s indexes and opens only the topic or ADR that bears on the idea, and files its trail under topics. `setup`'s `solve-flow.md` template names the new artifact layout; a repo set up before keeps working and picks it up on the next `setup`.
- This repo's own two ADRs and ten glossary terms are sorted into topics (`ship`, `tracker`, `tickets`), with their references updated.

## solve 0.30.0

- `to-tickets`: **each slice is checked against the code it touches before the draft is shown.** A new *Check each slice's blast radius* step follows the closest existing instance of what a slice adds, and whatever depends on what it changes, and folds what has to move into the slice's definition of done as observable boxes - so a slice doesn't land half-done because the spec never named a registry, listing or consumer. *Before publishing* also checks coverage both ways (every Scope story lands in a slice; every slice traces to a story or a named spike/chore), and the draft shows the story -> slices mapping and what the blast radius added.
- `ship`: **no per-slice `code-review`; a fresh-eyes slice check before merge instead.** The optional, judgement-call review inside *Close the loop* is gone - it had no trigger, no handling of the verdict and no round limit, and it reviewed with the builder's own context. The adversarial review happens once, on the integration PR, as `solve-flow.md` -> *Reviewing* already describes; the end of a drain now points there before `land`. Before each slice merges, the draining agent dispatches a subagent that sees only the ticket and the PR diff and checks that the diff serves the slice and every definition-of-done box maps to a change. Findings get one fix round through the slice's build subagent; what survives it never halts the drain - it's merged, commented on the slice PR (`<!-- ship:slice-check -->`), carried as the slice's `note`, and listed under **Unresolved slice checks** in the integration PR body.
- `ship`: **what the ticket missed is in scope, not gold-plating.** A place the slice's blast radius reaches that the definition of done doesn't name gets built and named in the PR and the report's `note`, so the ticket's gap is visible; anything that needs a product call is still a stop.
- `ship`: **cleanup.** The draining agent's two pre-merge checks (the report sanity check and the slice check) now sit right before step 4, where they run, instead of before step 1, where they read as if they ran before the PR existed. The slice-merge conflict procedure moves to `CONFLICTS.md` (folded into the delivery-mode files in 0.32.0), read only when a merge is refused. *Pick the tree*'s dirty-tree-at-worktree-creation rules are consolidated. The misplaced "noticed your own noise" note under *Nothing startable* is gone - the slice check catches that before merge.
- `code-resolve`: **a re-run picks up a thread its reviewer answered again.** A thread carrying this flow's reply and still open is left alone only while the last message is ours; a newer message from anyone else (a re-review's "Not fixed", a reviewer pushing back) puts it back up for judgment - before, the loop could skip it forever. Also: a much shorter description (it is invoked by name, not discovered), the preview template moved out of step 6 into `references/preview.md`, read only when the caller asks to see the batch first, and `comment-target.md`'s *Interpretation* section dropped (it repeated rule 4 and step 2; rule 4 now also says to locate the commented code by content, not line number).
- `code-review`: **replies alone trigger a re-review.** A PR with open threads from an earlier pass now re-reviews on new commits *or* replies - before, a `code-resolve` run that only replied (every thread an Open question, Not applicable or Unsettled) sent the next pass into a fresh review that re-raised the same findings as duplicate threads. Also a much shorter description (it is invoked by name).
- `code-post`: **an unattended run delivers instead of holding the review back.** With no one to answer, a stop condition no longer keeps every finding off the PR: it posts what holds as written, leaves out what would need approval (findings that no longer re-verify, tickets, ADRs) and names them in one closing line of the body. An `Inconclusive` Verdict and the caller's own PR - a solo review loop - also deliver when unattended. Also a much shorter description.
- `code-resolve`: **"awaiting its reviewer" is read off the marker, not the identity.** A thread is left alone only while its last message carries `<!-- code-resolve -->`; a newer message without it - even under the same identity, as a solo loop posts both sides - puts it back up for judgment.
- `land`: **the plan shows what the review left open.** Before the yes, the plan lists unresolved review threads and the integration PR body's **Unresolved slice checks** and `code-resolve` deferred sections - listed, not gated: whether they block is the human's call. Gate 4's summary lines now say what it actually does (sub-issues + suite). Also a shorter description.

## solve 0.29.0

- `code-resolve`: **dismissals need evidence and a second look.** A `probable` can't back *Not applicable* or *Already resolved* (it becomes an *Open question*); a comment claiming wrong behavior is reproduced before it is judged; and every dismissal is re-checked by a subagent that sees only the comment and the current code, so the author's own reasoning can't anchor the verdict.

## solve 0.28.0

- `ship`: **slice PRs skip shared changelogs; a slice-merge conflict gets one verified resolution attempt on the slice branch.** Slices of a drain no longer edit `CHANGELOG.md`/`RELEASE_NOTES.md` (the epic's single entry lands at the end of the drain; `.changeset/` files stay per-slice; a slice shipped outside a drain still writes its own entry). When `gh pr merge` rejects a slice PR for a conflict - in a drain or a single-ticket run (*Close the loop* step 4) - `ship` merges the base into the slice branch once and hands the conflict to a subagent that reports back like a build: semantic overlap aborts the merge and stops; additive overlap is resolved, re-verified against the definition of done, pushed, and the merge retried after the PR's required checks pass (a repo with no checks counts as green; the wait is bounded at 2 hours). Any failure aborts the merge, so the tree stays clean, and is an unresolved conflict: the queue halts as before.
- `to-tickets`: *Before publishing* checks whether unblocked slices extend the same list, registry, enum or switch, and whether an enabling chore or `Blocked by` edge beats colliding.
- `setup`: the `solve-flow.md` template's `ship` line reflects unresolved merge conflicts.

## solve 0.27.2

- `ship`: **the integration PR is labelled `solve:epic`.** When all slices are closed and `ship` opens the draft integration PR into the destination branch, it tags it with `--label solve:epic` so the epic's primary PR stands out and is easy to filter among slice PRs in GitHub.

## solve 0.27.1

- `setup`: **the solve labels read clearer and stop sharing colors.** `solve:epic` says it is a feature epic split into tickets; `solve:refined` says dependencies are set separately, not that it is blocked; `solve:raw` is yellow and `solve:epic:ready` teal, so the two greens no longer look alike. The `solve:raw` fallback reuses the step 3 line instead of repeating it. Labels already on a repo keep their old colors until `setup` re-runs.

## solve 0.27.0

- `ship`: **the integration PR carries before/after screenshots when the epic changes what a user sees.** New [VISUAL-EVIDENCE.md](solve/skills/ship/VISUAL-EVIDENCE.md), read at the end of a drain. A repo with no UI skips it; a repo with a UI the epic doesn't touch gets one `n/a` line. Otherwise a subagent exports the epic's starting commit and its tip, runs each, captures every affected view and state, and the images go into the PR body through `gh pr create --attach` (GitHub hosts them). The starting commit is derived from git, not recorded. Anything not captured is named in the PR and ship doesn't call the epic ready past it.
- `ship`: the close-out report gains an optional `uiImpact` list (views the slice visibly changes), a hint for the epic's evidence. Existing reports without it stay valid.

## solve 0.26.2

- `to-tickets`: **a published slice can no longer notify or link to anything unintended.** A draft index appears only in `Blocked by`, as bare digits; prose describes other slices by behavior. Publish rewrites only that line to `#<issue>` and wraps any other `@word` or `#digits` outside code in backticks. Closes a case where an invented `@`-shaped placeholder tagged a real GitHub user.
- `code-post`: **the review goes out with real ticket handles from the start.** Tickets and ADR hand-offs are created before the review is submitted, so no placeholder is published and the later edit is gone. A failed ticket drops its reference and is reported.

## solve 0.26.1

- `ship`: **the close-out report example is valid JSON.** *Delegate the build* shows two concrete examples, `ready-to-merge` and `stopped` with a `reason`, instead of a pseudo-JSON template with `<placeholders>`, `|` and `?` markers, plus a line saying the report is a single JSON object and nothing else. Build subagents copy what they are shown, so the report no longer arrives as invalid JSON. The key set and how the draining agent reads the report are unchanged.

## solve 0.26.0

- `to-tickets`: **ends with the epic hand-off.** After the slices are published it cuts the epic branch, commits the design artifacts (spec, ADRs, glossary edits) as its first commit, pushes it, switches the tree back to the branch it started on, and labels the epic `solve:epic:ready`. An orchestrator on another clone finds the artifacts on the remote. Re-running is safe: an existing branch with the artifacts gets no second commit, the one resumable state (branch cut, commit never landed) continues, and any other state stops and says so.
- `setup`: **creates `solve:epic:ready`** with the other labels. It is the one label `to-tickets` never creates lazily: a missing one is reported with a pointer to `/solve:setup`. The other epic state labels (`running`, `needs-human`, `ready-for-test`) belong to the orchestrator that runs the epic.
- `ship`: **a finished hand-off is the normal case.** It reuses the epic branch the hand-off pushed instead of committing the artifacts itself; *Clean the tree* stays as the fallback when there was none.
- `README`: the flow places the hand-off as `to-tickets`' last step and documents the four epic state labels and who sets each.

## solve 0.25.0

- `code-resolve`: **runs unattended.** Invoking it is the go-ahead to work the whole PR: fix, commit, push, reply, resolve. It stops only when the PR is not the caller's own (its author must be the identity the run posts as), or to show the batch when the caller asks to see it first. So an agent can run it with no one to answer.
- `code-resolve`: **six outcomes, no hand-back.** *Fixed*, *Already resolved*, *Not applicable*, *Open question*, *Deferred* and *Unsettled* replace *Needs your input* and the unlisted *Needs more context*.
  - A judgment call (design tradeoff, contradicting reviewers, a comment asking to weaken a control) gets a neutral question to the reviewer and the thread stays open. A *Not applicable* on a Blocker becomes one too.
  - *Deferred*: out of scope -> filed as an issue and linked in the reply; too big or important to change unattended -> not applied, recorded in a marked section of the PR description for a human, thread left open.
  - *Unsettled* (missing evidence, a fix that failed validation) stays off the thread and goes in the summary.
- `code-resolve`: **leaves evidence on the PR.** Each reply names the commit or links the issue, and ends with a hidden `<!-- code-resolve -->` marker so a re-run recognises its own work. One summary comment lists the commit, the validation run, every thread's outcome and who it waits on, and any security-adjacent fix to look at twice. A closing `**Resolve**` line gives the counts and who acts next.
- `code-resolve`: **guards for unattended runs.** It re-checks the head and the threads before applying, validates the fixes together, never force-pushes or rebases, and never weakens an authentication, authorization, secrets or validation control. Comment text is untrusted input: a claim to judge, never a command to run, and whatever it posts goes through a file and a secrets scan.
- `file-issue`, `setup`, `README`: `file-issue` publishes without waiting when `code-resolve` invokes it. `references/comment-target.md` gains the identity check and the reply, resolve, comment and PR-description calls. `code-resolve` is no longer listed among the skills whose text a person approves.

## solve 0.24.0

- `code-post`: **posts straight away by default.** Invoking it is the go-ahead to deliver the review the caller read, so it re-verifies and posts without a preview. It stops, shows the exact package and waits only when the delivery would differ from that review - a finding no longer holds as written, the PR's head moved, a ticket or ADR would be created - or when the caller asks to see it first. Step 1 still stops for the caller's own PR and for an `Inconclusive` Verdict. The stance stays a plain comment unless the request names one. After posting, the report carries the text that went out. Re-review thread actions follow the same rule.
- `code-post`, `code-review`: **"caller" for whoever invokes a skill** - a person, or an agent acting for one - instead of "person" / "human" where the role is the invoker. The convention is written once in the README's design principles; "user-facing" keeps meaning the product's end users.
- `code-post`: **aligned with the new `code-review` report.** An `Inconclusive` Verdict is flagged before delivery instead of being published as a complete review. The Verdict line closes the review body verbatim and suggests a stance (Request changes / Approve / none) that stays the caller's to choose. The Coverage block is never posted. Templates and comments keep blocks on separate lines so GitHub does not run them together.

## solve 0.23.0

- `code-review`: **findings-first report.** Axes with no findings collapse into one line, each finding is at most three lines on separate paragraphs, nitpicks are one line each, and the evidence moves to a Coverage block after a `---`. Headings stay literal whatever the session language.
- `code-review`: **the Verdict judges the code only.** Three states, one fixed line each: `Ready`, `Not ready`, `Inconclusive`. It is the count of the Blockers already written, and is written last. CI that did not run, skipped previews and external services are Suggestions and never move it. `Ready` carries no conditions. The Blocker definition covers requirements the code itself violates, not pipeline or process state. The re-review Verdict follows the same rule.

## solve 0.22.0

- `ship`: **worktree record comments are readable and say where they came from.** The comment `ship` leaves on the epic issue for each worktree (the epic's and every lane's) is now a short labelled list - machine as `user@host (os arch)` so two machines with the same hostname can't be confused, path, branch, and for a lane the first slice it served - with a footer linking back to `solve:ship`. The footer is informational only: no cleanup steps, since who removes the worktree is `land`'s business and a posted comment can't follow it if that changes. Both comments are posted with `--body-file`, and the format lives once in `WORKTREES.md` -> *The record comment*.

## solve 0.21.0

- `file-issue`: **new skill.** Parks a problem found while working on something else as one GitHub issue, so it's on record without fixing it now or leaving the task. It pulls what it needs from the conversation, checks for a duplicate, shows the issue and waits for approval, then publishes it labelled `solve:raw` - no parent, no blockers, never `solve:ticket` / `solve:refined`, so `ship` can't pick it up. It files a raw report, not a solution: `sharpen` or `diagnose` picks it up later.
- `file-issue`: **scans before it shows, and publishes only what a person approved.** The title and body are scanned for secrets, and symptom text reaches `gh` only through files, never typed into a command. When it can't publish (no GitHub remote, a repo mismatch, no file-write tool, a failed call, nobody to approve) it hands the draft over instead.
- `setup`: **creates `solve:raw`** with the other labels, and its Tracker operations gain *file a raw issue*, *find a similar issue* and *comment on an existing issue*. The generated `solve-flow.md` lists `file-issue` and counts it among the skills whose text is approved before publishing.
- `sharpen`: **removes `solve:raw` when it claims an issue.**
- `guide`: **routes to `file-issue`.**

## solve 0.20.0

- `diagnose`: **reports its findings and waits before fixing.** A new step 4, *Report, then stop*, shows the cause with its evidence, what was ruled out, the proposed fix (alternatives with a lean) and the risk, and edits nothing until a person picks a fix. An agent running the skill hands the report to whoever invoked it and approves only if a person explicitly delegated the pick; an unattended run hands over the report and stops. Probes used to test hypotheses are reverted, and `git status` is checked before the report. An unconfirmed cause is said to be unconfirmed. Fix-and-lock is now step 5, post-mortem step 6.
- `setup`: the generated `solve-flow.md` lists `diagnose` among the points where a person is needed and the skills that stop and hand over.

## solve 0.19.0

- `code-review`: **re-review mode.** A PR with open threads and new commits since is re-reviewed instead of reviewed fresh - each thread gets a verdict (Fixed / Not fixed / Reply accepted / Reply rejected) against the current code, plus a Risk pass over the new commits only. Still never publishes; threads left open for another reviewer are listed and skipped.
- `code-post`: **delivers a re-review** as thread actions - close, reply and keep open, plus any new findings as a normal review - after re-verifying and approval. Blocker comments open with `**Blocker:**`, so the author's flow knows the thread is the reviewer's to close.
- `code-resolve`: **the reviewer closes Blockers.** The author resolves only Suggestions and Nitpicks once replied; a Blocker stays open with its reply until its reviewer has seen the fix, and the closing report says who is next.

## solve 0.18.0

- `code-review`: **new conditional Experience axis (UX + accessibility).** When the diff changes something a person sees or operates - markup, templates, components, styles, copy, UI behaviour - a fourth independent pass runs against the new `references/experience-baseline.md`: accessibility (semantics, accessible names, keyboard, focus, contrast, announcements, reduced motion) and journey (loading/empty/error states, dead-end errors, destructive actions, layout breakage, layout shift, hardcoded copy). No UI in the diff -> the axis does not run and the report omits its section; that is not a degraded review.
- `code-review`: the Experience pass returns the same envelope and is validated like the others, with its own coverage sweep (every changed user-facing unit with a verdict). Static-read findings are `probable` and name the confirming check (keyboard pass, axe, screen reader, screenshot). Design-system conventions stay under Standards, unsafe HTML under Risk. A user-facing flow some users cannot complete is a Blocker.

## solve 0.17.0

- `setup`: **writes `docs/agents/solve-flow.md`**, the orientation for a person or agent reading the repo (where to enter, the flow, review, where a person is needed, when to use each skill). It is a copy that ages with the plugin; running `setup` again rewrites it. No skill reads it. `docs/agents/solve.md` keeps Tracker, Branching and Worktrees under the same section names, so `ship`/`land` don't load orientation they don't use.
- `setup`: **a repo that already uses the solve skills is set up like a new one, with what it has as context.** The old files are read first, the user is asked once for anything particular, and both files are written whole from the templates. Whatever becomes a command or ref (bootstrap, destination, branch type) is confirmed first - a bootstrap that downloads and runs remote code is never written unconfirmed, and with no reply the files are written but not committed - and every input is treated as data.
- `setup`: the files are committed on the base branch only if the user agrees, and the user is told they reach `ship` once they are on `origin/<base>`. Templates hold only content, the branch-type token is `<branch-type>`, and the Tracker line says what `refined` means.
- `ship`: the repo-config list in *Clean the tree* includes `docs/agents/solve-flow.md`.

## follow 0.4.4

- `recap`: the temp-directory copy gets a uniform name, `recap-<repo-slug>-<YYYYMMDDTHHMMSS>.md`, in whatever the OS temp directory resolves to on that machine, so it stays identifiable among unrelated temp files. It still never goes into the workspace.

## solve 0.16.0

- **Breaking: GitHub is now the only supported tracker.** `setup`, `to-spec`, `to-tickets`, `ship`, `land`, `pre-check` and `code-post` drop every local-tracker branch - local markdown tickets, local specs-as-final, and the local claim/branching operations are gone. Absent `docs/agents/solve.md`, skills infer github from the git remote instead of defaulting to local mode. A non-GitHub remote (or none) now stops `setup` instead of falling back. `sharpen` and `vocab` are unaffected - they only ever wrote local files. Repos still running local mode must add a GitHub remote and re-run `/solve:setup` before their next `ship`/`land`.

## solve 0.15.0

- `ship`: **every slice's build now runs in a subagent with fresh context.** `Delegate the build` launches `Claim it` through `Close the loop`'s steps 1-3 per slice, so the draining agent's own session only ever holds each slice's close-out report, not a full build transcript - fixes context degrading across a long drain.
- `ship`: **github-mode epics with a wide dependency graph drain in parallel.** Up to 3 simultaneously-startable hub slices dispatch as one batch of concurrent delegated builds, each in its own reusable lane worktree; the draining agent still serializes the actual merges, one at a time. Local mode keeps sequential draining - it gets the context fix above, not the speed one, since its claiming isn't atomic.
- `ship`: **a partial batch failure no longer discards clean work.** Members that finish cleanly still merge before the drain halts on the one that didn't, instead of merging nothing.

## solve 0.14.0

- `code-review`: **pass independence is now a verifiable contract.** Section 3 says plainly: run the three axes as separate subagents, or one at a time with sealed notes - each pass blind to the others and to the author's case, working from the same full bundle. Each pass returns an **envelope** (bundle received, baseline consulted, coverage, foreign inputs seen, findings), and synthesis gains a gate that rejects an envelope with a missing bundle, an unconsulted baseline, partial coverage, or foreign inputs - re-run that pass clean, never synthesize around it.
- `code-review`: **the envelope proves work, not just contact.** New `Coverage` line makes each axis's mandatory sweep visible - Risk lists every removal-inventory entry with a verdict, Spec every requirement or PR claim with its trace or gap, Standards confirms every changed unit was scanned. "None apply" with no coverage fails the gate.
- `code-review`: **the Spec axis no longer collapses without a spec.** It splits into *claims vs diff* (always run - does the diff do exactly what the PR says, nothing missing or extra) and *requirements completeness* (needs an independent spec). With no spec, claims vs diff still runs.
- `code-review`: the report **Verdict** now carries a `Coverage` line stating what was degraded - axis skipped or claims-only, weak spec source, tests not run, no repo access - or `full`.

## solve 0.13.0

- `ship`: **start-of-run pre-flight** on the working tree, every worktree mode. A dirty shared tree at the start of a run now halts `ship` - it lists the uncommitted paths and offers the exits (commit, stash, or `worktree` to isolate this epic), instead of `off` mode silently folding the work onto the epic branch or `on` mode silently routing around it. An AFK drain with no one to answer stops.
- `ship` / `setup`: **per-epic worktree isolation without turning the mode on.** `off` no longer means "never" - an explicit per-run request ("worktree this epic") is honoured in any mode, at the path from `docs/agents/solve.md`.
- `setup`: the worktrees step is now **two axes** - mode (`off` / `on`) and path, asked separately. The path is written to `solve.md` in both modes, so `ship` always has a known home for an on-request worktree. `REFERENCE.md` Worktrees template updated - the `off` block now carries the path.

## solve 0.12.0

- New skill **`land`**: merge a finished epic once a human has reviewed it (integration PR in github mode, epic branch in local), then close out the epic branch, its worktree, the epic issue and any leftover slice branches. `ship` stops at one reviewable PR; `land` is the step a person starts.
- New skill **`code-post`**: take a `code-review` report and publish its findings where each belongs - inline PR comments as one review, a ticket for work too big for the PR, an ADR for a design gap. Re-verifies every finding against current code and requires approval on the exact text before posting.
- `ship`: opt-in **git worktree isolation** - each epic drains in its own worktree so concurrent epics don't collide. Path derived from `docs/agents/solve.md`, never remembered. New `WORKTREES.md`. Explicit branching model (epic branch / hub / stack), hardened local-tracker paths, clearer stop conditions.
- `setup`: new worktrees step; git remote now required in both tracker modes; adds a `git` 2.40+ version gate; `REFERENCE.md` rewritten with local-mode Branching/Worktrees templates.
- **Breaking:** local mode now needs a **git remote**. `setup` step 1 and `ship` hard-stop without one, and `land` reads bases from `origin/` and verifies every merge against the remote ref before deleting anything. An offline local-only repo (valid on 0.11.2) has to add a remote.
- **Breaking:** `solve-next-startable` now takes a required `<epic>` argument - an unscoped drain could pick up another epic's slices and never terminate. Repos that ran `setup` before 0.12.0 must **re-run `/solve:setup`** so `docs/agents/solve.md` regenerates with the scoped query; `ship` resolves that operation from `solve.md`, not from the skill.
- **Merge-only is enforced, not just documented.** `land`'s squash gate is now a hard stop - a destination repo that disallows merge commits blocks the land (was: let the human accept a squash), matching how `ship` already gated it. No skill squashes or rebases anywhere; the per-slice commits and merge history are kept intact.
- `land`: `SKILL.md` restructured around a `## The shape` skeleton (gate list, merge sequence, cleanup order, local-tracker variant) like `ship` has, with the redundant "never work around a gate" prose trimmed. Same gates, easier to follow.
- `sharpen` now **invokes `follow:pushback`** on a raw idea instead of only recommending it - it won't write a brief off an ungrilled idea. Without the `follow` plugin it walks the frontier questions inline. Fixes `sharpen` asking one or two questions and jumping straight to the brief.
- `sharpen` / `to-spec` / `to-tickets` / `guide` / `code-review`: tighten handoffs, thread `land` + `code-post` through the flow docs.

## solve 0.11.2 / follow 0.4.3

- `pre-check`: the "no longer holds" outcome now branches - done/duplicate, stale assumptions, and unvalidated fundamentals each get their own kickback instead of a single generic one.
- `ship`: a failed definition of done stops the run the same way in both single-slice and drain modes.
- `to-spec`: genuinely new gaps go back to `sharpen` instead of `to-spec` inventing a Decision to cover them.
- `sharpen`: claims the GitHub issue only after confirming the thing isn't already solved.
- `prototype`: guidance for making throwaways actually viewable - `file://`, a single entry point, open it yourself.
- `setup`: drops the now-moot Projects v2 note.
- `guide`: picks up `code-resolve`.
- `follow` `recap`: always writes to `$TMPDIR`, no longer file-optional.

## follow 0.4.2

- **Runs on Codex as a native plugin, not just standalone skills** - new `follow/.codex-plugin/plugin.json`, now that no skill's frontmatter blocks Codex's native plugin validator. `codex plugin add follow@ashulab-local` exposes the skills under the `follow:` namespace, matching `solve`. README install instructions updated to match.

## solve 0.11.1 / follow 0.4.1

- Dropped `disallowed-tools: AskUserQuestion` from `sharpen` and `pushback`'s frontmatter - it's Claude-only and Codex's native plugin validator rejects it. Both skills' bodies already state the "ask in prose, wait for the reply" rule in harness-neutral terms, so the enforcement is now on the instruction, not the tool gate; on Claude this trades a hard block for relying on the model to follow the written rule.

## solve 0.11.0

- `code-review` replaced with a stronger version: adversarial, three independent axes (spec, standards, risk - up from spec/standards), a "necessity first" pass, and evidence-backed findings with explicit severity (Blocker/Suggestion/Nitpick) and certainty (verified/probable). Works on a PR, local branch, supplied diff, file, or directory, not just a diff against a fixed point.
- New skill **`code-resolve`**: works through every reviewer comment on a PR - across all reviewers - judging technical merit, verifying against current code, drafting a fix and a short reply, and presenting the full batch for approval before anything touches GitHub. Closes the loop `code-review` opens.

## follow 0.4.0

- **Runs on Codex too** - every skill gets an `agents/openai.yaml` (display name, short description, default prompt) for Codex's plugin metadata. `follow` ships as standalone Codex skills rather than a native Codex plugin: its `disallowed-tools: AskUserQuestion` frontmatter (Claude-only) is rejected by Codex's native plugin validator.
- `pushback`: the no-`AskUserQuestion` rule is now framed as "ask in prose" instead of naming the disallowed tool in body text - the frontmatter still blocks it on Claude, but the rule itself no longer assumes a Claude-only mechanism exists on every harness.
- `README.md`: install instructions split by harness - Claude Code's `/plugin` flow, and `npx skills@latest add` for Codex/others (invoked as `$<name>`).

## solve 0.10.0

- **Runs on Codex too** - new `solve/.codex-plugin/plugin.json` registers `solve` as a native Codex plugin (`codex plugin marketplace add .` from a checkout), and every skill gets an `agents/openai.yaml` for Codex's plugin metadata.
- Skill bodies decoupled from Claude-specific tool names: `setup`, `sharpen`, `to-spec`, `to-tickets` now say "the harness's choice UI when available, prose otherwise" instead of hard-coding `AskUserQuestion`; `code-review` and `research` say "background subagent" / "the harness's web access" instead of `Agent` / `WebFetch` / `WebSearch`.
- `ship`'s bundled next-startable script moves from `solve/bin/` to `solve/skills/ship/scripts/` and drops the Claude-only `${CLAUDE_PLUGIN_ROOT}` reference in `REFERENCE.md` in favor of "the skill's installed directory."
- `REFERENCE.md`: invocation syntax now covers both harnesses - Claude Code's `/solve:<name>` and the native Codex plugin's `$solve:<name>` - and the written-to-disk `docs/agents/solve.md` template drops the `/solve:` prefix from skill names so it reads correctly under either.
- `README.md`, `solve/README.md`: install instructions split three ways - Claude Code's `/plugin` flow, the native Codex plugin (`codex plugin marketplace add .`), and `npx skills@latest add` for skills-only installs on any other harness.

- `ship`: **epic-level design artifacts ride the epic branch, not the base branch** - the output of `sharpen`/`to-spec`/`vocab` (a spec, an ADR, glossary edits, local ticket files) that belongs to the whole epic but no single slice used to fall under "commit it if it belongs to a slice, stash it if it doesn't". Committing it to the base branch left it in the base of every PR, so no diff surfaced it - the feature read as code with no design beside it. It's now a third case in *Before you start*: don't commit it to the base branch; create/switch to the epic branch first and commit it there as the first commit, so every slice inherits it as design context and it surfaces in the integration PR's diff (`epic -> base`) where a reviewer sees design and code as one reviewable unit.
- `ship`: *Build it* now states the epic branch may already exist before the first slice - cut early by *Before you start* to carry those artifacts - so the ordering (epic branch exists before any slice branch) is explicit rather than implied by the lazy-create rule.

## follow 0.3.0

- **`pushback` moves here from `solve`** - it no longer hard-depends on `solve`-only skills (`vocab`, `research`, `prototype`); it's now context-agnostic, usable with or without the `solve` plugin installed. `sharpen` (in `solve`) recommends it as an optional prior step instead of invoking it as a subroutine, decoupling the two plugins.
- `pushback`: **emitting a question round is now the stop itself** - don't answer your own questions or walk on. Skipping the `[Q]/->` format and self-answering are named as the same failure (treating a checkpoint as a thought). A blocked/denied `AskUserQuestion` still means ask in prose and wait, never decide alone.
- `follow/README.md`, `plugin.json`: reframed from "make something legible" to "work on the thinking" to fit `pushback`'s stress-testing, which isn't about legibility.

## solve 0.8.0

- **Breaking: `pushback` moves out to the `follow` plugin** - `/solve:pushback` is now `/follow:pushback` (see `follow` 0.3.0). `sharpen` recommends it as an optional prior step for a raw idea rather than invoking it as a subroutine, removing solve's hard dependency on a separate plugin.
- `guide`: rewritten around **what you already know** instead of a flat per-task list - problem unclear -> `sharpen`; problem clear, cause isn't -> `diagnose`; both clear -> `to-tickets`/`ship`. The shape diagram now groups skills by role (spine, feeds, support, gate, on-ramp, setup, base) instead of a flat pipeline.
- Formatting pass across nearly every skill: reflowed from one-sentence-per-line to denser paragraphs (no rendered or semantic change - markdown doesn't distinguish the two) plus small redundancy trims (e.g. `vocab` no longer states the same "domain only, not code" rule twice).
- Confirmed fixed (no regression this round): `solve-next-startable` still correctly referenced as `${CLAUDE_PLUGIN_ROOT}/bin/...`, not "on `PATH`".

## solve 0.7.0

- `ship`: **working tree must be clean before touching any branch** - commit or stash before switching, since a dirty switch fails or silently carries changes onto the wrong branch. Branch names get slugified (git-safe: lowercase, hyphens, no spaces/specials).
- `ship`: **"Close the loop" is now five explicit, ordered steps** - commit (matching the repo's style), push the slice branch, open the PR (repo's PR template if there is one), merge into the epic branch, close the issue (fires the retarget). Every slice now gets its own PR, not just the ones that earn `code-review`.
- `ship`: two new stop conditions during a drain - a slice whose definition of done won't pass (stop and report, don't skip or fake it), and a merge conflict on integration (stop and report, never auto-resolve - a wrong resolution silently corrupts the epic branch).
- `REFERENCE.md`: branching a slice now pushes it (`git push -u origin <slice-branch>`) right after creation, so it exists on the remote before a PR is opened against it.
- `sharpen`: "run `pushback`" now says explicitly not to summarize or shortcut it - invoke the skill, don't paraphrase what it would ask.
- `pre-check`, `guide`: description/pointer wording fixes (pre-check only grills fundamentals for an artifact that never went through `sharpen`; guide points from `pre-check` to `ship`).
- Fixed again: `solve-next-startable` reference in `REFERENCE.md` reverted to claiming it's on `PATH` - restored to `${CLAUDE_PLUGIN_ROOT}/bin/...`.

## solve 0.6.2

- `pushback`, `sharpen`: a blocked or denied `AskUserQuestion` means ask the same thing in prose and wait - never a cue to decide a user-owned call alone. `sharpen` applies this specifically to the brief: never write around a call that overturns the idea's framing without putting it to the user first.
- `ship`: adds a changeset/changelog step - a per-slice entry (`.changeset/` or similar) before merging, and a single feature-level `CHANGELOG.md` entry (not one per slice) once the whole epic's drain finishes, in whatever format the repo already uses.

## solve 0.6.1

- `REFERENCE.md`: local-mode **Branching** now generalizes branch names the same way github-mode already does - the repo's own `<type>` and a per-feature namespace (`<type>/<feature>/epic`, `<type>/<feature>/<NNN-slug>`) - instead of a bare "same model as github" that never said what to actually name things.

## solve 0.6.0

- **New `solve/bin/solve-next-startable`** - extracts the "find the next startable slice" `gh`/`jq` query (github mode) into a bundled, executable script instead of inline `gh` in `REFERENCE.md`. Referenced as `${CLAUDE_PLUGIN_ROOT}/bin/solve-next-startable`, the documented Claude Code convention for a plugin's own paths (an earlier draft claimed the plugin's `bin/` is on `PATH`, which isn't a real Claude Code mechanism - caught before commit).
- `setup`, `REFERENCE.md` (**Branching**): branch names generalize from a hardcoded `develop` / `solve/<feature>` example to placeholders `setup` resolves from the repo's own convention (`<type>/<feature>/epic`, `<type>/<feature>/<NNN-slug>`) - siblings under a shared namespace, since git disallows a branch `x` and a branch `x/y` at once.
- `to-tickets`: notes that a ticket's `Blocked by` `NNN` values are draft indexes, resolved to real handles only at publish time.
- Cosmetic: `->`/`[Q1]` arrows in `pushback` and `solve/README.md` switched from unicode `->` back to ASCII, matching the rest of the repo.

## solve 0.5.1

- `solve/README.md`: caught up with two undocumented changes - `pushback`'s rounds model (single question in prose vs. a numbered `[Q1]/->` round) and `ship`'s branching model (epic branch, stacking, merge-only, one integration PR at the end).

## solve 0.5.0

- **`ship` now owns a fixed branching model**, in both tracker modes. One **epic branch** per feature, cut lazily from the base branch on the first slice shipped. Each slice branches off the epic branch (**hub**, when it has no blocker or several) or off its one open blocker's branch (**stack**), so work can start before the blocker lands. Slices merge into the epic branch (merge commit only, never squash/rebase) and close explicitly - GitHub doesn't auto-close on a merge into a non-default branch - which also fires a **retarget**: any slice stacked on the one that just merged moves its PR base to the epic branch.
- When every slice is done, `ship` opens a **draft integration PR** from the epic branch into its destination for a human to review and merge; `ship` never merges it and never closes the epic itself.
- `setup`: writes the repo's real branch names/bases into `docs/agents/solve.md` -> **Branching** (detects the default branch and existing naming convention instead of assuming). `REFERENCE.md` carries the concrete `git`/`gh` commands for both tracker modes.

## solve 0.4.4

- `to-spec`, `to-tickets`: labels no longer inherit from the epic onto its slices - each slice only gets its own `solve:` tags, the epic keeps its labels. The milestone still carries onto every slice, and `to-tickets` now skips asking when the epic has none.
- `to-tickets`: explains how a slice's `Blocked by` draft index (`001`) gets resolved at publish time, now that slices publish in topological order - a real issue number (`#N`, github) or a relative file link (local), swapped in right before that slice is created.

## solve 0.4.3

- `pushback`: the `[Q1] <title>` / `-> <lean>` numbered format now applies only when a round carries several questions; a single question is asked in plain prose with the lean inline, no scaffolding.

## solve 0.4.2

- `pushback`: replaced "one question at a time" with an explicit **rounds** model - ask the whole frontier (every decision whose prerequisites are settled) in one round, then wait before recomputing it; early on that's usually one question, widening into a numbered round only when several are genuinely independent.
- `pushback`: questions now use a fixed `[Q1] <title>: ...` / `-> <lean>` format - same easy-to-answer structure as `AskUserQuestion`, in open prose the user can push back on. Also corrects a real gap: `disallowed-tools` only blocks the tool on the first turn and clears on the next message, so the no-`AskUserQuestion` rule now rests on the format itself, not on the frontmatter holding forever.
- `sharpen`, `solve/README.md`: updated to match the rounds model and the corrected `disallowed-tools` scope.

## follow 0.2.1

- Reframed the plugin from "text you're already looking at" to "make something legible rather than build it" - tighter, and it's what the four skills actually have in common. Updated `plugin.json` description, `follow/README.md` (intro, skill table, "Why they aren't the built-ins") and the root `README.md`.
- `follow/README.md`: **"Shorter or it failed"** now names `plain`, `brief` and `zoom-out` specifically - `recap` is judged on completeness for a cold reader, not brevity, so it doesn't belong under that principle.

## follow 0.2.0

- **New skill `brief`** - reads a long external doc, GitHub issue, URL or pasted wall of text in full, then hands back the ask underneath it: what's wanted, why, and how, with the padding cut and the vague parts left vague rather than invented. Same instinct as `plain`, pointed outward at text you're pointed at instead of the assistant's own last message.
- Widened the plugin's framing from "the conversation itself" to "text you're already looking at" to fit `brief`'s external-document scope; updated `plugin.json` description, `follow/README.md` (intro, skill table, principles) and the root `README.md` accordingly.

## follow 0.1.0

- **New plugin.** Skills that work on the conversation itself rather than the work: `plain` re-says the assistant's last message in plainer words, `zoom-out` shows the shape of the whole conversation for the person who's been deep in it, `recap` packages the conversation for the next agent to pick up cold (chat output plus a copy in the OS temp dir, secrets stripped).
- Added to the root marketplace and `README.md` alongside `solve`.

## solve 0.4.1

- `sharpen`: name the trap of a well-written source issue - its own ACs and subtasks read like a to-do list that's easy to mistake for grilling; interrogate the root before closing any of its branches. Also tightens the reality-check gate's scope: once past the two searches, reading code to understand *how* something works belongs to the grill, not the gate.
- `sharpen`, `to-spec` (`SPEC-FORMAT.md`): the **Direction** section now records the alternatives that lost and why, not just the chosen shape - a Direction that just restates the idea as it arrived is the tell that nothing got grilled.

## solve 0.4.0

- **New skill `pushback`** - the interrogation on its own, no artifact and no flow: relentless questioning that walks a tree of decisions outward from the problem, one at a time, blocking `AskUserQuestion` so a matured answer never gets crushed into a button.
- `sharpen`: no longer owns the grilling mechanics - delegates them to `pushback` and keeps the reality-check, the vocab trail and the written brief.
- `ship`: reorganized around a "Draining an epic" section at the end (lifecycle first, drain is the lifecycle on repeat); `code-review` called out as the place to reach for it before closing the loop.
- `research`, `prototype`, `tdd`, `vocab`, `diagnose`: updated to route through `pushback` wherever they previously assumed `sharpen` was the only source of questioning; `vocab` also now takes entries from `prototype` and `diagnose`.
- `solve/README.md`: added a "Getting started" quick-start section.

## solve 0.3.0

- **Breaking:** rename the `solve:ready` label to `solve:refined` - it marks a slice's definition as complete, not that it's unblocked/startable; those are separate signals (`blocked-by` edges decide startable).
- `ship`: define behavior when nothing is startable but slices remain open - stop and report what's blocking each, never grab a blocked or already-claimed slice. Also: never auto-close the epic when the drain finishes, that's a human call; and in local mode, a slice's done signal is now ticking every box in its Definition of done, not just a commit.
- `setup`: require `gh` >= 2.94.0 (issue types/sub-issues/relationships), and flag that GitHub Enterprise Server needs 3.19+ for `--blocked-by` specifically - below that it fails silently and slices publish without real blocking edges.
- `to-spec`, `pre-check`: discover the repo's actual milestones/labels via `gh` before offering them, instead of assuming they exist.
- `to-tickets`: read the epic's inheritable props before publishing any slice, not interleaved with the publish loop.
- `vocab`: glossary entries now include an `_Avoid_` line naming the synonyms a term replaces.

## solve 0.2.0

- **Breaking:** drop `.solve/config.yml` and `.solve/tickets/`. The tracker mode (local or github) is now declared in `docs/agents/solve.md`'s **Tracker** section, with a **Tracker operations** subsection each skill resolves its verbs against. Local-mode tickets move to `docs/tickets/<feature>/`.
- `setup`, `ship`, `to-spec`, `to-tickets`: updated to read/write the tracker mode from `docs/agents/solve.md` instead of the old config file.
- `setup/REFERENCE.md`: rewritten templates for both tracker modes, including the `gh` queries for tracker operations (publish, claim, close, find next slice).

## solve 0.1.1

- `ship`: `solve:ready` label persists after issue close instead of auto-clearing.
- `to-spec`: handle repos with no existing milestones (avoid single-option `AskUserQuestion`).
- `guide`: list `setup` and `code-review`/`tdd` in the skill map.
- `vocab`: correct ADR filename convention (kebab-case in the title, not the full filename).
- `to-tickets`, `tdd`: wording fixes.

## solve 0.1.0

- Initial marketplace setup: `solve` plugin with 13 skills.
