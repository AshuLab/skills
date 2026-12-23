# Tickets

**Design artifacts** - the files `sharpen`, `to-spec` and `vocab` leave for an epic: the spec in `docs/specs/`, ADRs in `docs/adr/`, glossary edits. They belong to the epic, so they live on the epic branch as its first commit, never on the base branch.
_Avoid_: "hand-off artifacts", "spec files".

**Hand-off** - the last step of `to-tickets`. Commit the design artifacts as the first commit on the epic branch, verify the push, and set `solve:ready` on the open issue.
_Avoid_: "publish step", "epic sync".

**Ready** - the `solve:ready` label on an issue whose tickets are published and whose design artifacts are verified on the remote.
_Avoid_: "epic refined", "epic startable".

**Draft index** - the `NNN` a `to-tickets` draft uses to point at a slice before it has a real issue number. It appears only in a slice's `Blocked by`, as bare digits (never with `@` or `#`), and is swapped for the blocker's `#<issue>` handle at publish. Prose never refers to a slice by index.
_Avoid_: "placeholder", "marker", "draft reference".
