# HOPE 327 -- First-Class Examples

| | |
| --- | --- |
| HOPE: | 327 |
| Title: | First-Class Examples |
| Author(s): | Timothy Crosley |
| Status: | Accepted |
| Type: | Standards Track |
| Created: | 25-Dec-2026 |
| Updated: | 25-Dec-2026 |

## Write the example where the decision lives

A shipping quote should explain how to call the function, fill a useful
form and catch an accidental price change. Keep the expected price
independent of the implementation. This continues the idea behind
[eXamples](https://github.com/timothycrosley/examples) without a runtime
dependency. A Python function can still stand on its own.

```python
def calculate_shipping(weight: float, international: bool = False):
    """Calculate the cost of shipping a package.

    >>> calculate_shipping(10)
    12.5
    >>> calculate_shipping(0)
    0.0
    """
    return weight * (4.50 if international else 1.25)
```

For named cases, including a real business rule, add explicit examples.

```python
import hug


@hug.example(weight=10, international=True).named("International").returns(45)
@hug.example(weight=-1).named("Negative weight").raises(ValueError)
@hug.example(weight=2).named("Try a small parcel")
def quote(weight: float, international: bool = False):
    if weight < 0:
        raise ValueError("Weight cannot be negative.")
    return calculate_shipping(weight, international)
```

The decorator preserves the function and its signature. An input-only case
can prepare a screen, even for a stub. It grants no permission to invoke
anything. Missing expectation, expected None, zero, false, an empty string
and an expected exception are distinct. An exception type never authorizes
showing an exception message or traceback to a client.

## One description, different uses

Normalize recognized decorator chains, literal doctests and companion
cases into ordered records with origin, location, label, identity, public
inputs, independent expectation and eligibility. Use versioned projections.
Keep omitted defaults omitted. Accept finite scalar literals first. An
unambiguous positional doctest argument can map to a named parameter.
Accept only a direct call to the selected function and a literal result
for static reuse. Never evaluate Python, follow arbitrary attribute chains
or run doctest setup to infer inputs. Ordinary doctests still work under
an explicit trusted test command.

For a function in file.py a companion can be
`file.calculate_shipping.examples.json`. Use a stable id across edits.

```json
{
  "version": 1,
  "cases": [
    {
      "id": "international",
      "name": "International",
      "inputs": {"weight": 10, "international": true},
      "expectation": {"kind": "returns", "value": 45}
    }
  ]
}
```

Reject duplicate keys, conflicting cases and unknown versions. Preserve
the Python origin. Never let a companion silently replace a Python case.
Report stale names, missing inputs, incompatible types and unsupported
expressions at their source. Keep invalid cases visible for repair without
returning rejected literals. Revalidate after the signature or file changes.

- Inspection and local help explain which public cases are usable and why.
  Docs can show a call with an **expected** result. Never label it observed.
- Native and browser forms offer deliberate loading. Replace the selected
  form's draft only after the user resolves outstanding edits. Clear stale
  results. Keep unrelated drafts and focus intact. Never submit on load.
- Share reviewed values with HTTP examples and OpenAPI only for explicitly
  selected public contracts. Never create a route, change permissions,
  guess credentials, send requests or publish data from an example.
- Reject private, sensitive, file, unknown and protected inputs for ordinary
  reuse. A trusted fixture can supply separate authority and disposable
  data. Do not copy secrets, local paths, live rows or sample credentials
  into public metadata, diagnostics, completion, logs or saved history.

## Test an expectation independently

`hug test TARGET` is a trusted execution boundary. Run selected assertions
once, report failures and skip input-only cases. With
[interface fixtures](HOPE-320--Cross-Interface-Testing.md), explicitly
choose adapters, authorize effects, provision disposable resources and
reset between adapters. Derive inputs only where binding is unambiguous.
Keep explicit wire cases for malformed input, redirects, status codes,
field errors and presentation. Never learn an expected result from the
handler or treat a missing adapter as a pass.

## Author and review in hug studio

Both hosts list origin, location, eligibility and stale cases on functions
and typed stubs. Loading a preview never imports a module, opens a selected
file or contacts application code. Visually distinguish synthetic states,
expectations and observed results. To run one case, review the target,
trust, adapters, authority, disposable resources, reset and disclosure.
Redact output by default. No automatic retention of inputs or results.

Capture selected safe inputs as a proposed regression. Review an independent
expectation before saving. Create, edit, repair and remove companion cases
by id with an exact diff, explicit save, source and companion preconditions,
grouped undo, recovery and source refresh. Keep Python examples in Python.
Apply the same rules to future composed states such as a filtered list
beside an unfinished form. A synthetic state never fires a success event.

## Acceptance

Exercise domestic 10 → 12.5, international 10 → 45, zero → 0 and a genuine
failure. Show one definition across inspection, CLI help, docs, OpenAPI,
both app renderers and both studio hosts. Use an invocation counter for
inert discovery and loading. Change a price without changing the expected
answer and see the test fail. Rename weight and repair the stale example.
Verify stale writes, no secret disclosure, deliberate test selection,
reset between adapters and the stub-to-implementation workflow.
