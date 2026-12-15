# Slice delivery - local

Steps 2-6 when **Slice delivery** in `docs/agents/solve.md` is `local`. The contract, `<slice-base>` and the policy shared with `github` are in *Slice delivery* in `SKILL.md`; this file gives the commands.

No slice PR exists and a slice branch is never pushed. The slice's record is its **merge commit**; the draining agent merges it in the shared tree and pushes the **epic branch** after every merge, so `origin/<epic-branch>` stays current for lanes, resume, other clones and `land`. Issues, the epic branch and the integration PR stay on GitHub. All branches are local to this repository, so the shared tree and every lane see each other's slice branches.

**2. Publish the slice** - nothing to push. The subagent stops after its commit and reports with `pr` set to `null`. Never push a slice branch: nothing reads it on the remote, and `land` would find a stray.

**3. Record the slice** - written at the merge (step 4); the subagent hands over its content as the report's `shipped` and `verified`.

## Check before merging

- **The slice branch exists**: `git rev-parse --verify <slice-branch>`.
- **The slice's diff**: `git diff <slice-base>...<slice-branch>`. The re-dispatch reuses the same branch.
- **Findings still open after the round**: they go in the merge commit message, one line each starting `ship:slice-check:` (step 4).

## Merge, close, delete

**4. Merge the slice into `<slice-base>`.**
A **stacked** slice's branch and its blocker's are local-only until merged: **stacks are single-clone**. The blocker's branch isn't in this clone, or a lane holds it so `git switch <blocker-branch>` is refused -> stop and say so.
**Already merged?** `git log --merges --grep='^Merge slice #<n> into' --format=%h -1 <slice-base>` finds this slice's merge commit -> an earlier attempt died before the push or the close: skip the merge and go on from the push. A slice branch that is an ancestor of `<slice-base>` *without* such a commit: `outcome: "stopped"`, `reason: "slice branch has no commits of its own"`.
In the **shared tree**, clean, and never anywhere else: `git switch <slice-base>`; for the epic branch also `git fetch && git pull --ff-only` (the blocker's branch has no remote). Pull refused because the epic branch **diverged** from `origin/<epic-branch>` -> stop and report the local-only commits (`git log origin/<epic-branch>..<epic-branch>`); never reset or force. Write the message into the run's scratch dir (`mktemp -d`) with a file-write tool, never through the shell; `shipped` and `verified` come from the build's close-out report, even after a conflict resolution:

```
Merge slice #<n> into <slice-base>: <ticket title>

Closes #<n>

shipped: <the report's shipped>
verified: <the report's verified>
ship:slice-check: <the finding>      (only a slice whose check still had findings; one line each)
```

then `git merge --no-ff <slice-branch> -F "<dir>/msg"`. Landed on the **epic branch** -> `git push origin <epic-branch>`. Refused as non-fast-forward -> stop and report, never force; the merge stays in the local epic branch, and a person settles the divergence, then finishes by hand: push, `gh issue close <n>`, step 6. Landed on a blocker's branch -> no push.
**The merge stopped on a conflict?** `git merge --abort` first, then *Resolving a slice-merge conflict* in `SKILL.md`, with the commands below. Whatever it can't land is an **unresolved conflict**: stop and report the files.
**Stopped for any other reason** - a commit-msg hook rejecting the message, say - `git merge --abort` if `git rev-parse -q --verify MERGE_HEAD` finds a merge in progress, then *A merge refused, not for a conflict* in `SKILL.md`.

**5. Close the issue** (`gh issue close <n>`). Nothing to retarget: a slice stacked on this one resolves its base at its own merge.

**6. Delete the slice branch.** In the shared tree step 4 already left you on the base; in a lane, detach first (*Freeing a lane* in [WORKTREES.md](./WORKTREES.md)) - the branch is checked out there, so `-d` is refused. **The proof**, after the push: `git fetch` and `git merge-base --is-ancestor <slice-branch> origin/<epic-branch>` (for a blocker's branch, the local ref - nothing else holds it). Then `git branch -d <slice-branch>`; there is no remote branch to delete.

## Resolving a slice-merge conflict

- **Merge the base in**: `git -C <tree> switch <slice-branch>` first - after step 4's abort the shared tree is still on the base - then `git -C <tree> merge <slice-base>` (the local ref is current in this mode).
- **Publish the resolution**: nothing to push.
- **Merge again**: step 4 - no PR checks to wait for.

## Unresolved slice checks, for the integration PR

`git log --merges --grep='^ship:slice-check:' --format='%h%n%b' origin/<destination>..<epic-branch>` - each matching merge commit's findings, linked by its short hash.

## Lane branches

When *Creating a lane* or *Reusing a lane* in [WORKTREES.md](./WORKTREES.md) cuts the member's slice branch (`--no-track`, as that file says), no push.

## A stopped member's activity

The slice branch in its lane - no remote ref: `git -C <lane-path> log --since=<mark>`.
