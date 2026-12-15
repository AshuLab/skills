# GitHub PR target

Evidence to gather for a GitHub PR, through any integration, API or CLI.

## Required evidence

- PR title, body, author, base/head refs, commits, changed files.
- The current diff, not an earlier patchset.
- Check/CI status - failed, running, absent or unavailable.
- Mergeability and merge-state status.
- Review threads with resolution state, plus reviews and comments (comments alone don't prove a thread resolved).
- Ahead/behind counts between base and head.

## Interpretation

- **CI first.** A failed required check is a change-level finding. Running, missing or inaccessible checks are limitations to state. Keep reviewing.
- **Review the current state.** Verify open feedback is actually addressed - commit messages aren't evidence. Applicable feedback left unattended is a Blocker. After commits landed post-review, separate resolved earlier findings from new changes.
- **Staleness isn't conflict.** A clean merge status doesn't prove the branch current. `behind > 0` or a conflict is a change-level finding; then check whether the base changed files this PR touches - a clean merge can still break logic.
- **Cross-fork PRs** - compare the base against the qualified head owner/ref.
- A field you can't retrieve (thread resolution included) is marked unavailable, never inferred.

## CLI fallback

```bash
gh pr view <n> --repo <owner>/<repo> --json title,body,author,files,commits,reviews,comments,mergeable,mergeStateStatus,baseRefName,headRefName,headRepositoryOwner
gh pr diff <n> --repo <owner>/<repo>
gh pr checks <n> --repo <owner>/<repo>
gh api repos/<owner>/<repo>/compare/<base>...<head> --jq '{ahead: .ahead_by, behind: .behind_by}'
```

`gh pr view` doesn't reliably expose thread resolution: use GraphQL/API.
