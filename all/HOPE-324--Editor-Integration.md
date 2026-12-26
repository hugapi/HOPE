# HOPE 324 -- Editor Integration

| | |
| --- | --- |
| HOPE: | 324 |
| Title: | Editor Integration |
| Author(s): | Timothy Crosley <timothy.crosley@gmail.com> |
| Status: | Accepted |
| Type: | Standards Track |
| Created: | 24-Dec-2026 |
| Updated: | 26-Dec-2026 |

Part of the [Hug 3.0.0 roadmap](HOPE-300--Hug-3-Roadmap.md). Examples describe the intended interface.

## An editor should explain the same thing as the terminal

Expose [diagnostics](HOPE-318--Application-Diagnostics.md) and
[inspection](HOPE-306--Local-Tools.md) to editors through their structured
output first. Reuse the Rust resolver, checks and location information.
Support navigation to a binding, hover text for a generated field and
suggestions for valid reset targets. Show when information is inferred.

For `greeting(name)`, show the missing annotation and explain the
[named raw-text launch](HOPE-331--Progressive-Complexity.md). A hover
must not declare `str`, add an annotation or register a route. Change
the unsaved signature to `greeting(name: int)` and verify the control
description follows the explicit type. Undo restores the original facts.

Navigate separately to a concrete example and to the declaration of a
[general rule](HOPE-332--First-Class-Invariants.md). Show where the rule
is enforced and where coverage is unknown. If a field rename invalidates
either, point to the stale reference. Tighten a shared minimum and show
the affected zero example and every binding that uses the rule. Keep
the zero expectation intact for review. Never regenerate an
expected answer, run a rule, generate cases or shrink a failure on edit,
hover or save. Test these operations with import and invocation markers.

Accept unsaved text as a versioned overlay on a project root. Never write
it to disk for inspection. Drop responses for older versions, invalidate
affected references and fall back to a full scan when dependencies are
uncertain. No automatic project imports, live calls, credential display
or environment installation. Require deliberate approval for suggested
edits. Never automatically widen access or remove a leading underscore.

Test a rename, a broken declaration, a non-ASCII location, an unsaved edit
and a stale result arriving after a correction. Compare IDs, locations and
fixes with the CLI on identical source. Evaluate a language server only
after measuring latency and demand. Keep the same experience available
without installing any editor extension.
