# Standards baseline

Design prompts for the **Standards axis**. Repository conventions override this baseline. A smell is a judgement call, never a violation by name alone: cite the changed hunk and its concrete maintenance cost. A "unit" is a function, section, template, rule, schema - whatever the change is made of.

## Any change

- **Speculative Generality** - abstraction, hook, option or parameter nobody needs, often with one caller or implementer.
- **Dead Code** - unreachable branch, unused export, unread config, unreferenced section.
- **Duplicated Code** - the same shape in several changed hunks. Three occurrences justify arguing; two often don't.
- **Mysterious Name** - the name hides purpose; if no honest name fits, the design is murky.
- **Long Parameter List** - especially adjacent values of the same type.
- **Divergent Change** - one file changes for unrelated reasons.
- **Shotgun Surgery** - one behaviour needs scattered edits across many files.
- **Middle Man** - a layer that mostly forwards, adding no policy.
- **Global / Mutable State** - writes broadly reachable or far from creation; in-place mutation that surprises holders. Concurrency impact belongs to Risk.

## Code with types or objects

- **Feature Envy**, **Data Clumps**, **Primitive Obsession** (a primitive hiding a domain concept and its invariants), **Message Chains**, **Refused Bequest**.
- **Repeated Switches** - repeated branching on the same type. One exhaustive switch is fine.
