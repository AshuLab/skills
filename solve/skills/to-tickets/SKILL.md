---
name: to-tickets
description: Break a spec (or a plan) into vertical, agent-ready slices - small tickets an agent can pick up one at a time, each with a definition of done. Use it once you have a spec and want to split the work. Publishes each slice as a GitHub sub-issue with real dependency edges, then hands the epic's design artifacts off to the remote and marks the epic ready.
---

# to-tickets - break a spec into vertical, agent-ready slices

Draft first, quiz on granularity and blocking, then publish.

## What a slice is (fixed)

- **Vertical** - through every layer it touches (schema -> logic -> UI -> test), never one horizontal layer.
- **Demoable on its own** - shipped alone, the app still works and shows something. Split until it's the smallest cut that *still holds this*; a split that leaves the system broken went one too far.
- **Agent-ready** - one agent finishes it in a sitting without coming back to ask: no open design decisions (the spec settled them), a bounded seam (not "touch 15 files"), a verifiable definition of done.

The test: **could an agent pick this up and finish it without asking you anything?** If not, it's too big or under-specified - split it, or send it back to `to-spec`.

The trap the test misses: a slice that looks vertical and demoable but rests on new infrastructure - a first external process, a protocol client, a heavy new dependency. That's a sub-project hiding inside it; pull it out first as an enabling chore.

Wide refactors go expand-contract - add the new path, migrate callers onto it, remove the old - so the build never breaks mid-refactor. Spikes answer an open question and enabling chores unblock later slices; neither demos, each gets a verifiable done (findings recorded, the enablement in place), and both stay rare.

## Check each slice's blast radius

The spec describes the feature, not everything coupled to it. Before showing the draft, check every slice against the code it will touch, so none lands half-done:

- **It adds one more of something the repo has** - follow the closest existing instance out: every place it's registered, listed, configured, wired or tested is a place the new one has to reach too.
- **It changes something that exists** - follow what depends on it: callers, consumers, contracts, persisted data, anything that reads what it changes.

Whatever has to move for the change to be complete belongs in this slice, as observable boxes in its definition of done - named by the behavior they produce, not the files they touch. Split it out only if it stands on its own as a slice; never leave it implicit for the agent to stumble on.
Nothing to follow - the first of its kind -> say so in the draft: that's usually the hidden-infrastructure trap, and an enabling chore.
A touchpoint that needs a product call goes back to the spec, like any box smuggling a decision.

## Ticket format (fixed)

```markdown
# NNN - <title>

## Goal
One sentence: what this slice delivers.

## Context
Spec: story N - "<the story, quoted>" (link its section) + relevant ADRs / glossary terms (the ADR file, or the term's topic file - found through `vocab`'s indexes) - reference, don't restate.

## Definition of done
- [ ] <observable outcome the slice must show>
- [ ] the repo's static checks pass (omit this box entirely if it has none)
- [ ] full test suite passes
- [ ] tests at story N's seam: <interface> (or: no tests - per spec)

## Blocked by
NNN, NNN  (or: nothing)
```

**Story N** is the spec's Scope line the slice delivers - quoted in full in every ticket that cites it (each is read alone), so a later renumbering can't point it at the wrong one; spec story numbers are the one number a ticket may cite. Its seam goes in the tests box, so `tdd` and `ship` never guess; a slice serving two stories names both, one tests box per seam. Its "done when" seeds the boxes for the part this slice delivers - a story split across slices gets its full "done when" only on its last slice. A spike or chore names the story it serves, or says it's a chore; its tests box reads "no tests - spike" or "chore".

The `NNN` in **Blocked by** are draft indexes. A draft index appears **only** in **Blocked by**, as bare digits - never with `@` or `#`. The heading's `NNN` is the draft's own index and isn't published: the issue title is `<title>`, and the body starts at `## Goal`.
A slice's prose never refers to another slice by index and never names one that isn't its blocker: describe the behavior instead.

The definition of done is where the execution discipline lives - observable, not a to-do list.
**Every box has to be tickable by someone who didn't write it.** While drafting, name to yourself the command that proves each box or the thing you'd look at; if you can't, the box is prose and doesn't belong.
Two shapes pass that test at a glance and fail it in the hand, with different fixes:

- **Pinned to a state the code can't reach** - rows from before this change, in a store that resets on restart: nothing to run against, so the agent invents a way or ticks it on faith. Rewrite it around a state that exists, or drop it; there's nothing upstream to send.
- **Smuggling an unmade decision** - worse, because it reads as settled: "the new path stays compatible with the old" names no behavior, so two agents build opposite things, both tick it honestly, and the disagreement surfaces after the merge. Not a wording problem - the decision belongs in the spec, and the box waits for it.

Write the ticket as flowing lines - one line per paragraph, not hard-wrapped - and **behavioral, not procedural**: contracts (types, signatures, config shapes) and observable outcomes, never file paths or line numbers - a ticket pinned to "line 42 of x.ts" is dead on arrival.

A contract clearest **as code** - a type shape, schema, signature or state machine - goes inline, trimmed to the decision (the *what*, not the *how*); the spec already carries it -> reference it, inline only what this slice adds.
**A snippet reads as authoritative, so trimming it is where it turns into a lie** - it gets implemented verbatim. Run it against the cases the slice will see, especially wrong-typed and empty ones, then against the definition of done: if they disagree on the same input, the agent picks, maybe not your way. Reconcile before publishing - fix the snippet where the slice owns the call, send it back to the spec where it doesn't.

## Before publishing

Check coverage both ways: every story in the spec's Scope lands in at least one slice, and every slice traces to a story or is a named spike/chore. A story with no slice is a gap; a slice with no story is scope the spec never asked for.
Check for **shared-point contention** across slices with no blocker between them: several slices adding entries to the same shared list, registry, enum or switch -> weigh a small enabling chore upfront (the extensible seam, or per-item files) or a `Blocked by` edge to serialize them, against letting them collide in parallel.
Show the slice list - granularity, blocking edges, the story -> slices mapping, and what each slice's blast radius added beyond the spec - and adjust from the reply; never publish off a first guess. A re-cut re-runs the blast-radius check on the slices it changed.
A closed-choice UI only when you're genuinely torn between two concrete cuts (e.g. 3 slices vs 5); otherwise show the draft in prose and wait.

**Unattended** - the epic has a triage comment with route `needs-shaping` and an **Envelope**: run every check above, then publish without showing the draft; slicing is inside the envelope. A slice that needs a call outside it -> comment it on the epic as **Stopped in to-tickets**, publish nothing, stop.

## Publish the slices

Read the epic's milestone **before creating anything** (`gh issue view <epic> --json milestone`) and carry it onto every slice; none -> nothing to carry, nothing to ask. Labels don't inherit: each slice gets only `solve:ticket` + `solve:refined`, **blocked or not** - `refined` means the definition is complete, not that it's unblocked; blocking lives in the `blocked-by` edges.

Publish each slice as a sub-issue in **topological order** (blocker before blocked), so its blockers already exist: before creating it, rewrite each draft index on its `Blocked by` line - and only that line - to the blocker's real `#<issue number>`, alongside the native `--blocked-by` edge. Then wrap in backticks any other `@word` or `#digits` outside code, as `file-issue` does.
The operation is `docs/agents/solve.md` -> **Tracker operations** -> *publish a slice*, run per slice. **No such file** -> the repo never ran `setup`: infer `owner/repo` from the git remote and use `setup/REFERENCE.md`'s **Tracker operations** -> *publish a slice*; say so once and carry on - don't stop, and don't write a config file.
Throttle the loop - creating issues too fast trips rate limiting.


## Hand off the epic

The last step, in this same tree and session: publish the design artifacts from this working tree so they are available from a fresh clone. No confirmation gate on the happy path - they were approved at `to-spec` and above; only a deviation (below) stops and waits.

1. **Find the artifacts** with the classification in `ship`'s *Clean the tree, cut the epic branch* - its *epic-level design artifacts* case; reference it, don't restate or invent another. The repo's own config is that section's other case: it stays loose. Note the branch you are on.
2. **Resolve `<feature>` once**: slugify this epic issue's title exactly as `ship`'s *Build it* does. `<epic-branch>` is the exact name `docs/agents/solve.md` -> **Branching** gives for it - never a pattern match over the remote's branches (another epic's branch must not read as this one's). Never re-slugify.
3. **Cut the branch** with **start the epic branch** from `docs/agents/solve.md` -> **Branching** (no such file -> `setup/REFERENCE.md`'s **Branching operations**, same one-line note). The artifacts ride across the switch.
4. **Commit by path**: `git add -- <artifact paths>`, then `git commit -m "<feature>: design artifacts" -- <artifact paths>` - nothing else loose comes along; it's the branch's first commit. Then `git push`.
5. **Verify the push**: `git ls-remote origin <epic-branch>` returns the commit you just made (`git rev-parse HEAD`). Until it does, nothing below happens.
6. **Switch back** to the branch you started on - the epic branch is never left checked out (`ship` checks it out when it drains), and the artifacts are no longer loose in the tree.
7. **Mark it ready**: if the epic issue is still open, `gh issue edit <epic> --add-label solve:ready` (harmless to repeat). A missing label is reported with a pointer to `/solve:setup` - never created here; the branch is already pushed.

Re-running is safe; each case is decided before touching anything:

- **Branch absent** -> steps 3-7.
- **Branch present with the artifacts** (every artifact already on it unchanged, or none loose and it carries artifact paths beyond `origin/<base>`) -> no commit; go to step 7.
- **Branch present with no commits of its own** (its tip is `origin/<base>`'s tip or an ancestor) **and the artifacts still loose** (an earlier run died between steps 3 and 4) -> switch to it if the tree isn't on it, and continue at step 4. If the tree already is on it, the branch you started on is `<base>` (the dead run's starting branch is unknowable), so step 6 returns there.
- **Branch present without them** (its tip is past `origin/<base>` and lacks the artifacts), or **the artifacts already on `origin/<base>`** -> stop, say which, change nothing, and wait. Never switch an existing branch with changes that don't belong there, and never skip silently.
- **No artifacts loose and no branch** -> nothing to hand off; say so and stop.

## Next step

`ship` - take each startable ticket to done: claim it, build it, close the loop.
