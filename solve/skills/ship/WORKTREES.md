# Lane worktrees

The only worktrees `ship` creates are a parallel batch's lanes; an epic drains in the shared tree (*Pick the tree* in `SKILL.md`).

## The path

From **Worktrees** in `docs/agents/solve.md` - default `~/.solve/worktrees/<repo>/<feature>/`, `<repo>` being the repository directory's name. A lane is that path with `<feature>` replaced by `<feature>--lane-<N>`. `<feature>` keeps two epics in one repo apart, `<repo>` the same feature name in two repos: a configured path without `<repo>` collides across repos, and the collision looks exactly like another agent holding your lane.

`<feature>` is the epic's token, fixed once for the epic (*Build it*) - never re-slugify it here.

## The record comment

One comment on the epic issue per lane path, posted when the path is first created (not on reuse), so a halted drain still shows where each lane lives and on which machine. Write the body into the run's scratch dir (`mktemp -d`) with a file-write tool, never through the shell, and post it with `gh issue comment <epic> --body-file "<dir>/body"` - `gh` without `--body` or `--body-file` opens an interactive prompt that hangs a drain with no output.

Fill every `<token>`: `<user>` is `whoami`, `<host>` is `hostname`, `<os> <arch>` is `uname -sm` - a bare hostname repeats across people and machines. The footer stays informational, no cleanup steps: who removes a lane is `land`'s business and can change; a posted comment can't.

```markdown
**Lane <N> worktree**

- **Machine:** `<user>@<host>` (<os> <arch>)
- **Path:** `<lane-path>`
- **Epic branch:** `<epic-branch>`
- **First slice:** #<n> (`<member-slice-branch>`)

Created by [`solve:ship`](https://github.com/AshuLab/skills/blob/main/solve/skills/ship/WORKTREES.md) to build slices in parallel. The lane is reused between rounds, so it may be on another slice now: `git -C <lane-path> branch --show-current`.
```

## Lane worktrees, for a parallel batch

Up to 3 lanes - the concurrency cap *Draining an epic* in `SKILL.md` dispatches - alongside the shared tree. Every batch uses lanes (concurrent subagents can't share a tree) and nothing turns them off; a single-slice run never creates one. A lane is a **slot**: it outlives its occupants and is reused round after round.

The lane path is *The path* above, `N` from 1 to 3; `lane-<N>` is fixed, not slugified. A configured path inside the repo (`.worktrees/`) nests the lane in the shared tree, where `git status` sees it as untracked content and trips *Pick the tree*'s dirty-tree checks - it needs a `.gitignore` entry; the default avoids it.

**Sizing the round**: before assigning, count free lanes. Detached HEAD is free; a named slice branch checked out is occupied - an in-flight build, or an earlier round's stopped member not yet resolved. A lane not yet created counts as free: capacity is the cap minus occupied lanes, not the paths on disk. The batch is the smaller of 3 startable hub slices and the free lanes; a slice that doesn't fit waits for the next round.

**Assigning a lane**: one member at a time, in dispatch order, claiming each lane before the next member so two never get the same one. First, if any lane - free or occupied - already has `<member-slice-branch>` checked out, that's the member's lane (a stopped member resuming - its branch can't be checked out anywhere else). Otherwise take the first free lane - reused if one exists, created if not - and move it onto the member's branch right away.

**Creating a lane** (no worktree at the path): the shared tree holds `<epic-branch>` and git refuses a second checkout of it, so cut the member's slice branch (*Build it*) here, off the remote epic tip - the local ref misses an earlier round's server-side merges:

```
git fetch
git worktree add --no-track -b <member-slice-branch> <lane-path> origin/<epic-branch>
```

`--no-track` (here and when reusing), so a stray `git pull` can't merge the epic into the slice and `git branch -d` at step 6 compares against the base. Then post *The record comment* and run *Making it runnable*.

**Reusing a lane** (the path exists, parked by an earlier occupant) - no `worktree add`:

```
git -C <lane-path> fetch
git -C <lane-path> switch --no-track -c <member-slice-branch> origin/<epic-branch>
```

Symlinks and install carry over - skip *Making it runnable* **unless** the new branch's lockfile differs (diff it before skipping); then its step 2 runs again.

Either way, publish the branch the way the mode file's *Lane branches* says, before dispatch. The draining agent cuts it; the subagent builds on it, already checked out (*Delegate the build*).

**Freeing a lane**: once the member's merge lands (*Close the loop* step 4 in `SKILL.md`), get off its branch so step 6 can delete it. Not `git switch <epic-branch>` - the shared tree holds it. Detach: `git fetch && git -C <lane-path> switch --detach origin/<epic-branch>`, and leave the lane parked there. Lanes are never torn down mid-drain.
Then **clear its build output**: `git -C <lane-path> clean -ndX` lists what git ignores; `rm -rf` by full path only the compiler and bundler output in it (`dist`, `target`, `.build/out`, ...). Keep dependencies, downloads, linked config, whatever the bootstrap made, and anything you can't identify. Never delete with `git clean -X`: given `.build/out`, it takes all of `.build`. A failed delete goes in the report, it doesn't stop the drain.
Only a landed merge frees a lane. In a halting batch every `ready-to-merge` member still merges and parks; these stay unparked on their own branch:
- a stopped member's lane - left for whoever resolves the stop to inspect, not assigned to a later round until then;
- a member whose merge stayed unresolved after the slice-branch attempt (*Resolving a slice-merge conflict* in `SKILL.md`) - attempt aborted, tree clean;
- a `ready-to-merge` sibling the conflict's queue-halt skipped - retried next round (*Draining an epic*).

Resuming any of them reuses that same lane, through *Assigning a lane*'s own-branch check.

**Removing a lane**: only once the drain has no more work for it - the epic's last round, or a halt with nothing left to retry - and never by `ship`: `land` does it, from the integration PR body (*Cleanup*).

## Making it runnable

In this order - config first, because a missing registry credential fails the install itself.

**1. Symlink the gitignored config** - a worktree carries only tracked files. Never copy: a copied secret outlives the worktree.

- **Link each of these that exists** - `.env` and its variants, `.npmrc` or whatever carries the registry credential, local certs and keyfiles. Check first: `ln -s` to a missing target succeeds silently, a dangling link nothing reports until the suite fails. A link whose name isn't gitignored shows up untracked, and the next `git add -A` commits it.
- **Never link** - `node_modules`, `dist`, `build`, `coverage`, caches, logs, and this repo's equivalents (`target/`, `vendor/`, `__pycache__`, ...). Branch-derived; sharing them ranges from useless to broken (native modules, per-branch deps, stale output).
- Anything else: if a command can recreate it, run the command instead of linking.

**2. Install dependencies** - the bootstrap command from **Worktrees** when `setup` captured one, otherwise inferred from the repo: its lockfile, `Makefile`, own scripts, `CONTRIBUTING`. No lockfile and nothing declared -> install nothing; `npm ci` fails outright without a lockfile. The bar: **the worktree runs the app and the test suite** - every slice's done depends on it.

**3. Report what you linked and installed.**

## Cleanup

`ship` never removes a lane - it doesn't merge the integration PR, so it never learns when one is safe to drop. It leaves each path in two places: the record comment on the epic issue (survives a halted drain) and a `git worktree remove <path>` line per standing lane in the integration PR body. `land` removes them.
