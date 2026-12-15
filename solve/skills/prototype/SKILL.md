---
name: prototype
description: Build a throwaway thing to settle a design question that talk can't answer - "does this state model feel right?", "how should this read?". Usually code, but a mockup, a one-page draft or a spreadsheet if the question isn't about software. Feeds sharpen; the output is a decision, not the thing. Disposable from day one.
---

# prototype - a throwaway thing to settle a design question

Reach for this when `sharpen` - or `follow:pushback` on its own - hits a design question talk can't settle.
Build the smallest thing that answers it, then throw it away.

## Name the question first

Write the one question first thing in the prototype, where whoever opens it sees it.
Running unattended and the question is unclear -> take the reading the surrounding brief, ticket or code implies, and state that assumption next to the question.

## Build whatever answers it fastest

- **Code** when the question is about software:
  - *logic or a state model* - something you drive one action at a time, showing the full state after each; include the awkward cases (the edge, the move that should be illegal).
  - *how a screen reads* - 2-5 variants that differ in what the question is about - by default structure (layout, hierarchy, main action), not cosmetics.
  - anything else - a small script.
- **Not code** - a diagram, a mockup, a one-page draft, a spreadsheet, a storyboard - when it isn't (does this flow make sense? does the pitch hold up?).

## Make it viewable

A prototype nobody looks at settles nothing.

- **One entry point** - variants together on one page, switchable or side by side, not loose files.
- **Opens straight from disk** when it can; a server only when the question needs one - whatever's already on hand, killed once it's answered.
- **Open it yourself** when you can, and end on the exact path or URL - not "check the temp folder."

## Throwaway from day one

- **`$TMPDIR` by default, never the repo** - same as any scratch in this set.
- **Exception:** it needs the repo's own build or dependencies, or the real screen around it to be judged fairly - a throwaway branch instead, never merged; once the question is answered, keep it as a reference or delete it - decide with the person.
- Just enough for ONE question: no tests, no persistence; anything with side effects outside the prototype is faked. Resist scope creep.

## The output is a decision, not the thing

The question, its answer, any assumption it rests on, and the surprises on the way ("that shouldn't be possible") go back to whoever asked: into `sharpen`'s brief, or an ADR via `vocab` if it passes `vocab`'s ADR test.
Prototype code is never promoted.
