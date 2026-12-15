# Slice delivery - github

Steps 2-6 when **Slice delivery** in `docs/agents/solve.md` is `github`, or absent. The contract, `<slice-base>` and the policy shared with `local` are in *Slice delivery* in `SKILL.md`; this file gives the commands. Each slice travels as its own PR into `<slice-base>`, merged server-side with `gh pr merge`.

**2. Push the slice branch.**
`git push -u origin <slice-branch>` - a PR needs it, and step 6 verifies and deletes against it.

**3. Open the PR** against `<slice-base>`. A PR for the slice branch may already exist from an earlier run (`gh pr list --head <slice-branch> --state all`): open -> reuse it; merged -> report it, step 4 skips the merge; closed unmerged, its base branch gone from the remote -> open a fresh PR for the branch; closed by a person -> `stopped`, `reason: "slice PR closed unmerged"`, never reopen it.
Body: the repo's PR template (`.github/PULL_REQUEST_TEMPLATE.md`) if it has one, otherwise short prose (no hard-wrap): `Closes #<n>` (it won't auto-close on merge), **what shipped**, **verified**.

## Check before merging

- **The slice branch exists**: `git fetch`, then `origin/<slice-branch>` is there.
- **The slice's diff**: `gh pr diff <pr>`. The re-dispatch reuses the same branch and PR.
- **Findings still open after the round**: post them as a comment on the slice PR, starting with the hidden marker `<!-- ship:slice-check -->`.

## Merge, close, delete

**4. Merge the slice into `<slice-base>`**: `gh pr merge <pr> --merge`. Already merged (`gh pr view <pr> --json state` reads `MERGED`) -> step 5; `CLOSED` -> step 3's rule.
**Required checks** - wherever this step waits on them: `gh pr checks <pr> --watch --required --fail-fast`, at most 2 hours. "no checks reported" exits 1 but means there's nothing to wait for: treat it as green. Then, once `gh pr view <pr> --json mergeable` no longer reads `UNKNOWN`, merge.
**Refused for a merge conflict?** *Resolving a slice-merge conflict* in `SKILL.md`, with the commands below. Whatever it can't land is an **unresolved conflict**: stop and report the files.
**Refused for any other reason** - required checks still pending -> wait for them as above and merge once more; red, past the bound, or anything that needs a person (a required review, a merge queue, a protection rule) -> *A merge refused, not for a conflict* in `SKILL.md`. Never `--admin`, never `--auto`.

**5. Close the issue** (`gh issue close <n>`), which also fires the **retarget**: any slice stacked on this one moves its PR base to the epic branch. Enumerate them, don't guess - `gh pr list --base <slice-branch>` is the list, and each one gets `gh pr edit <pr> --base <epic-branch>`.
Skip this and step 6 closes those PRs outright: GitHub closes any open PR whose base branch is deleted. Retarget and delete commands: `docs/agents/solve.md` -> **Branching**; the ones here are the default.

**6. Delete the slice branch.** In the shared tree, get off it with `git switch <slice-base> && git pull` - the server-side merge left you on it, and the `pull` leaves the base current for the next slice. In a lane, detach first (*Freeing a lane* in [WORKTREES.md](./WORKTREES.md)) - the branch is checked out there, so `-d` is refused. Then `git branch -d <slice-branch>` + `git push origin --delete <slice-branch>`.
- **After the retarget (step 5), never before** - dropping a branch an open PR still targets orphans the slice stacked on it. So `gh pr merge --delete-branch` at step 4 is the wrong tool.
- **The proof**, both sides **remote** refs: `git fetch`, then `git merge-base --is-ancestor origin/<slice-branch> origin/<slice-base>` - your local base doesn't have the server-side merge yet, and a stacked slice checked against the epic branch reads as missing. `-d` alone validates against the upstream step 2 set, not the base, and deletes an unmerged branch exiting 0.

## Resolving a slice-merge conflict

- **Merge the base in**: `git -C <tree> fetch && git -C <tree> merge origin/<slice-base>`.
- **Publish the resolution**: after committing the merge, `git -C <tree> push`.
- **Merge again**: step 4, waiting for the required checks first. Checks red or past the bound -> **unresolved conflict**.

## Unresolved slice checks, for the integration PR

Every slice PR merged into the epic branch (`gh pr list --base <epic-branch> --state merged`) that carries a `<!-- ship:slice-check -->` comment - the link is to that comment.

## Lane branches

When *Creating a lane* or *Reusing a lane* in [WORKTREES.md](./WORKTREES.md) cuts the member's slice branch, push it right then, before dispatch: `git -C <lane-path> push -u origin <member-slice-branch>`.

## A stopped member's activity

`origin/<member-slice-branch>`: pushes after the timeout mark.
