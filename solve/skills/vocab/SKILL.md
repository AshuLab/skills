---
name: vocab
description: Build and refine the project's domain vocabulary - a glossary of terms and architecture decision records (ADRs). Use it when you want to pin down vague or overloaded terminology, or record a hard-to-reverse decision. Other skills in the solve skill set invoke it as the shared vocabulary layer.
---

# vocab - shared domain vocabulary

Two artifacts - the glossary and the ADRs, each with an index - nothing else.

## The artifacts

Both are sorted by **topic** - a short kebab-case area of the domain (`ship`, `tracker`, `review`), one taxonomy for both.

```
docs/glossary.md              <- index: one line per topic, listing its terms
docs/glossary/<topic>.md      <- the entries for that topic
docs/adr/README.md            <- index: ADRs grouped by topic, one line each
docs/adr/<topic>/NNNN-title.md
```

**Glossary entry** - `**Term** - what it means here, in a line or two`, then an `_Avoid_:` line naming the synonyms this term replaces. A topic file starts with `# <Topic>`.

**ADR** - one per decision, numbered, kebab-case title. The number is global across topics - "ADR 0007" names one file, and `superseded by [NNNN]` never needs a topic; the next one is the highest in the index plus one.

Read an index first, then open only the topic file or ADR that bears on the question - never the whole tree.

## Choosing the topic

1. List the topic folders that exist (`docs/glossary/` and `docs/adr/` together) and **reuse the one that fits**.
2. Create one only when none fits: an area of the domain, not a feature or a ticket, short. It's born with its first entry - never an empty folder, never "just in case".
3. A term lives in the one topic that owns it; others reference it, never copy it.

A topic gone thin or overlapping a neighbor gets merged into it (`git mv`, then fix the index and every reference to a moved path).

## Keeping the indexes

An entry or ADR isn't done until its index line is:

- `docs/glossary.md` - per topic, one line: `**<topic>** ([glossary/<topic>.md](glossary/<topic>.md)): Term, Term, ...`.
- `docs/adr/README.md` - per topic a `##` heading, then one line per ADR: `- [NNNN](<topic>/NNNN-title.md) - title (status) - the decision in a phrase`.

First time in a repo that predates topics (glossary entries inline, ADRs flat in `docs/adr/`): sort the glossary into topic files and build both indexes; existing ADRs stay where they are, indexed under their topic with their real path. Moving one is optional, and then every reference to its old path moves with it.

## Working the glossary

- **Look before adding** - find the term, or its `_Avoid_` words, in the index first; the same concept gets its entry edited, never a second one.
- **Grow it by friction, not upfront** - add a term the moment a real ambiguity bites (a clash in the questioning, the code naming something the domain never did), never in a preemptive sweep.
- **Vague or overloaded words** - pin down what "order" means here (a vague entry is worse than none); "user" meaning three things gets three precise terms, with "user" under their `_Avoid_`.
- **Domain only, not code** - "idempotency" can go in; "UserRepository" can't.
- **Prune** - a term whose concept is gone from the code and the domain is deleted, index line included.
- **Cross-check against the code** - when the user states how something works, check the code; if it disagrees, surface it on the spot ("the code cancels the whole Order, but you just said partial cancellation is possible - which is it?") and let them resolve it; never silently pick a side.

## When to create an ADR

Only when **all three** hold: **hard to reverse** (undoing it is expensive), **surprising without context** (a reader won't get why), and **a real trade-off** (there were legitimate alternatives). Miss one, no ADR.
"We use TypeScript" isn't one; "event sourcing over CRUD, for an immutable audit trail, accepting projection complexity" is.

## ADR format

```markdown
# NNNN - <short title>

- Status: proposed | accepted | rejected | superseded by [NNNN]
- Date: YYYY-MM-DD

## Context
The problem and the forces at play.

## Decision
What we chose, present tense, active voice: "We use X".

## Alternatives considered
What we discarded and why - the part that pays off a year later.

## Consequences
The trade-offs accepted, good and bad.
```

`accepted` means a person agreed to the decision; an agent recording one nobody has agreed to yet writes `proposed`, and it flips - in the file and the index - to `accepted` once a person agrees, or to `rejected`, with the reason added, if they turn it down - it stays, as the record of a road not taken.
An ADR is never deleted - the history is the point. A changed decision gets a new ADR; the old one's status becomes `superseded by [NNNN]`, in the file and the index, and it stays where it is.
Write ADRs as flowing prose - one line per paragraph, not hard-wrapped.

Never duplicate an entry - reference it.
