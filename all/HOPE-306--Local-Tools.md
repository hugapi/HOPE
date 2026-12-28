# HOPE 306 -- Local Tools

| | |
| --- | --- |
| HOPE: | 306 |
| Title: | Local Tools |
| Author(s): | Timothy Crosley <timothy.crosley@gmail.com> |
| Status: | Accepted |
| Type: | Standards Track |
| Created: | 24-Dec-2026 |
| Updated: | 28-Dec-2026 |

Part of the [Hug 3.0.0 roadmap](HOPE-300--Hug-3-Roadmap.md). Examples describe the intended interface.

## Make the next action discoverable

Ship a [native executable](HOPE-302--Native-Tooling-and-Python-Execution.md).
Help, completion, static discovery, inspection and docs launch no interpreter.
A developer should be able to leave the quickstart after the first command.
A [function target](HOPE-303--Function-Discovery.md) selects a temporary
tool. An explicit app file selects authored interfaces. The CLI consumes
the same descriptions and operations available to a Python caller. No
project generator, configuration file or background service is needed.

## Working with plain Python

For the [unannotated greeting](HOPE-305--Python-Type-Mapping.md#where-inference-stops),
start with `hug ui greeting` or `hug web greeting`. The first screen
should accept a name. Keep the explanation one command away.
`hug inspect greeting` should say why the form sends text and show that
the parameter has no declared type. Adding a docstring improves help
without changing how the input is passed.

Use the [shipping function](HOPE-300--Hug-3-Roadmap.md#the-first-five-minutes) unchanged.

| Command | What happens | When the function runs |
| --- | --- | --- |
| `hug inspect calculate_shipping` | Show source, signature, defaults and inferred controls. | Never. Source only. |
| `hug docs calculate_shipping` | Write Markdown help to stdout for use offline. | Never. Source only. |
| `hug docs --manual` | Read the installed Hug manual offline. Add `--build manual` to save a static copy. | Never. No project input. |
| `hug docs .` | Preview [guides and searchable reference](HOPE-314--Project-Documentation.md). Use `--build site` for a static export. | Never. Source only. |
| `hug run calculate_shipping 10 --international` | Print `45.0` to stdout. | Once after validation. |
| `hug ui calculate_shipping` | Open a native form. | On valid form submission. |
| `hug web calculate_shipping` | Open a local browser form. Use `--no-open` for a printed loopback address. | On valid form submission. |
| `hug serve calculate_shipping` | Print the loopback URL and JSON POST path. Generate a local OpenAPI description. | On valid JSON POST. |
| `hug test calculate_shipping` | Run the selected function's doctests and explicit [example assertions](HOPE-327--First-Class-Examples.md). Report the number of assertions. | Only as written in examples. |

For `test`, exit 0 when examples pass, 1 on failure and 2 when none exist.
Explain how to add an example. Never invent inputs or call a function simply
because all its arguments have defaults. Try adding these lines inside the
shipping docstring after a blank line.

```pycon
>>> calculate_shipping(10)
12.5
>>> calculate_shipping(10, international=True)
45.0
```

`serve` accepts only JSON objects at the hyphenated function path. Reject
non-JSON media types with 415, malformed JSON or binding errors with 400,
and GET on the operation with 405. Return JSON on success. Keep the OpenAPI
document at `/openapi.json`. Do not infer HTTP read safety from a name.
The web UI and JSON servers bind only to loopback, check the Host header against
the bound address, reject foreign browser origins and disable cross-origin
access. Exposing a service to other machines requires an explicit app.
If the browser cannot open, keep the printed URL usable.

## Explain an inferred control

Try `hug inspect calculate_shipping --json` as a machine-readable version of
the same source-only report. Give editors a version and a reason for each
inference. For example, the shipping report could look like this.

```json
{
  "version": 1,
  "target": "file.py:calculate_shipping",
  "fields": [
    {"name": "weight", "type": "float", "control": "number", "required": true, "reason": "float annotation"},
    {"name": "international", "type": "bool", "control": "checkbox", "required": false, "reason": "bool with a default"}
  ]
}
```

For a [declared rule](HOPE-332--First-Class-Invariants.md), include its
origin, public correction and known enforcement boundaries. Check the
shipping help before and after adding a minimum. The original float
annotation alone cannot justify a nonnegative range.

Use null for unresolved decisions. Omit raw defaults, live objects and
credentials. Send diagnostics to stderr. Test parity with the text report
after changing the annotation. The [hug studio integration](HOPE-313--Visual-Interface-Authoring.md)
can extend this description with editable properties and their origins.

## Register imported functions without wrappers

Portray has a Python API and a separate CLI file that selects functions
from it. Try the same separation with a small reporting utility. In
`tools.py` bind the original callables once.

```python
import hug
from reports import generate, settings

hug.cli()(generate)
hug.cli(output="json")(settings)
```

`hug run tools.py settings` prints JSON. `reports.settings()` still returns
its Python value. Register against the declaring app, even when the
function lives in another module. Direct imports of `reports` need no Hug
installation. Add a keyword parameter to `generate` and confirm the CLI
accepts it without editing `tools.py`. This experiment tests the separation
without duplicating signatures. The binding syntax is open for review.

## Working with registered apps

```text
$ hug inspect --runtime timer.py
seconds    Convert minutes and leftover seconds to seconds.
  CLI      hug run timer.py seconds --help
  JSON     GET /seconds
  UI       GET /timer   POST /timer
  Start    hug dev timer.py

$ hug inspect --runtime timer.py seconds
timer.py · seconds
  minutes   int   required
  extra     int   default 0
  returns   int

$ hug run timer.py seconds two
seconds: minutes must be an integer. Try: hug run timer.py seconds 2
$ hug run timer.py seconds 2
120
```

## Review and verification commands

| Command | Contract |
| --- | --- |
| `hug check board.py` | [Check declarations](HOPE-318--Application-Diagnostics.md) without imports. |
| `hug diff before.json after.json` | [Show observable changes](HOPE-319--Reviewable-Interface-Changes.md) offline. |
| `hug test calculate_shipping --interfaces` | [Exercise authorized fixtures](HOPE-320--Cross-Interface-Testing.md) only. |
| `hug profile app.py` | [Measure an explicitly launched app](HOPE-323--Observability-and-Performance-Attribution.md). |
| `hug design .` | [Compose and manage an application](HOPE-325--Application-Authoring.md) from project sources or a canvas. Review changes, then explicitly save and run. |
| `hug design calculate_shipping` | [Edit presentation](HOPE-313--Visual-Interface-Authoring.md) without running the target. |

Use [Python exports](HOPE-317--Public-Data-Contracts.md) for discovery and
generated output. Check [script requirements](HOPE-322--Portable-Single-File-Applications.md)
before executing a file.

## Command behavior

- `hug --help` shows a minimal file and the commands above and `dev`. Every subcommand
  has offline help. A user's
  command named `dev` remains reachable as `hug run app.py dev`.
- `inspect app.py` lists static definitions only. `inspect --runtime app.py` imports the named Python file and reads its [registrations](HOPE-304--Function-Description.md).
  Import runs module-level code, so use trusted files. Do not invoke handlers,
  providers or startup hooks. Group by function, show interface-specific
  overrides and report collisions with both source locations. Show declared
  access rules, public fields and action connections when available. Mark
  unknown effects explicitly. Never infer authorization. Hide private
  defaults and dependencies. Show the help command for an empty registry.
- `run` consumes a target or a `.py` app file and registered command name, passing all remaining tokens
  unchanged to the app parser. Required positional arguments follow signature
  order. Keyword-only and defaulted parameters accept named options. Derive flag spellings from the parameter names. Use docstrings in help. Print string and scalar
  results as text and structured results as JSON by default, honoring custom
  formatters. No banner on stdout. Exit 0 on success, 2 for usage errors and
  1 for unhandled application failures.
- `dev` binds to loopback, prints the actual URL and registered routes, then
  reloads on source edits. A failed reload shows a file, line and correction
  in the terminal. Mark the app unavailable until fixed and keep watching.
  Never publish an undecorated helper or start a server from `run`.

## Acceptance tests

Run the registered transcript in subprocesses using a temporary file. Check both streams
and exit codes. Add a second command and confirm its options stay isolated.
Rename `extra` and confirm help, inspection and the running app change after
one save. Introduce a syntax error, fix it and verify recovery without a
restart. For CLI-only execution verify no listener, browser or template engine
is initialized. Trace process creation to confirm static operations start
no Python worker.

For the shipping fixture, check that `run`, form POST and JSON POST agree
for both boolean values. Check stdout and stderr separately. Verify that
`docs` works with a missing runtime dependency. Compare a test run before
and after adding the two doctests. Confirm that a sibling function is never
routable and an unexpected field leaves the invocation count unchanged.

Use explicit examples for assertions as suggested by [HOPE 7](HOPE-7--Automatic-Testing.md).
Do not run arbitrary user commands to generate help or sample output.

## [First-Class Terminal Applications](HOPE-336--First-Class-Terminal-Applications.md)

Offer hug tui as an explicit interactive local target. Check the terminal before importing a project and restore it on every exit.
