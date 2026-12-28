# HOPE 332 -- First-Class Invariants

| | |
| --- | --- |
| HOPE: | 332 |
| Title: | First-Class Invariants |
| Author(s): | Timothy Crosley |
| Status: | Accepted |
| Type: | Standards Track |
| Created: | 26-Dec-2026 |
| Updated: | 28-Dec-2026 |

## One rule across many cases

An example says that ten units shipped domestically cost 12.5. An
invariant says that every accepted weight is finite and nonnegative.
Neither statement implies the other. Both belong beside the application
decision they explain. A developer can start with either, following
[Progressive Complexity](HOPE-331--Progressive-Complexity.md).

This foundation specifies meaning and evidence. The Python spelling,
predicate language, generators and any proof tooling remain open.
Ordinary Python checks remain valid. An existing conditional inside a
function cannot automatically become a precondition before invocation.

## Declare once, inspect everywhere

A rule can apply to one field, several values together, an operation, its
result or a transition between states. Bind a reusable rule to a specific
scope explicitly. Keep one identity and declaration location through
[the function description](HOPE-304--Function-Description.md). Record
the values it needs, phase, applicable operations, safe explanation,
enforcement owner and representation limits. Changes to a shared rule
must identify all affected bindings, examples, defaults and interfaces.
Conflicting declarations require a diagnostic at their sources.

For each binding show what direct Python, CLI, HTTP, native and web
actually check. Separate enforced rules from hints, unsupported checks
and unknown coverage. A schema may express a minimum yet omit a
relationship. Document that gap. A control can guide input, while the
authoritative runtime must check the complete applicable rule even for a
handcrafted request. Refuse an operation whose required enforcement is
unavailable. A type suggestion, placeholder, observed result or passing
example never creates a rule, grants access or expands public output.

Inspection, docs, studio and previews read safe declarations without
imports. Keep custom predicates opaque. Never call them, resolve defaults
by execution or run handlers to predict validity. A trusted runtime can
evaluate an explicitly bound predicate with authorized inputs. Distinguish
predicate failure to run from a checked violation. Redact protected details
from errors, schema, logs, public diffs and examples. Preserve exact
source review for authorized local editors. A predicate may have effects.
A purity label alone authorizes no extra calls for live feedback,
test generation or retries.

## When to check

| Phase | Example | Consequence |
| --- | --- | --- |
| Input after conversion and default binding | Finite weight at least zero | Reject before calling the handler. Preserve correctable public input. |
| Relationship or precondition | Start precedes end, revision still current | Report the relevant fields or conflict. Check access before revealing protected state. |
| Output | Quote is finite and nonnegative | Report an implementation failure. Withhold invalid output and success events. |
| State transition | Correction keeps the entry ID | Check against current authorized state inside the write transaction before commit. Abort on failure. |

Direct Python calls retain ordinary semantics unless the author explicitly
chooses enforcement there. Report whether a check lives inside Python,
at a hug boundary or in the store. Never depend on removable Python
assertions for required enforcement. Keep authorization independent.
Do not hold out a postcondition as rollback for an external effect. If
an effect already happened or its outcome is unknown, say so safely and
never retry the write automatically. A failed refresh after commit is a
reader failure.

## Acceptance exercises

1. Bind the weight rule once to the shipping function. Inspect it without
   running Python. Submit zero, ten and ten international through every
   authorized adapter. Expect 0, 12.5 and 45 respectively, once each.
   Reject negative one, nonfinite values and malformed input with zero
   handler calls. Distinguish conversion from domain rejection. A deliberately
   broken implementation returning a negative quote should fail **after**
   one invocation under the output guarantee. Compare with the direct
   Python function and document any difference in enforcement.
2. Tighten the minimum to exclude zero. Show the affected zero example
   and changed public contract before applying the edit. Preserve its
   original expectation for review. Restore the rule and rerun. A handler
   expected to raise in [an example](HOPE-327--First-Class-Examples.md)
   cannot pass that test through a pre-invocation rejection.
3. In a disposable log create two fictional entries, correct one note and
   reopen. Verify the same IDs, timestamps and count, the corrected note,
   and an untouched second row. Have a second client attempt a
   correction using the revision it read before the first save. Require a
   conditional write or a check in the same transaction to prevent a race.
   Reject that stale correction and separately inject a
   failing state check before commit. Neither may change stored data.
   Then simulate a successful correction followed by a failed refresh.
   Verify one committed change survives reopening.

## Evidence and counterexamples

Begin with explicit boundary cases. Offer generated inputs or sequences
only by opt-in under [HOPE 320](HOPE-320--Cross-Interface-Testing.md).
Review the adapter, authority, disposable resources, reset, budget and
effects before execution. Reset before each candidate, including every
attempt to shorten a failing sequence. Stop on failed isolation or reset.
Do not replay external effects. Retain no personal records or credentials.

Show the smallest safe reproducer found, its rule and whether it was
actually replayed. Offer an independently reviewed expected outcome and
an explicit diff before saving a regression. Never copy a failing result
as the expectation. Report checked cases, skipped obligations and unknowns
separately. Passing sampled cases establishes no proof. Any future proof
claim must state assumptions, scope and unchecked boundaries.

## Workshop acceptance

Preview the condition that an alarm needs a positive duration and a
finished job needs a note. Resubmit malformed data directly to bypass the
control. Check the rule before a write. Try a correction based on a stale
revision and verify an unchanged database. Exercise a transaction spanning
a project and its first task, including a failing second insertion.

A result guarantee receives only the approved inputs and a separate public
result projection. On failure withhold the result and explain that changes
may already have committed. Test a saved row followed by a broken receipt
and a failing dependent reader. Neither authorizes another write. Keep a
direct Python call ordinary unless the author explicitly opts into checks.

## [Portable Persistence and Synchronization](HOPE-334--Portable-Persistence-and-Synchronization.md)

Test lost acknowledgements and stale concurrent corrections across providers. A failed condition must leave unrelated rows and revisions unchanged.

## [First-Class Data Modeling and Relationships](HOPE-335--First-Class-Data-Modeling-and-Relationships.md)

Treat link validity, uniqueness and archive transitions as authoritative commit rules.

## Unique text at commit

```python
@dataclass
class Activity:
    name: Annotated[str, hug.Unique()]
```

A reusable alias such as `ActivityName = Annotated[str, hug.Unique(case_sensitive=False)]`
carries the same declaration. Construction, assignment and ordinary function
calls remain Python. Discovery describes the declaration without executing it.
A text control or schema cannot establish availability. Only a successful
write to a participating store reserves a key.

Use exact Unicode code points by default. With case_sensitive=False, normalize
to NFC, apply Unicode casefold and normalize to NFC again. Preserve the original
text, whitespace and spelling. Empty text counts. Absent values (None on an
optional field) do not reserve a key. Pin the comparison algorithm and Unicode
version for folded schemas. Changing equality requires migration review.

Scope each field independently to its collection and, in synchronized storage,
its authorized household. A self-update excludes only its own identity after
the revision check. A committed rename releases the old value. Archive keeps
the reservation. Only an explicitly supported final deletion could release it
after the relationship and replay policies allow that deletion. A tombstone
retains the reservation. Never recycle record IDs.

Check the proposed value against committed peers atomically with the write,
including direct adds, updates and synchronization. Revalidate on conditional
write retry. An availability hint does not reserve a key. Check authorization
before reporting a collision. Address only the submitted field with a safe
correction. Reveal no matching row, owner, value or count. Preserve drafts and
avoid automatic retries with altered data. See [storage](HOPE-312--Application-Storage.md)
and [sync](HOPE-334--Portable-Persistence-and-Synchronization.md).

## [First-Class Terminal Applications](HOPE-336--First-Class-Terminal-Applications.md)

The terminal shows hints and field errors while authoritative validation remains at the shared boundary. Preserve rejected drafts without replaying effects.
