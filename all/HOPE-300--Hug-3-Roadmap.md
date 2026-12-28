# HOPE 300 -- Hug 3.0.0 Roadmap

| | |
| --- | --- |
| HOPE: | 300 |
| Title: | Hug 3.0.0 Roadmap |
| Author(s): | Timothy Crosley <timothy.crosley@gmail.com> |
| Status: | Accepted |
| Type: | Informational |
| Created: | 24-Dec-2026 |
| Updated: | 28-Dec-2026 |

Can someone who knows Python build a useful tool over lunch, then change it tomorrow
without asking an AI or searching for a tutorial? Start with a smaller test. After
typing one function, can they figure out the **second edit** on their own?

The HOPEs in this roadmap are accepted design decisions. Implementation,
benchmark results and release readiness are tracked separately. Example
commands illustrate the intended experience. Exploratory features retain
their evidence gates. See the [complete index](HOPE-0--HOPE-index.md).

## Renderer decision

[HOPE 330](HOPE-330--Flutter-Application-Rendering.md) selects Flutter for
desktop, mobile and browser applications and hug studio. Semantic HTML
remains first-class for websites, docs and progressive enhancement.

Flutter is the permanent application and studio renderer. Switch the four
default commands after the packaged workflows pass. Keep semantic websites
and a separately verified rollback. Retire Qt dependencies and
implementations.

## Foundational commitments

**[Portable Persistence and Synchronization](HOPE-334--Portable-Persistence-and-Synchronization.md)** starts with SQLite and an emulated AWS adapter. Require explicit membership, durable replay and independent device evidence before wider rollout.

**[Visual Application Authoring](HOPE-333--Visual-Application-Authoring.md)** makes code and studio
equal starting points. Deliver the activity module from both directions.
Compare a table and phone cards, exclude a public tool, run the selection
and reopen independently. Carry this through discovery, composition,
rendering and the editor release gates.

**[Progressive Complexity](HOPE-331--Progressive-Complexity.md)** starts
before shipping. Try an untyped greeting by name. Every new concept must
earn its place through a useful next change that leaves simpler paths open.

**[First-Class Invariants](HOPE-332--First-Class-Invariants.md)** gives
one rule a traceable meaning across interfaces. Test zero weight, a refused
negative weight and a broken quote independently. Verify a correction
against a concurrent writer before claiming support for state rules.

**[Human-reviewable software](HOPE-301--Human-Reviewable-Software.md)**
guides how we review these decisions. Keep application decisions in plain
sight. Review permissions, data flow and side effects from the application
diff. Make every inference explainable. Apply this test to every HOPE.

**Build the framework in Rust from day one.** Write an ordinary Python
function and get native tools, a native server and native rendering.
Static commands start no Python interpreter. A live application calls Python
directly in its own environment. Measure [speed](HOPE-315--Performance.md)
from a developer pressing Enter to a correct result, including Python.

**Use Python conventions before inventing new vocabulary.** A leading
underscore means private in generated interfaces. Public declared fields
are included by default. A literal `__all__` narrows module discovery.
Publication and access are separate decisions. See [HOPE 317](HOPE-317--Public-Data-Contracts.md).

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
[HOPE 2](HOPE-2--Interface-Separation.md) while reopening its package
and repository plan. Start with one Cargo workspace and a simple install.
Choose supported Python versions, HTTP implementation, server protocol and
package boundaries from the new requirements. A familiar decorator in a
sketch is a candidate spelling, never a compatibility commitment.

### How earlier HOPEs inform the design

For Hug 3, the decisions below and the linked specifications take precedence over earlier implementation sketches.

| Earlier idea | Decision for Hug 3 |
| --- | --- |
| Interface separation and implementation guidelines (2, 4) | Share a function description across adapters. Test a single checkout first. |
| Injection and defaults (3, 6) | Keep dependency values private and distinguish omission from null. Defer a public provider framework. |
| Types, documentation and automatic tests (5, 257, 7) | Derive reference facts from Python. Run examples only on explicit request. A complete signature is never permission to execute. |
| Retries and timeouts (9) | Require an operation-specific policy. Never implicitly replay a write. |
| Prefixes and suffixes (10) | Start with explicit route bindings. Add expansion only for a demonstrated need and show the final names in inspection. |
| The Zen of Hug (20) | Test simplicity with a first result, a second edit and a failure someone can diagnose unaided. |

HOPEs 0 and 1 govern indexing and process. HOPEs 8 and 11 retain their
style and conduct roles. No historical proposal mandates a hug 3 runtime
dependency. An annotation can refine a working local tool. A default can
never weaken a rule, and a retry needs explicit authority even in tests.

## The first five minutes

**A developer should be able to benefit from Hug without importing Hug.**

In a clean directory, save this as `file.py`. The filename is deliberately
unremarkable. You only need to remember the name of your function.

```python
def calculate_shipping(weight: float, international: bool = False):
    """Calculate the cost of shipping a package."""
    return weight * (4.50 if international else 1.25)
```

After installing desktop support with `python -m pip install "hug[native]"`, run one command from that directory.

```bash
hug ui calculate_shipping
```

A native window opens with a weight field, an International checkbox and a
Calculate Shipping button. Enter 10 and submit to see 12.5. Check the box
and submit again to see 45. No source changes, configuration or scaffold.

For a browser, run `hug web calculate_shipping` with the base
installation. [Both applications and hug studio](HOPE-326--Native-and-Web-Interfaces.md)
open natively by default.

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
[standard library example](HOPE-305--Python-Type-Mapping.md#a-second-edit-using-only-the-standard-library).
One signature change should teach the desktop, browser, CLI and API the choices.

## First prototype

Build a vertical slice of the [Rust runtime](HOPE-302--Native-Tooling-and-Python-Execution.md).
Start with a native binary, an installable Rust extension and one shipping
fixture. Resolve the name using
[function discovery](HOPE-303--Function-Discovery.md), describe the selected
callable, and render [one form](HOPE-307--Browser-UI.md). Handle incorrect
weight, an unchecked box and a duplicate function name. Run from a directory
with no Hug project files. Compare its contents before and after the session.
No generated source, config or edits should appear.

Try this with five existing Python utilities before expanding the type
system. Record which signatures work unchanged, which need a wrapper and
why. If users must learn Hug to get through the first example, revisit
the design before adding features.

## After the prototype

Build the [fifteen-minute application](HOPE-316--The-Fifteen-Minute-Application.md).
The example combines a form, a paginated list, persistence and independent
updates. Test the second edit and recovery from a failed refresh. Use those
tasks to evaluate hug studio, Hug's optional visual development environment. The [source review](Prior-Art.md)
traces these choices to GuiBuilder, DynamicForm, WebBot, RedisStore and Portray.

Give the shipping function a one-paragraph README. Run `hug docs .` and
find the guide and function in one search. Run `hug docs . --build site`
to generate an offline reference. This tests whether an existing project
gets useful documentation without writing a second description.

### Reading guide

| Question | Accepted HOPEs |
| --- | --- |
| How does Hug find and understand my code? | [Discovery](HOPE-303--Function-Discovery.md), [description](HOPE-304--Function-Description.md), [types](HOPE-305--Python-Type-Mapping.md) |
| How do I run it? | [Local tools](HOPE-306--Local-Tools.md), [browser UI](HOPE-307--Browser-UI.md), [websites](HOPE-308--Websites.md) |
| Can the project explain itself? | [Project documentation](HOPE-314--Project-Documentation.md) |
| How do we review design decisions? | [Human-reviewable software](HOPE-301--Human-Reviewable-Software.md) |
| How fast is a useful result? | [Performance](HOPE-315--Performance.md) |
| Where does Rust call Python? | [Native tooling and Python execution](HOPE-302--Native-Tooling-and-Python-Execution.md) |
| How do separate tools work together? | [Composition](HOPE-309--Composable-Interfaces.md), [reactive interfaces](HOPE-310--Reactive-Interfaces.md), [semantic design](HOPE-311--Semantic-Design-System.md) |
| Can I keep data or customize the UI visually? | [Optional storage](HOPE-312--Application-Storage.md), [visual authoring](HOPE-313--Visual-Interface-Authoring.md) |
| How do we know it helps? | [The fifteen-minute application](HOPE-316--The-Fifteen-Minute-Application.md) |
| What data can leave the application? | [Public data contracts](HOPE-317--Public-Data-Contracts.md), [reviewing changes](HOPE-319--Reviewable-Interface-Changes.md) |
| How do I catch mistakes? | [Diagnostics](HOPE-318--Application-Diagnostics.md), [cross-interface tests](HOPE-320--Cross-Interface-Testing.md), [editor support](HOPE-324--Editor-Integration.md) |
| How do I distribute a tool? | [Native packaging](HOPE-321--Native-Packaging-and-Distribution.md), [portable scripts](HOPE-322--Portable-Single-File-Applications.md) |
| Where is time spent? | [Observability](HOPE-323--Observability-and-Performance-Attribution.md) |

The [development research](Research-Development-Practices.md) records the
sources and trade-offs behind these decisions. Start with the wheel
handshake, a CLI transcript and one diagnostic. Compare the descriptions
before and after adding express shipping. Confirm the real adapters agree.
Test private output, stale events and interrupted writes on the board.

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
- Want a home page? Add the [page example](HOPE-308--Websites.md#first-page)
  to the same file. Link to the form and style the site with your own CSS.
- Later, import `seconds` from another module. Calling `seconds(2, 5)` still returns an integer.

Now add `hours: int = 0` and include `hours * 3600` in the calculation.
Where did the flag, field and query parameter come from? Run `hug inspect --runtime timer.py seconds`.
Change one default and see the new value in help, the form and OpenAPI.
The home page stays as you wrote it.

## What to build, in order

| Milestone | Demonstration | Ready to move on when |
| --- | --- | --- |
| 1 · Shipping | Install a wheel, discover a function in Rust, render a form and call Python. Record first timings. | Zero project changes. Bad input explains its own correction. |
| 2 · Second edit | Add express shipping, run the CLI and serve JSON. | Help, browser controls, validation and API schema agree. |
| 3 · Documentation | Combine a guide with generated references and a static export. | The same project is usable offline even without its runtime dependencies. |
| 4 · Board | Compose two functions into an authored site. Try persistence, paging and independent refresh. | The board passes its behavior checklist, including failures. |
| 5 · Release candidate | Install in fresh environments and repeat the exercises below. | Publish results, limitations, supported environments and tested examples. |

Benchmark every milestone from the first release-mode build. Develop
[hug studio](HOPE-313--Visual-Interface-Authoring.md) alongside the framework.
Deliver the complete [application authoring workflow](HOPE-325--Application-Authoring.md)
in both directions. Verify creating and managing a working application,
then implementing a typed stub in a Python editor and seeing it update.
Require evidence for each editing capability on real applications. The board can use ordinary SQLite if a storage package adds little value. Defer native
desktop widgets, an ORM and distributed workers until real tasks need them.

## How we decide whether 3.0 is easier and faster

These are proposed targets. Measure before committing to them.

**Learnability.** For 3.0 the project owner is the sole human tester.
Use an empty directory, an installed wheel and the one-page quickstart.
Allow local help and editor completion. Aim for a first shipping result
within five minutes, then add express shipping and recover from a bad
value within another five. Add a second interface and a link from a
home page within ten minutes. Record where the owner got stuck and
retest that step after changing the message or default.

Record prior familiarity, copied examples and assistance. Keep owner
feedback, automated rehearsals and implementation reviews separate.
The earlier five-developer study is retired. One experienced author's
experience cannot establish newcomer success rates or ease of use for
other developers. Make no such claims from release verification.

**Reviewability.** Run the [approval policy review](HOPE-301--Human-Reviewable-Software.md#measure-comprehension)
and the board follow-up tasks. Record whether reviewers can predict who can
act and what gets written. Speed cannot compensate for a missed denial.

**Speed.** Use the [performance scorecard](HOPE-315--Performance.md#first-scorecard)
as the single source of targets. Publish cold and warm measurements,
resource costs, peer comparisons and the cases where Hug loses.

**Correctness.** Install in each proposed environment. Run the shipping,
timer, documentation and board fixtures through real adapters. Exercise a
bad type, a duplicate name, a missing dependency, a failed write and a
stale refresh. Give the timer an integer return annotation and pass invalid
input. Assert zero calls and a field correction. A result converter must
never see an error. Keep useful historical edge cases as behavioral tests
without inheriting historical outputs.

## Native and web parity

[HOPE 326](HOPE-326--Native-and-Web-Interfaces.md) requires both native desktop and browser interfaces for applications and hug studio. Share application decisions and verify each renderer independently.

[HOPE 327](HOPE-327--First-Class-Examples.md) shares reviewed examples across tools, renderers and tests.

[Using existing libraries](HOPE-328--Using-Existing-Python-Libraries.md) is foundational. Browse public modules without importing them. Review the selected callable and input evidence before trusted use. Keep dependencies read-only.

[Adaptive application discovery and layout](HOPE-329--Adaptive-Application-Discovery-and-Layout.md) is foundational for private beta 1. Use the same import-free project model and preserve authored access boundaries across both applications and both studio hosts.

## [First-Class Data Modeling and Relationships](HOPE-335--First-Class-Data-Modeling-and-Relationships.md)

Prioritize ordinary linked records alongside HOPE 334. Verify disconnected creation and replay before deployment.

## [First-Class Terminal Applications](HOPE-336--First-Class-Terminal-Applications.md)

Deliver hug tui alongside graphical apps. Track installed Household Clock parity and independent terminal packaging separately.
