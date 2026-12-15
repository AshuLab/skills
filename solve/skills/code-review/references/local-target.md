# Local Git target

Evidence to gather for a local branch, optionally scoped to a file or directory.

## Required evidence

1. Confirm it's a Git repository; capture staged, unstaged and untracked state. Read every in-scope untracked file as a full addition - a filename from status is not evidence.
2. Resolve the real base (repo config, remote default branch, branch history, an existing PR) and verify the ref - not `main` by assumption; it may come from a release branch.
3. Collect commits since the merge base, the committed three-dot diff, the staged and unstaged diffs, and behind/ahead counts.
4. With a path, scope each diff to it without hiding change-level facts that affect it.
5. Run the repo's documented validation when feasible; record the real result.

A bad ref or empty combined diff -> stop and report. An implausible base -> ask rather than review the wrong change. An in-scope untracked file you can't read -> the review is incomplete; say so.

## CLI fallback

```bash
git status --short
git rev-parse --verify <base>
git log --oneline <base>..HEAD
git diff <base>...HEAD [-- <path>]
git diff [-- <path>]
git diff --staged [-- <path>]
git ls-files --others --exclude-standard [-- <path>]
git rev-list --left-right --count <base>...HEAD
```

Intent without a PR: referenced tickets, commit messages or a discoverable PR body; none states the request independently -> the skill's missing-spec rule.
