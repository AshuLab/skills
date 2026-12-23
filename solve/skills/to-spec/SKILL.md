---
name: to-spec
description: Turn the brief that sharpen left into a final PRD, and decide where each user story gets tested - the call that both to-tickets and tdd depend on. No new interview, just synthesis; if there's no brief yet, sharpen comes first. Publishes the PRD as the GitHub epic issue.
---

# to-spec - the brief becomes a PRD, with the seams decided

`sharpen` left a brief at `docs/specs/<feature>.md` (`Status: sharpening`).
**Transform** it into the final PRD in `SPEC-FORMAT.md` (next to this file) - no new interview, just synthesis.
No brief yet -> stop and run `sharpen` first.
A published spec sent back (`pre-check`, `to-tickets`) is revised in place under the same rules - back to `Status: sharpening` while a user's call is open.

## The user's calls first

**Sort the Open questions before answering any**; only some are yours. One the code settles, or the repo's existing choice settles -> yours: answer it into Decisions/Solution. One about what the product should do -> the user's: put it to them in prose and wait, as `sharpen` would; nobody there to answer is no license to pick. The tell is alternatives that differ in what a user gets rather than in what it costs to build - and being able to argue well for one is not evidence it was yours to pick.

Ask before you rewrite anything: the file stays a brief (`Status: sharpening`) until the user's calls are answered, each answer written into the section it settles. Nobody answers in this session -> comment the questions on the epic, or the `Source` issue (`docs/agents/solve.md`'s *comment on an existing issue*), or with neither hand them to whoever invoked you; publish nothing and stop. A later run resumes from the brief and that thread.

**Unattended** - the issue has a triage comment with route `needs-shaping` and an **Envelope**: a call or hole inside it is yours - close it into Decisions as *decided (envelope)* and publish. Outside or unsure -> comment it on the issue as **Stopped in to-spec** and stop, as above. Milestone and extra labels: leave unset.

## Consume the brief, don't stack sections next to it

- **Problem** and **Out of scope** stay as they are.
- **Direction folds into Solution** - write the detailed Solution and delete Direction; every alternative Direction cut, and why, moves to Decisions as a **Lost** list - all of them, not only the ones your answers just ruled out (add those too).
- **A hole surfaces mid-draft** - folding Direction exposes an assumption never settled, one `sharpen` didn't list -> don't invent a Decision to cover it: it's a user's call like the others - ask it as above, leaving the brief as it was (the draft isn't saved over it), or send it back to `sharpen` if it changes the framing.
- Add **Scope** - numbered stories, each with an observable "done when" and its seam (*testing seams*, below) - and **Decisions**.
- **A decision inlined as code gets built literally** - the risk, not the feature: rough prose gets checked against the code, an expression gets implemented as written. Before leaving a snippet in, run it against the inputs the story actually takes, especially wrong-typed and empty ones: a validation that holds for well-formed input and quietly passes everything else is the one that gets through.
- Keep only Open questions that are still genuinely open and nobody's call (investigation will answer them); flip `Status` to `spec`.

## The one thing to get right: testing seams

A **seam** is the interface callers use, where a test drives and observes behavior without modifying the module.
Per user story, propose where tests go from what the repo has: existing seams first, the broadest that still isolates the story - most behavior behind the smallest surface.
"This story ships without tests" is a valid, explicit choice, not a gap.
Record it on the story's line either way - `to-tickets` and `tdd` look it up there.

## Publish the epic

The PRD becomes the **epic issue**, in the repo `docs/agents/solve.md` declares (else the git remote's):

- brief has `Source: owner/repo#NNN` -> **update that issue**: its body, plus `solve:epic`, keeping its milestone and labels.
- no source -> create it, titled `<feature>`, labelled `solve:epic`, and record `Source: owner/repo#NNN` in the file so a re-run updates it.

The body drops what the issue has natively - the H1 (its title), `Status:` (the label), `Source:` (itself). The file on disk keeps them, and stays: `to-tickets` hands it off as a design artifact.
The file is the canonical PRD and the body is always published from it. Revising an epic already published: bring edits made on the issue since into the file first; if `to-tickets` already handed the spec off, the epic branch's copy is the canonical file - edit it there and push, as that hand-off does; the lanes read it from there.

The epic carries the feature's properties - offer what the repo has, never guess:

- **Milestone** - always discover first: `gh api repos/{o}/{r}/milestones --jq '.[] | {title, due_on}'`. Some exist -> offer **None** plus the few most relevant, soonest due first (choice UI if the harness has one, else prose; prose for a long list); none -> leave it unset, no question; a new name the person gives gets created. The person's call: nobody to answer -> leave it unset and say so.
- **Labels** - `solve:epic` always; the repo's other relevant labels (`gh label list`) offered the same way - a picker only if two or more apply, a single obvious one added silently; nobody to answer -> `solve:epic` and the obvious one only, say so.

Native basics only - no Projects v2, no custom fields.

## Next step

`to-tickets` - break the PRD into vertical slices.
