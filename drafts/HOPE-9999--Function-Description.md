# HOPE 9999 -- Function Description

| | |
| --- | --- |
| HOPE | 9999 |
| Title | Function Description |
| Author(s) | Champion to be confirmed |
| Status | Draft |
| Type | Standards Track |
| Created | 24-Dec-2026 |

Part of the [Hug 3.0.0 roadmap](README.md). All new syntax is proposed.

## Describe once, bind at the boundary

Today a CLI parser, an OpenAPI generator and a form renderer could each
decide differently whether an argument is required. Make the decision once
when a command selects a function or an app registers one. Keep ordinary Python calls ordinary.

## Two ways in

For plain Python, [discovery](HOPE-9999--Function-Discovery.md) provides a
source record. Use it directly for static help. For execution, read the
loaded callable's signature and build one temporary registration for the
requested adapter. Resolve [Python types](HOPE-9999--Python-Type-Mapping.md)
from the real signature. If decorators obscure the signature, explain
how to preserve it with `functools.wraps` or use a typed wrapper. Show
differences from the source record before accepting input. Never write
decorators back to disk or add the temporary registration to a global app.

For registered apps, explicit interface settings override inferred
presentation. A temporary command must respect existing validation and
access requirements. Refuse launch when they cannot be preserved.
Verify that the same callable registered on two paths can have distinct
titles and still pass the same arguments to Python.

In `hug/interface.py`, start with the information already collected by
`Interfaces` and `Interface`. Give each function an immutable description.
Give each registration a separate view of it. Stacking decorators in any
order must produce the same views.

| Owner | Information | Timer example |
| --- | --- | --- |
| Function | Qualified name, source location, docstring, ordered parameters, kinds, annotations, defaults and return annotation | `minutes: int` is required, `extra: int = 0` is optional |
| Registration | Transport, public name, path or command, input sources, aliases, overrides, dependencies and renderer | `GET /seconds` reads query values |
| Invocation | Raw values, converted arguments, request-scoped resources, errors and result | `"2"` becomes `2` |

Keep callables and live objects out of the printable view. Cache descriptions
per app generation. Reload replaces the generation. No signature inspection
or parser construction on a warm request. Core imports no transport libraries.
The umbrella package exposes the defaults through lazy imports, including
compatibility exports that currently come from Falcon in `hug/__init__.py`.

## Binding rules

1. The adapter maps external names to Python names. Preserve existing aliases.
   Reject duplicate destinations at registration. Reject unexpected input
   unless the function accepts it, following [HOPE 4](../all/HOPE-4--Interface-Implementation-Guidelines.md).
   A path value wins over a conflicting query or body value as in 2.7.
2. Resolve an omitted value from an explicit interface default, then a Python
   default, otherwise report a missing field. For [HOPE 6](../all/HOPE-6--Per-Interface-Defaults.md)
   use `@hug.cli(defaults={"extra": 5})` to avoid collisions with router options.
   Reject unknown keys at startup. An explicit zero, empty string or null is
   supplied input. Null requires a nullable type. A nullable type alone does
   not make a parameter optional.
3. Convert and validate external values using [HOPE 5](../all/HOPE-5--Type-Annotation.md).
   For the initial adapters support strings, decimal integers, floats and
   booleans with explicit true/false spellings. Reuse registered custom
   converters. Fail registration with the parameter and interface name if a
   mapping is unavailable. Never silently drop a field.
4. Exclude injected parameters from public inputs, examples and help.
   Reject attempts to supply them. Resolve dependencies under the app's
   lifecycle and release acquired resources on success or failure
   ([HOPE 3](../all/HOPE-3--Dependency-Injection.md)).
5. Invoke once after successful binding. Await asynchronous results in the
   adapter. Only successful values enter result conversion. Preserve explicit
   `on_invalid` handlers. Unexpected exceptions follow the app's exception
   policy. Do not retry implicitly ([HOPE 9](../all/HOPE-9--Built-in-Retries-and-Timeouts.md)).

## One fixture for every adapter

Use the timer in the roadmap. Feed these cases to the real CLI parser,
HTTP test client and browser form handler. Also compare the documented
required fields in `hug/openapi.py`, help and HTML to the registration view.

| Input | Expected result |
| --- | --- |
| minutes 2, extra missing | 120, or 125 on the CLI with the override above |
| minutes 2, extra 0 | 120 even with the override |
| missing minutes | `minutes / required`, no call |
| minutes two | `minutes / invalid_integer`, no call |
| minutes 2, unexpected hours 1 | `hours / unexpected`, no call |

A field error carries a public name, stable code and human-readable correction.
CLI prints it to stderr and exits 2. JSON keeps the 2.7 HTTP 400 `errors`
mapping. HTML shows the correction beside the field. Keep raw input and
tracebacks out of public diagnostics. Direct calls retain Python semantics,
including Python defaults. Explicit `@hug.local()` continues to request validation.

**Review question.** Should third-party adapters get a public description API
in 3.0? Keep it internal until two implementations can share the fixture
without importing one another.
