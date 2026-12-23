---
name: sharpen
description: Take a raw idea to a written brief - reality-check that it isn't already built or specced, capture the thinking as glossary entries and ADRs, and write a brief that to-spec consumes. The entry point of the idea->shipped flow. Starts from a line of text, a conversation, or an existing artifact - a GitHub issue, a doc, a URL. A raw idea gets stress-tested first by follow:pushback, which sharpen invokes before it writes anything.
---

# sharpen - take a raw idea to a written brief

The entry point of the flow; its output is a **brief** on disk that `to-spec` picks up.
The grilling belongs to `follow:pushback` - `sharpen` invokes it when the idea is raw and builds the brief from what survives; it doesn't reimplement the questioning.
`sharpen` owns the rest: checking the idea isn't already built, keeping the trail as the thinking settles, and leaving the brief.

## Starting point

A line of text, the conversation you're in, or an existing artifact - a GitHub issue, a local file, a URL.
Read it in full before you write anything.

**An artifact is raw material, not settled fact** - written down, filed by someone senior, sitting there for three months.
It's an opening statement: usually a solution in disguise, often still vague.
The better it's written, the bigger the trap: a filled-out issue hands you a to-do list - ACs, subtasks, its own open questions - and working that list feels like progress while being the fullest surrender to its framing.
Those questions are branches; ask whether the root holds before you close any of them.

## Reality check first

A 30-second gate, not an analysis: does this already exist? Two searches, one answer -

- **the code** - is the feature already built, whole or in part?
- **the docs** - specs, ADRs, notes (including this flow's own `docs/specs/`, `docs/adr/`, `docs/glossary.md` and `docs/research/`): is the idea already written down, decided, or specced? Read `vocab`'s indexes first and open only the topic or ADR that bears on it; `docs/research/` is by topic file name.

Already there -> stop. Don't sharpen a solved problem; the real issue is discoverability, or a gap in the existing thing (sharpen *that*).
Not there -> continue. A GitHub issue gets **claimed now** - `gh issue edit <n> --add-assignee @me`, plus `--remove-label solve:raw` if it carries it (it's no longer waiting) - so nobody picks up the same one. It becomes the brief's source (*Leave the brief*), which is what has `to-spec` mature it into the epic instead of opening a second one.

## Grill it first if it's raw, then keep the trail

**An idea that arrived raw - a fuzzy problem, or a solution in disguise - gets grilled before anything is written.** No brief off an ungrilled idea: a thin brief is worse than none, and `to-spec` inherits every gap it leaves.

- **`follow:pushback` is available** -> invoke it with the idea and your context, let it work the frontier to empty, and take what survives as your material. This is the path.
- **It isn't** (no `follow` plugin, standalone Codex skill missing) -> walk it inline: the root first - what actually hurts, for whom, how you'd know it's fixed - then the frontier one round at a time, each question in prose with your lean, pruning before expanding. Stop when nothing answerable is left, not after enough turns.

The only skip: it already came through a grilling - a `follow:pushback` run, or a back-and-forth in this session that genuinely settled the root, the scope and the risky assumptions. A well-written issue is **not** that - grill it.

Two things are `sharpen`'s throughout:

**The root is this feature's problem** - what actually hurts and for whom, never the solution it came dressed as.
The Direction is what the pruning left: the smallest change that resolves that problem.

**The trail is part of the job, not a bonus.**
As the thinking settles: every clarified term -> the **glossary**; every decision that meets `vocab`'s three-part test (hard to reverse, surprising, a real trade-off) -> an **ADR**; both filed under a topic and indexed (`docs/glossary/<topic>.md`, `docs/adr/<topic>/NNNN-title.md`). Most calls don't - don't ADR every one.
The formats are `vocab`'s - topic choice, indexes, entry shape, the `_Avoid_` line, the ADR's four sections - so open it rather than improvising; a trail in invented paths and shapes is one nobody finds later.
The brief is a summary; the glossary and the ADRs are the record, so letting this slide loses the part that outlives the session.

## When you stop

When the problem is clear, the scope has an edge, risky assumptions are named, hard decisions are recorded - **and it's on disk**.
The questions running out isn't `sharpen` being done; the brief is.

**Never settle a call that's the user's by writing the brief around it.**
If your read overturns the framing they arrived with, put it to them in prose and wait.
Neither a missing choice UI nor nobody there to answer is permission to decide alone - wait. Only exception: *Unattended*, below.

**Open questions** are only what the conversation couldn't settle - the few that genuinely need `research` or a `prototype`.
If one more question would settle it, settle it now; a brief ending in a pile of open questions means the grilling stopped early.

**A call that's the user's is never an open question** - it's *Never settle a call that's the user's*, above, and the misfile that costs the most.
Open questions are what nobody knows yet and investigation would answer; a product call is something the user knows and you don't. Parking it in the list looks diligent while deferring the ask, and `to-spec` hands it straight back, because it sorts them before answering - a round trip, not an answer. Ask it now, in prose, and wait.

## Unattended

The issue has a triage comment with route `needs-shaping` and an **Envelope** -> nobody answers this run:

- Skip `follow:pushback`; answer each question yourself from that comment, the issue, the code and the docs.
- Inside the envelope -> settle it; note it in Direction as *Decided (envelope):* choice and why.
- Outside or unsure -> one issue comment, **Stopped in sharpen**: question, options, trade-off one line each, no lean on product calls. Stop.
- Never stop to confirm or show a draft inside it.

## Leave the brief

Write it to `docs/specs/<feature>.md` - flowing prose, one line per paragraph, not hard-wrapped - with `Status: sharpening` and the four sections you own: **Problem**, **Direction**, **Out of scope**, **Open questions** (full structure in `to-spec`'s `SPEC-FORMAT.md`).
From a GitHub issue -> `Source: owner/repo#NNN` under the title, so `to-spec` updates that issue instead of creating a new one.

**Direction is where the grilling shows or doesn't**: it carries what the pruning left *and what it cut* - the alternatives that were on the table and why they lost.
A Direction that restates the one the idea arrived with is the tell that nothing got grilled.

## Next step

`to-spec` - turn the brief into a PRD; no new interview, just synthesis.
