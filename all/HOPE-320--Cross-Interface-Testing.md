# HOPE 320 -- Cross-Interface Testing

| | |
| --- | --- |
| HOPE: | 320 |
| Title: | Cross-Interface Testing |
| Author(s): | Timothy Crosley <timothy.crosley@gmail.com> |
| Status: | Accepted |
| Type: | Standards Track |
| Created: | 24-Dec-2026 |
| Updated: | 25-Dec-2026 |

Part of the [Hug 3.0.0 roadmap](HOPE-300--Hug-3-Roadmap.md). Examples describe the intended interface.

## Renderer decision

[HOPE 330](HOPE-330--Flutter-Application-Rendering.md) selects Flutter for
desktop, mobile and browser applications and hug studio. Semantic HTML
remains first-class for websites, docs and progressive enhancement.

## Check one promise through every selected adapter

`hug test calculate_shipping` runs explicitly authored doctests and
[example assertions](HOPE-327--First-Class-Examples.md). Input-only cases
are inert. A fixture can refer to an existing example and choose adapters
instead of copying its inputs. Keep its independent expectation. Reject
ambiguous conversion before execution. Keep malformed wire cases explicit.
`hug test calculate_shipping --interfaces` additionally exercises the
declared disposable test fixture through Python, CLI, HTTP, browser, native
desktop and documentation. Require opt-in to executing each fixture, with isolated
resources and reset between adapters. Do not infer permission from a return
type, a zero-argument signature or a discoverable route. Refuse missing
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

Use actual offscreen desktop widgets and the browser's own form controls.
Check that each renderer gives the user a working path to the erroneous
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

Use explicit input and expected-result pairs, never arbitrary translation
of Python expressions into network requests. Compare parsed scalar values
and separately assert wire format, exit code, status, accessible controls
and diagnostics. Report each adapter's result, skipped checks and a minimal
reproduction. A missing required adapter cannot silently pass. Exit 1 for a
failed assertion and 2 for invalid configuration or no applicable cases.

Run curated CLI transcripts in CI. Compare actual APIs with schema-generated
cases and independent expected answers. Check browser roles, labels, keyboard
navigation and focus with scripts on and off. Docs builds never run examples.
Use fault injection around a write and model admission, cancellation and
worker replacement. A request must never run in two generations.
[Research and candidate tools](Research-Development-Practices.md#8-turn-the-examples-into-a-test-suite)
include trycmd, Schemathesis, Playwright and Loom. None is a mandatory
dependency for running a user's application.
