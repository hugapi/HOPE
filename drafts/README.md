# Hug 3.0.0 · From a function to something you can use

Can someone who knows Python build a useful tool over lunch, then change it tomorrow
without asking an AI or searching for a tutorial? Start with a smaller test. After
typing one function, can they figure out the **second edit** on their own?

These are working drafts under [HOPE 1](../all/HOPE-1--HOPE-Purpose-and-Guidelines.md).
Each uses the temporary number 9999 pending review. The examples below describe
a proposed release. The [2.7 baseline](#start-here-on-hug-27) is runnable today. The new Hug commands and interfaces are proposed.

## The first five minutes

**A developer should be able to benefit from Hug without importing Hug.**

In a clean directory, save this as `file.py`. The filename is deliberately
unremarkable. You only need to remember the name of your function.

```python
def calculate_shipping(weight: float, international: bool = False):
    """Calculate the cost of shipping a package."""
    return weight * (4.50 if international else 1.25)
```

After installing Hug with `python -m pip install hug`, run one command from that directory.

```bash
hug ui calculate_shipping
```

A browser opens with a weight field, an International checkbox and a
Calculate Shipping button. Enter 10 and submit to see 12.5. Check the box
and submit again to see 45. No source changes, configuration or scaffold.

Now try the same function elsewhere.

```text
$ hug run calculate_shipping 10 --international
45.0
$ hug inspect calculate_shipping
file.py:1  calculate_shipping
  weight          float  required
  international   bool   default False
$ hug serve calculate_shipping
POST /calculate-shipping
```

The server also prints its local address. Send the JSON object
`{"weight": 10, "international": true}` to that path and expect `45.0`.

**The second edit** is to add an express option. See the
[standard library example](HOPE-9999--Python-Type-Mapping.md#a-second-edit-using-only-the-standard-library).
One signature change should teach the browser, CLI and API the choices.

## First prototype

Build the shipping example end to end before splitting packages. Start in
`hug/development_runner.py` with `ui NAME`. Resolve the name using
[function discovery](HOPE-9999--Function-Discovery.md), describe the selected
callable, and render [one form](HOPE-9999--Browser-UI.md). Handle incorrect
weight, an unchecked box and a duplicate function name. Run from a directory
with no Hug project files. Compare its contents before and after the session.
No generated source, config or edits should appear.

Try this with five existing Python utilities before expanding the type
system. Record which signatures work unchanged, which need a wrapper and
why. If users must learn Hug to get through the first example, revisit
the design before adding features.

## After the prototype

Build the [fifteen-minute application](HOPE-9999--The-Fifteen-Minute-Application.md).
The example combines a form, a paginated list, persistence and independent
updates. Test the second edit and recovery from a failed refresh. Only then
try editing a generated interface visually. The [source review](Prior-Art.md)
traces these choices to GuiBuilder, DynamicForm, WebBot and RedisStore.

### Reading guide

| Question | Drafts |
| --- | --- |
| How does Hug find and understand my code? | [Discovery](HOPE-9999--Function-Discovery.md), [description](HOPE-9999--Function-Description.md), [types](HOPE-9999--Python-Type-Mapping.md) |
| How do I run it? | [Local tools](HOPE-9999--Local-Tools.md), [browser UI](HOPE-9999--Browser-UI.md), [websites](HOPE-9999--Websites.md) |
| How do separate tools work together? | [Composition](HOPE-9999--Composable-Interfaces.md), [reactive interfaces](HOPE-9999--Reactive-Interfaces.md), [semantic design](HOPE-9999--Semantic-Design-System.md) |
| Can I keep data or customize the UI visually? | [Optional storage](HOPE-9999--Application-Storage.md), [visual authoring](HOPE-9999--Visual-Interface-Authoring.md) |
| How do we know it helps? | [The fifteen-minute application](HOPE-9999--The-Fifteen-Minute-Application.md) |

## When you want a permanent app

A temporary UI disappears when the process ends. Use a separate module to
choose a permanent route, customize the presentation and keep `file.py`
usable in projects without Hug. Save this as `app.py` and run `hug dev app.py`.

```python
import hug
from file import calculate_shipping

hug.ui("/shipping", title="Shipping estimate", button="Get quote")(calculate_shipping)
```

### A registered example for compatibility tests

Save this second example as `timer.py`.
Start with whichever decorator you need. Each works alone.

```python
import hug


@hug.ui("/timer")
@hug.cli()
@hug.get("/seconds")
def seconds(minutes: int, extra: int = 0) -> int:
    """Convert minutes and leftover seconds to seconds."""
    return minutes * 60 + extra
```

- Run `hug run timer.py seconds 2 --extra 5` and get `125`. Pipe it into another tool.
- Run `hug dev timer.py`. Open the printed link to `/timer`, enter 2 and 5, and get 125.
  Visit `/seconds?minutes=2&extra=5` for the JSON number.
- Want a home page? Add the [page example](HOPE-9999--Websites.md#first-page)
  to the same file. Link to the form and style the site with your own CSS.
- Later, import `seconds` from another module. Calling `seconds(2, 5)` still returns an integer.

Now add `hours: int = 0` and include `hours * 3600` in the calculation.
Where did the flag, field and query parameter come from? Run `hug inspect timer.py seconds`.
Change one default and see the new value in help, the form and OpenAPI.
The home page stays as you wrote it.

## What to build, in order

| Milestone | Smallest useful deliverable | Ready to move on when |
| --- | --- | --- |
| 0 · Characterize 2.7 | Turn the example below into regression tests in Hug. Capture CLI help, exit codes, HTTP errors, OpenAPI and timings. | The baseline runs offline and the return annotation failure has a reproducer. |
| 1 · [One function description](HOPE-9999--Function-Description.md) | Support bare callables and registered functions. Prototype the shipping UI with scalar types. | The one-command example works without importing unrelated files. |
| 2 · [Local tools](HOPE-9999--Local-Tools.md) | Share discovery across inspect, run, ui, serve, docs and test. Keep dev for registered apps. | A new user completes the CLI and JSON tasks from terminal help alone. |
| 3 · [Browser UI](HOPE-9999--Browser-UI.md) | Extend the prototype using [Python type mappings](HOPE-9999--Python-Type-Mapping.md) and accessible errors. | The timer works with JavaScript off, including recovery from bad input. |
| 4 · [Websites](HOPE-9999--Websites.md) | Serve a home page, shared layout, stylesheet and linked tool. | A second page reuses the layout. HTML and JSON coexist with predictable routes. |
| 5 · Message board | Compose two functions and test persistence, paging and independent refresh. | The board passes its behavior checklist, including failures. |
| 6 · Visual authoring experiment | Test presentation overrides with inspection and preview. | Changes round-trip without changing Python. Defer the editor if the experiment adds little value. |
| 7 · Release candidate | Publish a migration guide, tested examples and comparable measurements. | The usability, speed and compatibility checks below pass on the candidate. |

Keep the experimental adapters in the Hug checkout until their boundaries hold.
[HOPE 2](../all/HOPE-2--Interface-Separation.md) gives us the package direction.
Extract core and independently installable adapters behind the existing imports,
test each wheel in isolation and test the umbrella install before release.
Defer native desktop widgets, client-side state synchronization, an ORM and a new
HTTP server. None is necessary to finish this example.

## Start here on Hug 2.7

Save this as `baseline.py` and run `python baseline.py` in a Hug 2.7 environment.
No server, network service or sample database is required.

```python
import sys

import hug


@hug.cli()
@hug.get("/seconds")
def seconds(minutes: int, extra: int = 0):
    """Convert minutes and leftover seconds to seconds."""
    return minutes * 60 + extra


if __name__ == "__main__":
    app = sys.modules[__name__]
    assert seconds(2, 5) == 125
    assert hug.test.cli(seconds, "2", extra=5) == 125
    assert hug.test.get(app, "/seconds", {"minutes": "2"}).data == 120
    bad = hug.test.get(app, "/seconds", {"minutes": "two"})
    assert bad.status.startswith("400")
    assert "minutes" in bad.data["errors"]
```

**First issue to tackle.** Add `-> int` to the signature and run again.
On the 2.7.0 checkout with Python 3.12 and Falcon 4.4.0, the invalid request
raises `TypeError`. In `hug/interface.py`, the default `on_invalid` inherits
the result transform and tries to convert the error dictionary to an integer.
Keep explicit error handlers working. Add both signatures to the tests and make
both return a field error before introducing a new interface.

## How we decide whether 3.0 is easier and faster

These are proposed targets. Measure before committing to them.

**Learnability.** Give five Python developers new to Hug an empty directory,
a prepared Python environment, the install command and a one-page quickstart.
Allow local help and editor completion. With no outside assistance, at least
four should get their first result within five minutes and add express shipping and
recover from a bad value within another five. Rotate the starting interface.
Then ask each to add a second interface and a link from a home page within
ten minutes. Record the first place each person gets stuck and revise that
message or default before adding a shortcut.

**Speed.** Use one pinned Linux runner, Python version and dependency lock.
Record hardware, commits, commands and raw samples. Alternate 2.7 and the candidate.
Count failed or incorrect responses separately and require zero. Repeat three
times and compare the median of runs. Investigate noisy results before release.

| User action | Measurement | Initial budget |
| --- | --- | --- |
| Find a function | Scan 100 files of 100 lines each with one matching definition, 30 fresh processes timed inside the resolver | p95 under 100 ms |
| Run the timer once | 100 fresh processes, warm filesystem, launch to stdout and exit | p95 under 150 ms |
| Save a changed default | 30 saves, write to first correct local response | p95 under 500 ms |
| Serve JSON | Same Falcon and WSGI setup, 10 s warmup then 60 s at 16 clients, test both the existing `benchmarks/http/hug_test.py` route and the typed timer | At least 95% of 2.7 throughput and at most 110% of its p95 latency per route |
| Render a page or submit the form | 1,000 warm in-process requests for each, including rendering | p95 under 10 ms each, zero required JS bytes |

**Compatibility.** Run Hug's suite and the examples for stacked decorators,
HTML output, static files and multi-command CLIs against both versions.
Compare public names, status codes, response bodies, help, exit codes and OpenAPI.
Preserve `hug -f app.py`, `@hug.local()`, custom converters, directives and existing
routes. For each deliberate break, document the old behavior, replacement and
a tested migration before the release candidate. Try upgrading a real 2.7 app
without adding any UI or page decorators. It should expose no new routes.
