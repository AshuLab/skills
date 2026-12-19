---
name: ship
description: Take a startable ticket - or a whole epic - and carry it to done: claim it, build it, close the loop. Hand it one slice and it runs that lifecycle; hand it the epic and it drains every slice in dependency order, unattended. It doesn't dictate how you code - the model, or a skill you pass in, does - ship owns the edges.
---

# ship - take a ticket to done

`ship` owns the **edges** - claim the ticket, close the loop; *Build it* says where your coding skill goes.

## The shape

```
<base>
 +- <epic-branch>                 one per feature (Build it)
     +- <slice-001>   hub    - off the epic branch
     +- <slice-002>   hub    - off the epic branch
     +- <slice-003>   stack  - off 002 while 002 is open
     |    each slice: delivered -> merged into <slice-base> -> issue closed -> branch deleted (Slice delivery)
     +- every slice closed -> ONE draft PR <epic-branch> -> <destination>; a person reviews, `land` merges
```

**A drain only produces hub slices** (it picks slices with no open blocker); a stack happens only when `ship` is handed a slice whose one blocker is open. Never hunt for a blocked slice mid-drain.

**Two epics drain at once only in separate clones**, kept apart by two invariants: every branch is namespaced `<type>/<feature>/`, and **a drain never pushes the base branch** (that's `land`'s merge). Break either and concurrent drains collide on every push. Sibling epics editing the same files conflict at integration, which `land` surfaces.

Everything repo-specific - branch names, the lane path, every operation named here (claim, find a slice's epic, find the next startable slice, start the epic branch, **Branching**) - comes from `docs/agents/solve.md`. **No such file** -> each operation falls back to the same-named section of the template in [setup/REFERENCE.md](../setup/REFERENCE.md), with the repo from the git remote, `origin`'s default branch as base and destination, branches `feature/<feature>/epic` and `feature/<feature>/<NNN-slug>`, slice delivery `github`; say so once and carry on, writing no config. **No GitHub remote** -> stop: the branch model pushes.

## One ticket, or the whole epic

- **a ticket (a slice)** - run the lifecycle once. Not built, and reported, when it's assigned to someone else (say who; check before *Claim it*, which would just add you) or its blockers leave no branch to build on (*Build it*). After step 6, if it was the epic's last open slice (the `subIssues` query in *Draining an epic* comes back empty) -> finish as a drain does (*Every slice closed*); otherwise stop.
- **an epic** - drain it: the same lifecycle on every slice, in dependency order, unattended (*Draining an epic*).

## Delegate the build

*Claim it*, *Build it* and *Close the loop* steps 1-3 run in a fresh subagent per slice, one ticket or a drain. The draining agent runs *Pick the tree*, *Clean the tree* and pre-check once, before the first dispatch, and hands the subagent the ticket handle, the `<feature>` token, the resolved tree (the shared tree, or its lane with the slice branch cut) and the mode file's path. The subagent never re-decides tree or mode; after step 3 it stops - never merges, closes the issue or deletes a branch.

It returns a close-out report, a single JSON object and nothing else; the draining agent acts on that alone, never the transcript.

```json
{
  "slice": "#351",
  "outcome": "ready-to-merge",
  "branch": "feature/export-csv/351-export-button",
  "pr": null,
  "shipped": "Reports gets an Export button that downloads the current view as CSV; empty views get a header-only file.",
  "verified": "Suite and typecheck green; export tested at the controller seam the spec named.",
  "definitionOfDone": { "Export button downloads the current view as CSV": true, "Empty views download a header-only file": true },
  "uiImpact": ["Reports > Export button"]
}
```

```json
{
  "slice": "#351",
  "outcome": "stopped",
  "branch": "feature/export-csv/351-export-button",
  "pr": "https://github.com/acme/app/pull/360",
  "definitionOfDone": { "Export button downloads the current view as CSV": true, "Empty views download a header-only file": false },
  "reason": "The export endpoint returns 500 when there are no rows. Fix it or relax that box.",
  "note": "Issue draft: <file-issue's title and body, whole>"
}
```

- `pr` - the PR URL in `github`, `null` in `local`.
- `shipped`, `verified` - the slice record's two lines (*Slice delivery*); required in a build's `ready-to-merge` in `local`, not in `stopped` or a conflict resolution's report.
- `reason` - only when `stopped`: what would close it.
- `note` - whenever something must reach a person, any outcome: a gap the ticket missed, unresolved check findings, a `file-issue` draft (whole, never summarized).
- `uiImpact` - optional: the views the slice visibly changes, shared styles, components or assets included; omit when nothing visible changes. A hint for [VISUAL-EVIDENCE.md](./VISUAL-EVIDENCE.md), not evidence.

A missing or malformed report (a `local` build's `ready-to-merge` without `shipped`/`verified` included) is `stopped`, `reason: "subagent did not return a report"`.
**`stopped` halts** - not re-verified; report its `reason` (in a batch, after the clean siblings merge).
**`note` always reaches a person**, verbatim, any outcome: in this slice's report, or in its clause of a batch's line.
**A `file-issue` draft in `note`**, any outcome: a person present -> `file-issue`'s approval. Each one not published -> a comment on the slice's own ticket (`gh issue comment <n> --body-file <file>`): `<!-- ship:issue-draft -->`, then the draft whole, for *Every slice closed*.

## Claim it

The subagent's first step, before reading code (a lane's slice branch may already be cut - the mode file's *Lane branches*): the *claim* operation (`gh issue edit <n> --add-assignee @me`). **Leave `solve:refined` on**, now and after close - it means "fully defined", not "untaken"; the assignee says who has it.

Read the ticket and the spec story it quotes before touching code. The spec is the file the ticket's Context links, read on the epic branch (`git show origin/<epic-branch>:<that path>`), canonical after the hand-off - never a path derived from `<feature>`: filename and branch slug can differ. The link names no file (the epic issue, say) -> the spec in `docs/specs/` on `origin/<epic-branch>` that holds the quoted story. A lane already building keeps the copy it started with.
**The story's seam** - where its tests go - is the ticket's `tests at story N's seam: <interface>` box; no such box -> the quoted story's Scope line in the spec (`seam: <interface>`). `no tests - per spec`, `no tests - spike` and `chore` are answers too: no seam test owed.

## Pick the tree

**An epic always drains in the shared tree** - no per-epic worktree, no setting for one (ignore an old Worktrees `off`/`on` line); a batch's lanes are [WORKTREES.md](./WORKTREES.md)'s. Resolve what's in the tree before touching a branch: building wherever you stand is the mistake when another epic is in flight there.

**Pre-flight:** `git status --porcelain`. What always passes, hand-off or not: solve's own output - the paths *Clean the tree*'s *epic-level design artifacts* case lists, and new untracked files in `docs/agents/` (`setup`'s). **Anything else** - a modified tracked file, an untracked file elsewhere - is working state you can't account for: an earlier run's, or another drain's right now. **Stop**, list the paths, offer commit or stash; unattended, just stop. Don't sort it into "mine" and route around it - git can't tell whose it is, and *Clean the tree* folds anything loose onto your epic branch. Start-of-run only: a drain's own slices dirty the tree by design.

*Something else in flight* - any one is enough:
- `git worktree list` shows another epic's lanes (`<feature>--lane-<N>`, not your `<feature>`), or a worktree other than your lanes holding **this epic's branch** (an older run's leftover; it blocks the switch). A worktree for anything else - a hotfix, a review - is no signal;
- the current branch carries another epic's `<feature>`;
- `git status` is dirty (the pre-flight's backstop).

**A floor, never proof of the opposite** - a snapshot; another run can start right after it. Leave anything not yours alone: don't switch to its branch, remove its lanes or stash its work.
**Any one stops the whole run** - two epics can't drain in one clone; never ask. Nothing on disk records the stop, so the report says what you found, that it isn't yours, and what clears it: a dirty tree -> its owner commits or drops it; another epic's lanes or branch -> that epic lands (`land` removes its lanes), or drain in another clone; a leftover worktree holding this epic's branch -> someone removes it.

## Clean the tree, cut the epic branch

**The shared tree must be clean** (`git status`). *Pick the tree* ruled on what isn't yours; the rest sorts into four cases:
- **belongs to a slice** -> commit it in that slice's flow once its branch exists (*Build it*); until then it rides the switches - never leave it loose while you work elsewhere.
- **epic-level design artifacts** -> `sharpen`/`to-spec`/`vocab`/`research` output, the epic's and no one slice's: new untracked files in `docs/specs/`; new or modified files under `docs/adr/`, `docs/glossary/` and `docs/research/` (indexes, a topic file, a superseded ADR's status); a created or modified `docs/glossary.md`. **Already handed off** (on the remote epic branch as its first commit, none loose) -> `git fetch` and switch to the epic branch (*Build it*). **Still loose** -> create or switch to the **epic branch first** and commit them as its first commit - **never on the base**, where they'd sit under every PR and no diff would show them.
- **the repo's own config** -> `AGENTS.md`/`CLAUDE.md`, `docs/agents/solve.md`, `docs/agents/solve-flow.md`, if `setup` just wrote them uncommitted: commit to the **base** - they describe the repo.
- **neither** -> your own unrelated work: `git stash -u`. Someone else's already stopped the run.

Cut the epic branch with **start the epic branch** (**Branching**) exactly as written, never a `git switch -c` of your own: its `git fetch`, explicit `origin/<base>` (else you cut from HEAD) and `git push -u` (github can't open a PR against a local-only base; every merge check reads `origin/`) all matter.
Never switch to an **existing** branch carrying changes that don't belong there - it fails or silently drags them along (the artifacts onto the epic branch are the deliberate exception).

**pre-check, when there's distance** - time passed, or the tickets aren't fresh from your own `to-tickets`: once on the epic before a drain's first round, or on the one slice. Its verdict is final, attended or not: already done, moot, a duplicate, back to `to-spec`/`sharpen`, or on to `to-tickets` (no slices yet) -> stop and report; nothing is built.

## Build it

**The epic branch, lazily**: `git fetch`, then look for `origin/<epic-branch>`. There (the hand-off, an earlier run, another clone) -> switch to it; absent -> **start the epic branch**.
The slice branch, by the `blocked-by` graph:
- **no open blocker, or several** -> off the **epic branch** (the hub).
- **exactly one open blocker** -> off **that blocker's branch** (the stack), building on its code instead of waiting; its base is the blocker's branch until the blocker closes, then the epic branch (*Slice delivery*). The blocker's branch doesn't exist yet -> not built; report it.

Bases and names come from **Branching**, never hard-coded; names git-safe: lowercase, hyphens, no spaces or special characters.
`<feature>` is the epic's token, decided **once**: slugify the epic issue's title on its first slice, then read it back off the epic branch name. Never re-slugify - not per slice, not from a spec title - or one epic becomes `payments-api` one run and `payments_api` the next: two epic branches, and lanes that stop finding themselves.
Handed a slice and need its epic (the number for `Closes`, the title for the token) -> *find a slice's epic*.

*How* you code isn't ship's: just build it, or invoke a specialized skill here - one you pass in, one the repo standardizes, or `tdd` at the story's seam. The ticket's **definition of done** is the contract: every box green before you close; reuse first, least code that meets it, nothing speculative.
A place the slice's blast radius reaches that the definition of done misses is in scope - do it, and name it in the slice record and `note` - while it serves this slice and needs no product call; past that it's a stop like any design gap.
**A bug the slice doesn't need fixed is out of scope** - don't fix it; write it up with `file-issue`, never giving it the go-ahead: the draft goes in `note` (*Delegate the build* takes it from there).

## Close the loop

Steps 1-3 run in the subagent, steps 4-6 in the draining agent - one lifecycle.
Verify the definition of done first: the repo's static checks if any, the full suite, the tests at the story's seam (*Claim it*). No seam named anywhere (a ticket not from `to-tickets`, no `docs/specs/`)? Say so and test at the obvious seam rather than tick a box against nothing.
It doesn't pass - test failure, typecheck error, a design gap -> **stop**: don't mark it done, skip it or force a fix that isn't real; `reason` says what would close it (a fix, a decision, merging the base in).
**First find out whether you broke it**, touching no tree: `git fetch origin <base>` (a long drain's copy is stale), `git archive origin/<base> | tar -x -C <a scratch dir>`, run the same check there, delete it. Never switch branches for this - you may be in a tree you mustn't disturb. Green on the base -> yours: stop. Red on both -> the repo arrived broken (a wrong test command, a missing dep, an unrelated failure): not your blocker - report that it predates you and carry on. **Don't fix it, in the slice or on the base**: a drain never pushes the base; in a slice it's an unrelated change in the epic diff, on the base it moves the ground under sibling epics. Write it up as *Build it*'s out-of-scope bug, naming the one-line fix.
"Carry on" means against the underlying checks: only the invoking command wrong -> run the suite directly, name the invocation in the commit, tick against that. The suite itself broken -> nothing to tick: stop.
**Tick each box you verified** before reporting - the check before merging reads them: `gh issue view <n> --json body --jq .body`, `- [ ]` -> `- [x]` in a file written with a file-write tool, `gh issue edit <n> --body-file <file>`.

**1. Commit**, in the repo's commit style so its hooks accept it.
**No shared changelog edit (`CHANGELOG.md`, `RELEASE_NOTES.md`, ...) in a slice of an epic**, even if `CONTRIBUTING.md` or `AGENTS.md` asks per PR - parallel slices appending to it guarantee conflicts. The epic's one entry lands with the integration PR (*Every slice closed*), a slice shipped alone included; only a ticket with no epic writes one here.
**A per-file changeset** (`.changeset/` or similar) goes in *this* commit - written later, it never reaches the merge.

**Steps 2-6** are *Slice delivery*.

### Slice delivery (steps 2-6)

**Read the mode once**, from **Slice delivery** in `docs/agents/solve.md` (**absent** -> `github`; **any other value** -> stop and say so, never guess), and say it in your first report line ("slice delivery: local"). Then read exactly one file, whole:
- `github` -> [SLICES-GITHUB.md](./SLICES-GITHUB.md): one PR per slice, merged server-side.
- `local` -> [SLICES-LOCAL.md](./SLICES-LOCAL.md): no slice PR, a local merge commit, the epic branch pushed after each.

Steps 2-3 are the subagent's, the rest the draining agent's. The mode file gives the commands; the policy here holds in both.
**Step numbers are shared**: both files carry steps 2 (publish), 3 (record), the check before merging, 4 (merge), 5 (close the issue) and 6 (delete the branch). Each also has *Lane branches*, *A stopped member's activity* (where to look after the timeout) and *Unresolved slice checks* (where findings are kept).

`<slice-base>`: the **epic branch** for a hub slice, **the blocker's branch** for a stacked one whose blocker is still open.

**The output contract** - what any mode leaves true:
- merged into `<slice-base>` with a merge commit - never squash or rebase: the per-slice history *is* the review surface. A repo that forbids merge commits is a conflict to raise, not work around (`land` gates on it). A stacked slice merged straight into the epic branch drags the blocker's unreviewed commits along;
- the slice record carries `Closes #<n>`, **shipped** - the actual change in a line or two, not the goal restated - and **verified** - checks and suite green, tests at the story's seam (or `no tests - per spec` / `no tests - spike` / `chore`);
- the issue closed explicitly (`gh issue close <n>`) - a merge into a non-default branch won't, and that close releases the next tickets;
- the slice branch deleted only once you're off it and `git merge-base --is-ancestor` proves the merge landed (it fails -> stop, don't delete). `-d`, never `-D`, and `-d` is not the proof;
- **the epic branch on the remote and current** whenever it was the base;
- unresolved check findings reach the integration PR from the record the mode file's *Unresolved slice checks* names, never from memory.

#### Check before merging

1. **The report holds up** - not a re-run of steps 1-3: the slice branch exists where the mode file says, and the Definition of done boxes read `[x]` (`gh issue view <n> --json body --jq .body`, grepped for `- [ ]`). It doesn't -> `stopped`, name the mismatch; never merge on faith.
2. **The slice check** - not by you: a fresh subagent with only the ticket and the slice's diff, blind to how it was built and to the drain. Does everything in the diff serve this slice (no debug output, stray files, unrelated edits), and does every box point at a change it can name? It returns what's missing, nothing else.
   - Clean -> step 4.
   - Findings -> dispatch the slice once more through *Delegate the build*, same branch, with them; check again. One round only.
   - Still findings -> merge anyway: record them as the mode file says, and add them to `note`.

   It never stops the drain - it reads only a diff and can be wrong. It isn't a `code-review` pass; that's the integration PR's.

#### A merge refused, not for a conflict

Checks pending past the bound, a required review, a merge queue, a protection rule, a hook (the mode file's step 4 tells which): the slice stays `ready-to-merge`, unmerged, claimed, for a resumed run. Queued siblings keep merging, unless it refuses every merge into the epic branch (a required review on it, say) -> stop at once. Report the reason.

#### Resolving a slice-merge conflict

Only when step 4 stops on a conflict. One attempt, on the **slice branch** in its own tree - never on its base:

1. Merge the base into the slice branch - a merge commit, never `rebase` (the mode file's commands).
2. A subagent gets the ticket, its spec section and the conflicting files, and returns a close-out report:
   - **Semantic overlap** (same logic, signature or contract changed on both sides, or resolving alters behaviour beyond the slice's spec): `git -C <tree> merge --abort`, `stopped`, `reason` naming the files.
   - **Additive or mechanical overlap** (independent entries in a shared list, enum, switch, registry, test file or imports): resolve, verify the definition of done (*Close the loop*). Red: `git -C <tree> merge --abort`, `stopped` with what failed. Green: commit the merge, publish it per the mode file, `ready-to-merge`.

   A missing or malformed report is `stopped` - abort the merge yourself if it's still in progress. Either way the tree ends clean on the slice branch.
3. `ready-to-merge` -> step 4 again. Merged -> step 5; anything else - `stopped`, or a second conflict - is an **unresolved conflict**: stop and report the files.

## Draining an epic

**Startable** is every slice **of this epic** that's open, unblocked (every blocker done) and unclaimed - *find the next startable slice*. *Of this epic* is load-bearing: unscoped, the query returns the repo's lowest startable slice, and the drain ships another epic's slices into this branch and never ends. A `blocked-by` edge you can't resolve -> treat the slice as blocked and say which edge failed.
**Your own unfinished work first.** That query skips assigned slices, your own claims included. A person may share your `gh` account, so `@me` alone isn't yours: before the first round, resume only this epic's open slices assigned to `@me` that also carry a ship marker - a slice branch (remote, or a lane's local one per its record comment) or a slice PR. By where each reached:
- merged into its base -> step 5;
- no commits of its own -> rebuild on that branch;
- commits, boxes still `[ ]` -> the build didn't finish: dispatch it again on that branch, not a stop;
- commits, boxes ticked -> the check before merging.

Nothing records a stop - don't look for one. Resumed slices go before new ones, each in a lane, within the cap.

**Each round:**
1. **The batch** - up to 3 startable slices, lowest-numbered first, capped by free lanes (*Sizing the round* in [WORKTREES.md](./WORKTREES.md)); every round is a batch, even of one, so freed lanes get reused. The rest wait for the next round.
2. **Dispatch** every member concurrently through *Delegate the build*, each in its lane (*Lane worktrees, for a parallel batch* in [WORKTREES.md](./WORKTREES.md)). Each subagent claims its own slice; don't pre-claim.
3. **Merge** - once all have reported, each `ready-to-merge` member into the epic branch, one at a time in arrival order: the check before merging and steps 4-6.
4. **Report** one consolidated line, each `note` or `reason` in its member's clause: "batch of 3: 004 merged - `<note>`, 005 merged, 006 stopped - `<reason>`".

**Never wait on a report that isn't coming.** A subagent that errors out or is killed is a missing report (*Delegate the build*); one silent for **2 hours from its own dispatch** -> `stopped`, `reason: "subagent exceeded the wait bound with no report"`. Its siblings' merges go ahead.
**A stopped member** halts the drain once its ready siblings merge: don't merge, replace or retry it. Before resolving the stop (a retry, reassigning its lane), check its slice branch for work after the timeout mark (the mode file's *A stopped member's activity*) - redispatching over live work loses it.
**An unresolved conflict** halts the queue at once: ready members not yet merged stay claimed, built, their lanes unparked, for a resumed run (*Your own unfinished work first*).

Then look again. The drain's one pre-check covers every round.

It ends one of these ways, never "keep going anyway":
- **Nothing startable, slices still open** (blocked, or claimed by someone else) - **stop**, report which remain and what holds each; never take a blocked or someone else's slice. An empty startable query doesn't tell this from done: only `gh issue view <epic> --json subIssues --jq '[.subIssues.nodes[] | select(.state == "OPEN")]'` empty too means done.
- **A slice can't be completed** - the halt above; resume once it's resolved.
- **A merge refused, not for a conflict** - stop once the siblings it allows have merged (*Slice delivery*), and report the reason.
- **An unresolved merge conflict**, or any conflict outside a slice merge - `git status` for the files, **stop and report**; never auto-resolve on the epic branch or merge unverified code.
- **Every slice closed** - below.

### Every slice closed

1. A shared changelog or release notes file (`CHANGELOG.md`, `RELEASE_NOTES.md`, or what `CONTRIBUTING` names) -> the **feature's** one entry, in its format.
2. The epic changes what a user sees -> its before/after first: [VISUAL-EVIDENCE.md](./VISUAL-EVIDENCE.md).
3. Open the **integration PR** - the epic branch into its destination (**Branching**) - as a **draft**, `--label solve:epic`, its body carrying:
   - `Closes #<epic>`, and a line that it merges via `land` once a person has reviewed it - ship never merges it;
   - **Unresolved slice checks** - one line each, the finding and a link, from the mode file's *Unresolved slice checks*; none -> omit;
   - **Issues to file - publish from here** - every comment starting `<!-- ship:issue-draft -->` on the epic's slices (`gh issue view <epic> --json subIssues`, then `gh issue view <n> --json comments`), each draft whole; none -> omit;
   - per lane still standing from the last round: its path, the machine, and `git worktree remove <path>` for after the merge (*Cleanup* in [WORKTREES.md](./WORKTREES.md)).

   Where evidence applies, read the PR back against its gate before reporting it ready.
4. **Never close the epic** - "every slice closed" is checkable, "the feature is delivered" is a judgement. Leave it open (a merge into the default branch closes it anyway; into `develop` it stays open - a person's call).
5. Point them at `code-review` on the integration PR (`solve-flow.md` -> **Reviewing**), then **`land`**: it merges and closes out the epic branch, lanes, epic issue and leftover slice branches.
