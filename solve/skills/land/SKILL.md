---
name: land
description: Merges a finished epic's integration PR once a person has reviewed it, then cleans up what the drain left - lane worktrees, epic and slice branches, the epic issue. Never decides acceptance itself.
---

# land - put the epic in

`ship` stops at a draft integration PR; `land` runs once a person has judged the feature delivered. **Invoking it isn't that judgement.** Every gate runs before a merge; a failure stops it - report it, never work around it.

Work from the repo's main working tree. Branch names come from `docs/agents/solve.md` -> **Branching**; no such file: the default branch is the destination, branches are `feature/<feature>/epic` and `feature/<feature>/<NNN-slug>`. `<type>/<feature>/` below is that namespace.

## What you were handed

An epic number, branch, PR URL or feature name -> the PRs whose head is the epic branch, any state:

- **One open** -> the target.
- **Several open, or several merged** -> ask which; don't pick.
- **None open, one merged** -> resume path: skip the gates and *Merge it*; show the plan, then *Close it out*.
- **None open, one closed unmerged** -> rejected. Stop - landing it isn't your call.
- **None** -> nothing to land; say so and re-check the branch name you resolved.

## Check first

Run 1-4 in order. Gate 5 needs a non-draft PR, so it runs inside *Merge it*.

1. **Still merges clean into the destination.** Fetch, then test-merge `origin/<epic-branch>` into `origin/<destination>` without touching the tree (`git merge-tree --name-only`). The verdict is the exit code - 0 clean, 1 conflict - never stdout. Exit 1 with `not something we can merge` is a ref that didn't resolve: re-check the names, it isn't a conflict.
   Conflict -> **stop**: report the files and the sibling epic that caused them (the `<epic>..<destination>` commits touching each file, not the file's full history). Never resolve another epic's overlap yourself. Landing several epics: probe them all, show the whole collision set, land the clean ones first.
2. **Merge commits allowed** (`mergeCommitAllowed`). Not -> **stop**: a repo setting for a human to change, never squashed around.
3. **It's the integration PR** - head the epic branch, base the destination.
4. **Every slice closed, and the suite green.** The epic's sub-issues, read directly: none open (not the *find the next startable slice* operation - it goes silent on a halted drain). Then run the repo's tests on `origin/<epic-branch>` yourself, in a scratch export with its own deps installed - never by switching the main tree or borrowing its deps; delete it after.
   - **Green** -> proceed.
   - **Failed** -> stop. Unless the destination fails the same tests: that predates the epic - report it for the base's owner and proceed.
   - **Never ran** (broken script, missing runner or module) is no signal, not a pass - even when the destination doesn't run either. Invoke the suite directly; report the broken script and the invocation used. Still no run -> stop.

**Show the plan and wait for a yes**: the PR, the merge method, every branch and lane worktree *Close it out* will delete, and - listed, not gated - what review left open: unresolved threads, the PR body's **Unresolved slice checks** and **Issues to file** and `code-resolve` deferred sections. On the resume path the plan is the deletions. Invoking `land` isn't consent to the specifics. No way to get an answer -> stop and hand over the plan; silence is never a yes.

## Merge it

Nothing here runs before the yes.

1. Switch the main tree to the destination and pull. Refused (uncommitted work) -> stop; never force.
2. Un-draft the PR (`gh pr ready`).
3. **Gate 5, mergeable**: `state` OPEN, `mergeable` MERGEABLE, `mergeStateStatus` CLEAN, `reviewDecision` not CHANGES_REQUESTED, every check SUCCESS, NEUTRAL or SKIPPED. Pending or `UNKNOWN` right after un-drafting -> watch it settle, within a bounded wait. Anything still unmet -> stop, re-draft the PR (`gh pr ready --undo`), then report.
4. Merge with a merge commit (`gh pr merge --merge`) - never squash or rebase.

`Closes #<epic>` closes the epic issue only when the destination is the default branch - otherwise *Close it out* step 4.

## Close it out

In this order. Over all of it:

- **Prove it landed before removing anything**: after a fetch, `origin/<branch>` is an ancestor of `origin/<destination>`. No remote copy (a `local` drain's slice branch, or one auto-deleted on merge) -> its local ref against `origin/<destination>`. The epic branch first, before step 1 - not provably merged -> remove nothing, stop and report. Then each branch in steps 2 and 3; one not provably merged stays, reported.
- **Never a flag that overrides a refusal** - no `git branch -D`, no `git worktree remove --force`. Nor are the refusals the check: `git branch -d` validates against the upstream, not the destination, and `git worktree remove` takes a clean worktree holding unmerged work.
- **Only this epic** - another epic's worktree or branch that looks abandoned is someone's drain in progress.

**1. Lane worktrees** a parallel batch left ([WORKTREES.md](../ship/WORKTREES.md) -> *Lane worktrees, for a parallel batch*). Remove each one the PR body or epic issue names that `git worktree list` also shows; named but not listed -> another machine, report it. Dirty -> leave it, report what's uncommitted, keep removing the rest; its slice branch stays for step 3 to report.

**2. The epic branch**, locally and on the remote; already gone remotely counts as done. On the resume path, switch to the destination and pull first; refused -> stop, reporting what step 1 already removed.

**3. Leftover local slice branches** in this epic's namespace `<type>/<feature>/*`, minus the epic branch. Never unscoped: `git branch --merged` alone lists other epics' branches and the destination itself, which git deletes locally. Prove each; delete it locally, and on the remote if it's there.

**4. The epic issue**, if still open: close it, referencing the merged PR - the yes plus the merge is the acceptance.

## Report

What was merged, what was deleted, and - separately - **what you found and left alone**: lane worktrees on other machines or of other epics, dirty lanes, branches not provably merged, slices someone reopened.
**Gate 1 stopped you -> say this epic is left mid-air**: lane worktrees and both branches still stand, and it lands unchanged once the overlap is resolved. Name the conflicting files.
