---
name: pre-check
description: Optional gate on a written spec or ticket before it advances - confirms it still applies to today's codebase (not done, moot or a duplicate) and does the prep - labels, milestone, handoff notes. Checks the fundamentals only if it never went through sharpen. Run it when time passed or it came from outside; skip it when you just sharpened and are building now.
---

# pre-check - optional freshness + prep gate

Run it on something already written - a spec (the epic) or a ticket (a slice) - when there's distance between the thinking and the building: it **sat a while** (the code moved under it) or it **came from outside** (someone else's issue, a handed-down ticket). Just sharpened and building now -> skip it. `pre-check` never writes code.

## 1. Freshness - does it still apply today?

- Search the code and the tracker: already done, partly done, moot, or a duplicate?
- Came through `sharpen` -> the fundamentals hold (`sharpen` settled them); don't re-question them - check only what `sharpen` couldn't. Never went through `sharpen` -> check the fundamentals too: nobody else did.

## 2. Operational prep

- Set the right labels and the milestone - after discovering what the repo actually has (`gh label list`; milestones with their due dates via `gh api`); never invent a name. The milestone is a person's call: nobody to answer -> leave it unset and say so.
- Leave what the next step needs on the issue: context, links, the definition of done.

## If it doesn't hold, report it and stop

Don't wave it through:
- **Already done, moot, or a duplicate** -> say so; nothing to advance.
- **Still needed, but partly done or its assumptions moved** -> back to `to-spec` (a ticket) or `sharpen` (a spec), to re-derive it against the code as it is now.
- **Fundamentals never validated and don't hold** (it skipped `sharpen`) -> back to `sharpen`, naming what's missing.

## Ready to advance

- A **spec** (the epic) -> on to `to-tickets`, labelled `solve:epic` (add it to a handed-down spec). Never `solve:refined` on an epic: that label marks a refined slice.
- A **ticket** (a slice) -> on to `ship`; make sure it carries `solve:ticket` + `solve:refined` - `to-tickets` sets both; add them only to a handed-down ticket that arrived without them.
