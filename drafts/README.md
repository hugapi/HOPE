# Hug 3.0.0 · From a function to something you can use

Can someone who knows Python build a useful tool over lunch, then change it tomorrow
without asking an AI or searching for a tutorial? Start with a smaller test. After
typing one function, can they figure out the **second edit** on their own?

These are working drafts under [HOPE 1](../all/HOPE-1--HOPE-Purpose-and-Guidelines.md).
Each uses the temporary number 9999 pending review. All commands and APIs below are design sketches.

## A fresh start

Hug 3 is a new implementation. **Backward compatibility with Hug 2 is an
anti-goal when it makes the new experience worse.** A proposal earns its
place by helping someone build, understand or change a tool. Keeping an
old import path, flag, router, validator or deployment model is never a
reason on its own. No legacy shims, migration layer or old test suite
stand between a working prototype and release.

Keep the promise to ordinary Python developers. Their function stays
importable and testable with no Hug dependency. Give the computer the
repetitive work. Leave decisions about publication, access and persistence
to the author. Measure the code people have to maintain after ten changes.

Earlier HOPEs are design history. Keep the separation of interfaces from
[HOPE 2](../all/HOPE-2--Interface-Separation.md) while reopening its package
and repository plan. Start in one modular checkout with a simple install.
Choose supported Python versions, HTTP implementation, server protocol and
package boundaries from the new requirements. A familiar decorator in a
sketch is a candidate spelling, never a compatibility commitment.

### How earlier HOPEs inform the design

These are decisions for the drafts. Historical proposal statuses stay intact.

| Earlier idea | Decision for Hug 3 |
| --- | --- |
| Interface separation and implementation guidelines (2, 4) | Share a function description across adapters. Test a single checkout first. |
| Injection and defaults (3, 6) | Keep dependency values private and distinguish omission from null. Defer a public provider framework. |
| Types, documentation and automatic tests (5, 257, 7) | Derive reference facts from Python. Run examples only on explicit request. A complete signature is never permission to execute. |
| Retries and timeouts (9) | Require an operation-specific policy. Never implicitly replay a write. |
| Prefixes and suffixes (10) | Start with explicit route bindings. Add expansion only for a demonstrated need and show the final names in inspection. |
| The Zen of Hug (20) | Test simplicity with a first result, a second edit and a failure someone can diagnose unaided. |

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

Build the shipping example end to end in a fresh implementation. Start
with a small Python runner behind `ui NAME`. Resolve the name using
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
traces these choices to GuiBuilder, DynamicForm, WebBot, RedisStore and Portray.

Give the shipping function a one-paragraph README. Run `hug docs .` and
find the guide and function in one search. Run `hug docs . --build site`
to generate an offline reference. This tests whether an existing project
gets useful documentation without writing a second description.

### Reading guide

| Question | Drafts |
| --- | --- |
| How does Hug find and understand my code? | [Discovery](HOPE-9999--Function-Discovery.md), [description](HOPE-9999--Function-Description.md), [types](HOPE-9999--Python-Type-Mapping.md) |
| How do I run it? | [Local tools](HOPE-9999--Local-Tools.md), [browser UI](HOPE-9999--Browser-UI.md), [websites](HOPE-9999--Websites.md) |
| Can the project explain itself? | [Project documentation](HOPE-9999--Project-Documentation.md) |
| Would a Rust launcher help? | [Native tooling and Python execution](HOPE-9999--Native-Tooling-and-Python-Execution.md) |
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

### One function with three explicit interfaces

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
Where did the flag, field and query parameter come from? Run `hug inspect --runtime timer.py seconds`.
Change one default and see the new value in help, the form and OpenAPI.
The home page stays as you wrote it.

## What to build, in order

| Milestone | Demonstration | Ready to move on when |
| --- | --- | --- |
| 1 · Shipping | Find one function, render a form and submit a value. | Zero project changes. Bad input explains its own correction. |
| 2 · Second edit | Add express shipping, run the CLI and serve JSON. | Help, browser controls, validation and API schema agree. |
| 3 · Documentation | Combine a guide with generated references and a static export. | The same project is usable offline even without its runtime dependencies. |
| 4 · Board | Compose two functions into an authored site. Try persistence, paging and independent refresh. | The board passes its behavior checklist, including failures. |
| 5 · Release candidate | Install in fresh environments and repeat the exercises below. | Publish results, limitations, supported environments and tested examples. |

Run the Rust comparison once milestone 1 gives us a baseline. Try visual
overrides after the board. Neither experiment blocks release. The board can
use ordinary SQLite if a storage package adds little value. Defer native
desktop widgets, an ORM and distributed workers until real tasks need them.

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
Record hardware, commits, commands and raw samples. Alternate the fresh Python baseline and each candidate.
Count failed or incorrect responses separately and require zero. Repeat three
times and compare the median of runs. Investigate noisy results before release.

| User action | Measurement | Initial budget |
| --- | --- | --- |
| Find a function | Scan 100 files of 100 lines each with one matching definition, 30 fresh processes timed inside the resolver | p95 under 100 ms |
| Run the timer once | 100 fresh processes, warm filesystem, launch to stdout and exit | p95 under 150 ms |
| Save a changed default | 30 saves, write to first correct local response | p95 under 500 ms |
| Serve JSON | Same shipping POST, payload, process count and client, 10 s warmup then 60 s at 16 clients | Report requests/s and end-to-end p95 against the fresh Python implementation |
| First usable UI | 30 launches to successful GET and valid form POST, excluding browser startup | Report p50 and p95 separately for each stage |
| Render a page or submit the form | 1,000 warm in-process requests for each, including rendering | p95 under 10 ms each, zero required JS bytes |

**Correctness.** Install in each proposed environment. Run the shipping,
timer, documentation and board fixtures through real adapters. Exercise a
bad type, a duplicate name, a missing dependency, a failed write and a
stale refresh. Give the timer an integer return annotation and pass invalid
input. Assert zero calls and a field correction. A result converter must
never see an error. Keep useful historical edge cases as behavioral tests
without inheriting historical outputs.
