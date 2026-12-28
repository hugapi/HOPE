# HOPE 320 -- Cross-Interface Testing

| | |
| --- | --- |
| HOPE: | 320 |
| Title: | Cross-Interface Testing |
| Author(s): | Timothy Crosley <timothy.crosley@gmail.com> |
| Status: | Accepted |
| Type: | Standards Track |
| Created: | 24-Dec-2026 |
| Updated: | 28-Dec-2026 |

Part of the [Hug 3.0.0 roadmap](HOPE-300--Hug-3-Roadmap.md). Examples describe the intended interface.

## Renderer decision

[HOPE 330](HOPE-330--Flutter-Application-Rendering.md) selects Flutter for
desktop, mobile and browser applications and hug studio. Semantic HTML
remains first-class for websites, docs and progressive enhancement.

## Start with one answer

An ordinary Python assertion is enough to check a price. A developer who
wants to try a function needs no fixture, generator or test dependency.
Follow [Progressive Complexity](HOPE-331--Progressive-Complexity.md) when
the question changes from "Is the answer right?" to "Can a user get
that answer through this interface?"

`hug test calculate_shipping` runs explicitly authored doctests and
[example assertions](HOPE-327--First-Class-Examples.md). Input-only cases
are inert. A fixture can refer to an existing example and choose adapters
instead of copying its inputs. Keep its independent expectation. Reject
ambiguous conversion before execution. Keep malformed wire cases explicit.
Neither command discovery nor an ordinary example test generates inputs.

## Check one promise through selected adapters

`hug test calculate_shipping --interfaces` exercises only the adapters
selected by a disposable fixture. Python, CLI, HTTP, browser, native
desktop and documentation are independent choices. Before importing
trusted code, review which actions run, what they may change and how
disposable resources reset between adapters. Do not infer permission
from a return type, zero arguments or a discoverable route. Refuse missing
fixtures with an explanation. Never send generated requests to a live app.

The [native default](HOPE-326--Native-and-Web-Interfaces.md) applies to
interactive launches. Fixtures request each renderer independently. For
example, a case in `file.calculate_shipping.hug.json` can select both
forms with one expected answer.

```json
{
  "native": {"weight": "10", "international": true},
  "browser": {"weight": "10", "international": true},
  "expect": 45
}
```

Use actual offscreen desktop widgets and exercise the selected browser
renderer through its accessible controls. Give the user a path to the erroneous
field. The browser may focus an error summary and link to the field.
The desktop may focus the field directly. Match the correction code and
field separately from the visible message. Require no desktop dependency
for a fixture without `native`. Check requested optional runtimes before
running the first example. A functioning offscreen adapter cannot establish
the quality of spoken feedback or a physical desktop experience.

| Input or action | Independent expectation |
| --- | --- |
| Weight 10, omit international | 12.5 |
| Weight 10, international true | 45 |
| Weight 0, international false | 0 |
| Invalid external weight | Field correction, no handler call |
| Submit, then receive a stale validation error | Keep the successful result and focus |
| Add a private record field | No change in any public representation |

When the application explicitly binds a nonnegative weight rule, add
a negative input case. Report conversion failure, rule rejection before
the handler and an exception inside the handler separately. None can
stand in for another. Compare direct Python with each selected adapter
and report where enforcement actually lives. A broken result guarantee
must fail after one invocation, without repeating the operation.

Use explicit input and expected-result pairs, never arbitrary translation
of Python expressions into network requests. Compare parsed scalar values
and separately assert wire format, exit code, status, accessible controls
and diagnostics. Report each adapter's result, skipped checks and a minimal
reproduction. A missing required adapter cannot silently pass. Exit 1 for a
failed assertion and 2 for invalid configuration or no applicable cases.

## Generate cases only for a selected rule

For [First-Class Invariants](HOPE-332--First-Class-Invariants.md), report
the rule separately from adapter agreement. All adapters can return the
same wrong price. A schema can constrain a generated request but cannot
supply the expected price. Enable generation explicitly for a named rule,
selected adapters and bounded inputs. Review the target, authority and
effect limits before execution. A reviewed example authorizes no extra
calls. A generated sample can find a counterexample. Passing a finite
sample does not prove a rule for its whole domain.

For a stateful rule, test two independent runs from a known empty store.
Submit one valid post and assert that exactly one row was added. Start
again with invalid input and assert that the store stays empty. Reset
between trials, never between the steps of one transition. Count every
replay and shrinking attempt against the budget. Each needs the same
authorization and a fresh equivalent starting state. Never replay an
external effect. If reset fails,
stop before another call, report incomplete checks and keep the original
failure. Prove with a call counter that ordinary tests, a missing reset
and an exhausted budget trigger no extra invocations.

Report the smallest safe counterexample found, rule identity, checked
phase, attempts and whether replay succeeded. Keep credentials and
private state out of the report. Offer a reviewed [example](HOPE-327--First-Class-Examples.md)
only when the developer supplies its expected outcome.

Run curated CLI transcripts in CI. Compare APIs with explicitly selected
schema-generated cases and independent expected answers. Check browser
roles, labels, keyboard navigation and focus. Exercise progressive HTML
with scripts on and off. Docs builds never run examples.
Use fault injection around a write and model admission, cancellation and
worker replacement. A request must never run in two generations.
[Research and candidate tools](Research-Development-Practices.md#8-turn-the-examples-into-a-test-suite)
include trycmd, Schemathesis, Playwright and Loom. None is a mandatory
dependency for running a user's application.

## Exercise both starting points

Replay the same fictional activity journey from a module and from a blank
canvas. Check preserved inputs, invocation counts and public results across
target changes. Record simulated dimensions separately from real device
tests.
See [Visual Application Authoring](HOPE-333--Visual-Application-Authoring.md).

## [Portable Persistence and Synchronization](HOPE-334--Portable-Persistence-and-Synchronization.md)

Use disposable clients, separate verified subjects and injected lost replies. Report emulation separately from hosted AWS and physical phone runs.

## [First-Class Data Modeling and Relationships](HOPE-335--First-Class-Data-Modeling-and-Relationships.md)

Test equal labels, opposite reconnect orders, stale writes and orphan prevention on disposable stores.

## Collection uniqueness

Exercise [Unique](HOPE-332--First-Class-Invariants.md#unique-text-at-commit)
on SQLite and emulated DynamoDB. Compare Reading, Reading and reading in
both modes, Unicode equivalence, nullable values, concurrent creation, rename,
archive, isolation and migration of existing duplicates. Reconnect two clients
with one lost response. Require one winner per key, retained losing drafts
and no dependent link to the winner. Separate emulator and live evidence.

## [First-Class Terminal Applications](HOPE-336--First-Class-Terminal-Applications.md)

Drive installed applications through a pseudo-terminal. Check exact dispatch traces across keys, pointer input, resize, denial, interrupted saves and read retries.
