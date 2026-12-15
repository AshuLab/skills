# Spec baseline

For the **Spec axis**. The independent intent is authoritative; this is a tracing method, not a source of requirements.

## Axis procedure

1. Extract the explicit requirements from the intent, keeping compound ones separate. Implementation details, guesses or a nicer alternative are not requirements.
2. Trace each requirement to the code, config, migration or docs that fulfil it, then to a test or check that would fail if it were absent or wrong.
3. Report a requirement with no implementation, a partial one, different semantics, or no meaningful evidence for a changed behaviour. Quote it and name the missing or wrong trace.
4. Check every substantive changed unit against the intent. One that fulfils no requirement is unrequested scope unless it's necessary plumbing - state the necessity chain before reporting it.
5. For a bug fix, name the failure class. A fix and test covering only the reported values are incomplete when a nearby input, state, timing or consumer follows the same failing rule.

## Ambiguity

Record the interpretation that decides the review and what would confirm it. Never pick a product behaviour silently or make a finding out of the ambiguity alone.
