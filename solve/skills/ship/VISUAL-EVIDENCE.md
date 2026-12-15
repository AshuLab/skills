# Visual evidence for the integration PR

When the epic changes what a user sees, the integration PR carries a before/after for each affected view. ship owns *that the evidence exists and is honest*; starting and driving the app is the repo's business (README, scripts, `AGENTS.md`/`CLAUDE.md`) and the session's browser or simulator skill.

## Does it apply

Decide once, at the end of the drain, before opening the integration PR:

- **No UI in the repo** (library, CLI, service) -> skip this file; nothing goes in the PR.
- **A UI the epic doesn't touch** (judged on the whole epic diff, not the slice reports) -> the PR body gets one line, `Visual evidence: n/a - <why>`.
- **The epic changes what a user sees** -> everything below.

## Which views

Start from the slices' optional `uiImpact` lists (*Delegate the build*), then check them against the epic diff (`git diff <baseline>...origin/<epic>`) and the spec's Scope stories and their "done when" lines. Add what no slice could see: a shared component, stylesheet, asset, dependency or config change moves views nobody listed.

Capture **states**, not just pages: each story's visible "done when", plus the empty, error and loading states the epic added. A new view has only an *after* - say "new"; a removed one only a *before*. Viewport or theme variants only when the epic is about them.

## Capture

Both shots are exports of an exact commit, never a working tree - like *Close the loop*'s "whether you broke it" check against the base. `git fetch origin <epic> <destination>` first - `gh pr merge` merges server-side, so a local `origin/<epic>` can miss the last slice.

- **Baseline** - `git merge-base origin/<epic> origin/<destination>`, derived, not remembered - the "before" the PR's own diff is measured from, so base changes merged into the epic mid-drain aren't credited to it.
- **After** - `origin/<epic>` as it stands.

For each: `git archive <sha> | tar -x -C <scratch dir>`, link the gitignored config from the shared tree (`.env*`, never copy - [WORKTREES.md](./WORKTREES.md) -> *Making it runnable*), install, start the app, capture. PNGs go **outside** any repo, named `<view>-before.png` / `<view>-after.png`. Delete the exports when done.

Do it in a subagent - screenshots and server logs are bulk the draining agent shouldn't carry. It returns view, state and path per shot, and what it couldn't capture.

**Bounded.** The app won't come up after a couple of honest attempts, the baseline can't run against today's state (a migration the old code can't read), or a view needs access the run lacks -> stop and record the gap. A missing shot is reported missing - never a mock, a hand-edited screenshot or the wrong build.

**Data.** Seed or fake data only. The linked config may point at a developer's real database or services: override those URLs in the process environment (never by editing the linked file) to a throwaway seeded instance; if there is none, record the gap instead of capturing. Look at every image before it ships: a token, email, customer name or real record in a screenshot is published to everyone who can read the PR.

## Publish

`gh pr create` and `gh pr edit` take `--attach <file>#<alt text>` and rewrite a matching `![alt](./file.png)` in the body to the uploaded asset (a `gh` without `--attach` -> record the gap). Write the body to a file **next to the PNGs** - the references resolve relative to it:

```
## Visual evidence

Baseline `<short sha>` -> epic tip `<short sha>`.

| View / state | Before | After |
|---|---|---|
| Settings > Billing | ![before](./billing-before.png) | ![after](./billing-after.png) |
| Export dialog (error) | new | ![after](./export-error-after.png) |

Not captured: <view> - <why>.
```

`gh pr create --draft --label solve:epic --body-file <dir>/body.md --attach <dir>/billing-before.png ...`, one `--attach` per image. A state added after the PR exists: `gh pr edit <pr> --attach ...`.

One short line under the table for what a picture can't show (a hover state, an animation); no narration of what it does show.

## The gate

When the epic changes what a user sees, ship doesn't report the epic ready until, reading the PR back (`gh pr view <pr> --json body`):

- a `## Visual evidence` section is there, every row two images or one image and "new"/"removed";
- every image is an uploaded URL - no `./file.png` left unrewritten;
- anything not captured is named under *Not captured*, with the reason.

Not met -> the report opens with the concrete gap ("billing view: baseline wouldn't boot, needs migration 0042") and doesn't call the PR ready for review. A gap isn't a failed drain, but it's never glossed over.
