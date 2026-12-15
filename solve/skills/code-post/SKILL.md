---
name: code-post
description: "Publishes a code-review report on the PR - inline comments in one review, tickets or ADRs for what doesn't belong there - after re-checking each finding against the current code. Also delivers a re-review's thread replies and closes."
---

# code-post - Deliver a Review Where It Belongs

You deliver a `code-review` report the caller has already read; you never review. Being invoked is the go-ahead: post the review as written, unless step 1 asks a question or a step 4 condition holds.

## Contract

1. **Re-verify first.** Read the current code at each `file:line`; post only what you re-confirm (already fixed -> *Dropped*, never mentioned to the author - not even in the unattended left-out line).
2. **Keep the certainty.** A `probable` finding goes out with its assumption and what would confirm it - never as a flat assertion.
3. **The stance is the caller's.** A plain comment unless the caller names approve or request-changes; never inferred from the Verdict.
4. **One submission.** All inline comments go out as a single review.
5. **No duplicates.** Check existing comments first - yours from an earlier run, or another reviewer's.

## 1 - Resolve source and target

**Source:**

- A `code-review` report from this session, or a file, paste or link with one -> use it. If a supplied one lacks certainty labels, severities or *Solid*, map what it has, name the rules you can't apply, never invent the rest.
- None -> stop: run `code-review` first.

**Target:**

- PR URL or number -> that PR.
- None given -> the PR the source names; only if it names none, the current branch's open PR.
- No PR -> hand the report back as a file and say why; never invent a destination.

State source, target, and whether the PR head moved since the review ran. Then, before drafting anything, ask (unattended: see step 4):

- **`Inconclusive` Verdict** - offer: deliver with the Verdict line stating it, or re-run `code-review`.
- **The caller's own PR** - offer: apply the fixes directly, or keep the report as notes. Deliver only if they still want it.

## 2 - Route each finding

One destination per finding:

- **Inline** - a `file:line` on a line the diff changed.
- **Review body** - change-level findings, findings on lines outside the diff, the report's *Solid* section (always carried), grouped nitpicks. The report's Verdict line closes the body, verbatim.
- **Ticket** - a real blocker too large for this PR, or missing work it reveals. Create it via the repo's tracker operations; reference it from the body.
- **ADR / glossary** - a design gap or terminology clash, not a defect in this diff. Hand it to `vocab` (or write it where the repo keeps those); reference it from the body.
- **Not posted** - the Coverage block and notes on the reviewer's own run.
- **Dropped** - fixed since the review (rule 1), already said (rule 5), or a nitpick the caller cut.

By severity:

- **Blockers** - all of them, inline where the line allows. Each opens with `**Blocker:**` - in the body, as its own paragraph - so `code-resolve` knows the reviewer closes that thread. A Blocker whose ticket isn't created (unattended, or creation failed) goes inline or in the body instead, and isn't named as left out.
- **Suggestions** - as written.
- **Nitpicks** - one grouped comment in the body, never inline. Offer to drop them only in the stop package; never stop just for that.

## 3 - Draft

Each comment keeps `code-review`'s shape: defect, consequence, smallest fix - one paragraph each.

- Address the code, not the author.
- No preamble, praise filler or restated diff.
- A suggested-change block only for a one-line substitution verified against current code.
- Language and tone from the session.

## 4 - Post, or stop and show

Post straight away (step 5) unless one of these holds - then show the whole package below, before anything is posted or created, and wait for approval:

- A finding no longer re-verifies as written.
- The PR head moved since the review ran.
- A ticket or ADR would be created.
- The caller asked to see it first.

Step 1's questions aren't asked again here. Say which condition stopped you; apply only what the caller approves.

**Unattended** (no one to answer) -> post what holds as written; leave out what needed approval (findings that no longer re-verify, tickets, ADRs) and close the body with one line naming what was left out and why - in the report too. An `Inconclusive` Verdict goes out stating it; the caller's own PR gets the review too. If the Verdict rested on a finding dropped as fixed, leave the Verdict line out and say so in the report. The stance stays a plain comment.

```markdown
## Review body

[Change-level findings, Solid, grouped nitpicks, and the report's Verdict line verbatim]

## Inline comments (N)

- `file:line` - _(verified | probable)_

  "{exact comment text}"

## Elsewhere

- Ticket: "{title}" - {why it isn't a PR comment}
- ADR / glossary: {what, via vocab}

## Dropped (N)

- `file:line` - already fixed in {commit} | already raised by {author} | nitpick, on request

## Stance

Plain comment. The Verdict suggests: {Request changes if `Not ready` | Approve if `Ready` | nothing if `Inconclusive`}. The choice is yours - say so and it changes.
```

## 5 - Post

1. **Tickets and ADRs first**, so the body carries their real handles - never a placeholder, never a later edit to the body. A ticket that fails to create doesn't block the review: post without its reference and report it.
2. **Submit the review** - body plus all inline comments, the approved stance.
3. **Report what landed** - the text sent, what posted, what failed (partway failures too - never assume success), what was dropped and why, and the Verdict's stance suggestion if it differs from the one used. A comment that fails to anchor because its line moved: name it, never move it to the body silently.

Then stop: answering the author is `code-resolve`'s job.

## Delivering a re-review

A re-review delivers thread actions, not a new review. Same contract: re-verify each verdict, then post straight away. Stop and show the whole delivery once, before posting any of it, when a verdict no longer holds as written, the PR head moved since the re-review, the caller asked to see it first, or new findings hit a step 4 condition. Unattended: post the actions that hold and report the rest. New findings go out without a Verdict line - the re-review's own Verdict is not posted.

```markdown
## Close (N)

- `file:line` (@reviewer) - Fixed in {commit}

## Reply and keep open (N)

- `file:line` - "{exact reply text}"

## New findings

[Delivered as a normal review, following steps 2-5, or `None`]
```

Post the replies, resolve the *Close* threads, then submit any new findings as one review. Report what landed. Never close a Blocker another reviewer raised: verified fixed -> reply with the fixing commit and leave it open for them.
