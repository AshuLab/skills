---
name: research
description: Investigate a question against primary sources and save the findings as a markdown file in the repo. Runs in a background subagent when the harness supports it so you keep working. Primary sources only - official docs, source code, specs, first-party APIs. Feeds sharpen; it informs the thinking, it doesn't replace it.
---

# research - investigate against primary sources, in the background

Delegate the reading to a background subagent when the harness supports it, and keep working; it comes back with a markdown file, not a chat answer.

## Primary sources only

Official docs, source code, specs, first-party API references - read directly, with the web access the harness gives.
Not blog posts, not memory, not a summary of a summary.
A claim you can't trace to a primary source stays out; a source you can't reach (no web access, paywalled) is named as a gap, never filled from memory.

## The output

Save to `docs/research/<topic>.md`, one file per topic - look in `docs/research/` first. A new question on a topic that has a file is a new section there; older claims it touches are re-checked, not left contradicting the new ones.

- Each question first, then its answer, then the evidence.
- Every claim cites its source inline, with what was read - version, tag or commit, or the date for a live page.
- Flag what's uncertain or contradictory rather than smoothing it over.
- Flowing prose - one line per paragraph, not hard-wrapped to a fixed width.

Hand back the path, the answer in a line, and the gaps.

## Where it goes

Feeds the questioning - `sharpen`, or `follow:pushback` on its own: read the findings, then grill the idea against them.
Either one can dispatch this mid-flight and keep asking whatever doesn't depend on the answer.
The findings inform the decision; they don't make it.
