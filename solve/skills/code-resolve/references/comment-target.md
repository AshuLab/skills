# Comment acquisition target

Use any GitHub (or equivalent) integration, API or CLI; the evidence matters, not the transport.

## Required evidence

Collect before judging:

- PR title, author, base/head refs.
- Every review comment and thread: inline (file, line, diff side) and general.
- Thread resolution state where the platform exposes it - comments alone don't prove a thread resolved.
- Any reply the PR author already left on each thread.
- The current head commit.
- The identity this run posts as, to compare with the PR's author.

## CLI fallback

```bash
gh pr view <n> --repo <owner>/<repo> --json title,author,baseRefName,headRefName,comments,reviews
gh api repos/<owner>/<repo>/pulls/<n>/comments   # inline review comments
gh api repos/<owner>/<repo>/issues/<n>/comments  # general conversation comments
gh api graphql -f query='...reviewThreads...'    # thread resolution state; gh pr view does not expose it reliably
```

A required field you can't retrieve is marked unavailable, never inferred.

## Identity

```bash
gh api user --jq .login                                    # who this run posts as
gh pr view <n> --repo <owner>/<repo> --json author --jq .author.login
```

A GitHub App or bot token usually can't answer `gh api user`; use the identity the session injected for git and GitHub actions. Compare logins case-insensitively.

## Posting

Every body goes through a file, never typed into the command (SKILL.md rule 10). `-F body=@file` reads the file; a plain `-f` would send the literal text.

```bash
# reply on an inline thread (id = the thread's first comment's databaseId)
gh api repos/<owner>/<repo>/pulls/<n>/comments/<comment_id>/replies -F body=@reply.md

# resolve a thread (id = the thread's node id from the reviewThreads query)
gh api graphql -f query='mutation($id:ID!){resolveReviewThread(input:{threadId:$id}){thread{isResolved}}}' -f id=<threadId>

# PR-level comment (summary, replies to general comments)
gh pr comment <n> --repo <owner>/<repo> --body-file summary.md

# PR description: read it, replace only the marked section, write it back
gh pr view <n> --repo <owner>/<repo> --json body --jq .body > body.md
gh pr edit <n> --repo <owner>/<repo> --body-file body.md
```

The `reviewThreads` query returns what the reply and resolve calls need: each thread's node `id`, `isResolved`, `isOutdated`, `path`, `line`, and its comments' `databaseId`, `author { login }`, `body` and `createdAt`.
