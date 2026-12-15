# Risk baseline

Failure prompts for the **Risk axis**: what breaks, what disappears, what fails when nobody is watching. Match mechanisms to the repository.

## Axis procedure

1. Account for every removal and trace its replacement. Verified lost functionality is a Blocker. With incomplete context, report the limitation or a `probable` finding naming the confirming evidence.
2. Trace external consumers - API shape, config, CLI, file format, schema, declared inputs/outputs. A breaking contract needs a migration path.
3. Apply Correctness and Operability where the change is executable or operational; Change safety to every diff.
4. Behaviour changed -> verification should change. For each new test, name a production line whose breakage makes it fail; "none", or only the mock, means it proves nothing.
5. Run the security trigger even when everything else is clean.

## A - Correctness - wrong result or crash?

- **Unvalidated boundary** - request, event, env or third-party data reaches logic unparsed; a cast is not validation.
- **Swallowed error** - discarded, only logged when execution can't continue, hidden by a fallback, or detached from async flow.
- **Partial failure** - step 2 of 3 leaves half-written state that isn't even detectable.
- **Non-idempotent handler** - webhook, consumer, cron or request assumes exactly-once delivery.
- **Check-then-act** - concurrent callers both pass a read before writing.
- **Dangerous default** - existing callers silently opt into the risky path.
- **Time and money** - implicit timezone, textual dates, floating-point currency.
- **Weak randomness** - a general RNG for tokens, IDs, nonces or other security-adjacent values.

## B - Operability - can on-call diagnose and stop it?

- **Unbounded work** - unlimited query, input-sized loop, fetch-all-then-filter, N+1, uncapped fan-out.
- **Untimed external call** - no timeout, or unbounded retries.
- **Silent critical path** - an auth, payment or money decision with no log or metric (correlated, no PII).
- **Irreversible step** - destructive migration, backfill or delete with no stop or rollback, and no stated reason none is possible.
- **Deploy-order coupling** - code, migration, config or services must ship in lockstep, with no stated ordering and no tolerance of both states.
- **Config as code** - an incident-sensitive URL, credential, threshold or log level needs a deploy to change.

## C - Change safety - finished and still truthful?

- **Half-applied rename** - old name left in dynamic callers, strings, tests, docs, generated code.
- **Copy-paste divergence** - near-identical hunks that differ by accident.
- **Lying comment or doc** - still describes the old behaviour.
- **Test that can't fail** - trivial assertion, self-fulfilling mock, or an internal call-count test that passes without the behaviour.
- **Orphaned addition** - new export, parameter, function or config with no consumer.
- **Leftovers** - debug output, focused/skipped test, commented-out code, ownerless TODO.
- **New dependency** - broad, unmaintained, incompatible or unnecessary for a small utility.
- **Snuck-in change** - unrelated bump, formatting sweep, refactor, "while here" fix.

## Security trigger

Scrutinize anything touching authentication, authorization, permissions, payments, tokens, secrets, PII or external input: validation at the boundary, least privilege, allowlists, secure randomness, no sensitive data in logs or diffs. An exposed secret is a Blocker.
