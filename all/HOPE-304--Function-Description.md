# HOPE 304 -- Function Description

| | |
| --- | --- |
| HOPE: | 304 |
| Title: | Function Description |
| Author(s): | Timothy Crosley <timothy.crosley@gmail.com> |
| Status: | Accepted |
| Type: | Standards Track |
| Created: | 24-Dec-2026 |
| Updated: | 27-Dec-2026 |

Part of the [Hug 3.0.0 roadmap](HOPE-300--Hug-3-Roadmap.md). Examples describe the intended interface.

## Describe once, bind at the boundary

Today a CLI parser, an OpenAPI generator and a form renderer could each
decide differently whether an argument is required. Make the decision once
when a command selects a function or an app registers one. Keep ordinary Python calls ordinary.

## Two ways in

For plain Python, [discovery](HOPE-303--Function-Discovery.md) provides a
source record. Use it directly for static help. For execution, read the
loaded callable's signature and build one temporary registration for the
requested adapter. Resolve [Python types](HOPE-305--Python-Type-Mapping.md)
from the real signature. If decorators obscure the signature, explain
how to preserve it with `functools.wraps` or use a typed wrapper. Show
differences from the source record before accepting input. Never write
decorators back to disk or add the temporary registration to a global app.

For registered apps, explicit interface settings override inferred
presentation. A temporary command must respect existing validation and
access requirements. Refuse launch when they cannot be preserved.
Verify that the same callable registered on two paths can have distinct
titles and still pass the same arguments to Python.

Describe a callable once per app generation. Each selected interface gets
a separate immutable view. Decorating a definition and binding an imported
function externally should produce the same view. A binding must never
mutate the original function. Applying independent bindings in different
orders produces equivalent views.

| Owner | Information | Timer example |
| --- | --- | --- |
| Function | Qualified name, source location, docstring, ordered parameters, kinds, annotations, defaults and return annotation | `minutes: int` is required, `extra: int = 0` is optional |
| Registration | Transport, public name, path or command, input sources, aliases, overrides, dependencies and renderer | `GET /seconds` reads query values |
| Invocation | Raw values, converted arguments, request-scoped resources, errors and result | `"2"` becomes `2` |

Keep callables and live objects out of the printable view. Cache descriptions
per app generation. Reload replaces the generation. No signature inspection
or parser construction on a warm request. The Rust core
owns the immutable plan, including input sources, field constraints and
the origin of each decision. Keep transport dependencies outside it.
The [runner](HOPE-302--Native-Tooling-and-Python-Execution.md) owns
Python objects. Renderers consume safe display metadata. Do not expose
transport library symbols through the core.

## What the plan knows

For `greeting(name)`, record an absent annotation on the function and raw
text on the selected local form. Adding `name: str` changes the evidence
even if the control stays the same. Keep [declared invariants](HOPE-332--First-Class-Invariants.md)
separate from conversion. Reference each shared rule by identity and
declaration location. Record its inputs, phase, affected operations,
enforcement owner and public explanation. Show which parts each
interface can represent. Refuse a binding when required enforcement
is unavailable.

## Binding rules

1. The adapter maps external names to Python names. Apply only explicitly declared aliases.
   Reject duplicate destinations at registration. Reject unexpected input
   unless the function accepts it, following [HOPE 4](HOPE-4--Interface-Implementation-Guidelines.md).
   Declare one input source per parameter. Reject a value repeated across
   path, query or body with a field error before calling the function.
2. Resolve an omitted value from an explicit interface default, then a Python
   default, otherwise report a missing field. For [HOPE 6](HOPE-6--Per-Interface-Defaults.md)
   use `@hug.cli(defaults={"extra": 5})` to avoid collisions with router options.
   Reject unknown keys at startup. An explicit zero, empty string or null is
   supplied input. Null requires a nullable type. A nullable type alone does
   not make a parameter optional.
3. Convert external values using [the shared type mappings](HOPE-305--Python-Type-Mapping.md).
   Check declared input rules on the converted values, including selected
   defaults. Run a cross-field check only once its inputs are valid.
   For the initial adapters support strings, decimal integers, floats and
   booleans with explicit true/false spellings. Allow explicit converters.
   Fail registration with the parameter and interface name when a mapping
   is unavailable. Never silently drop a field.
4. Exclude injected parameters from public inputs, examples and help.
   Reject attempts to supply them. Resolve dependencies under the app's
   lifecycle and release acquired resources on success or failure
   ([HOPE 3](HOPE-3--Dependency-Injection.md)).
5. Invoke once after successful binding. Await asynchronous results in the
   adapter. Check declared result rules before reporting success. A failed
   output check is an application failure. Withhold the result and success
   events. Never assume this undoes an earlier write.
   Unexpected exceptions follow the app's exception
   policy. Do not retry implicitly ([HOPE 9](HOPE-9--Built-in-Retries-and-Timeouts.md)).

## A correction after binding

A successful conversion can still leave a domain rule unmet. Before any
side effect, a handler may explicitly raise
`hug.InputError("speed", "Express delivery is unavailable today.")`.
Use this for a fact learned by the handler. Keep the finite, nonnegative
weight check in binding when declared. Zero passes that check.

Only the exact exception, a known public input path and a printable,
nonblank message of at most 512 characters qualify. Keep ordinary
exceptions private. Never derive public text from a traceback.

Use code `input_error` in the existing field envelope, status 400 for
HTTP and exit 2 for command usage. An input rejection can occur after
invocation. It does not promise rollback or permit automatic retry.
Provider failures and cleanup must stay private. Keep the whole protected
callback private when the source of a failure cannot be distinguished.

## One fixture for every adapter

Use the timer in the roadmap. Feed these cases to the real CLI parser,
HTTP test client and browser form handler. Also compare the documented
required fields in the generated OpenAPI schema, help and HTML to the registration view.

| Input | Expected result |
| --- | --- |
| minutes 2, extra missing | 120, or 125 on the CLI with the override above |
| minutes 2, extra 0 | 120 even with the override |
| missing minutes | `minutes / required`, no call |
| minutes two | `minutes / invalid_integer`, no call |
| minutes 2, unexpected hours 1 | `hours / unexpected`, no call |

A field error carries a public name, stable code and human-readable correction.
CLI prints it to stderr and exits 2. JSON returns HTTP 400 with a list of field, code and message triples
under `errors`. HTML shows the correction beside the field. Keep raw input and
tracebacks out of public diagnostics. Direct Python calls retain normal argument binding and defaults.
Enforcement on direct calls requires an explicit application decision.
A temporary binding never wraps a function for its other callers.

## Output plans

Compile the [public field rules](HOPE-317--Public-Data-Contracts.md) once
for each declared result shape. Apply them recursively before serialization.
Validate dynamic shapes when they arrive. Keep the execution API internal.
Export the [review description](HOPE-319--Reviewable-Interface-Changes.md)
without interpreter handles or private defaults.

## Describe a placement

Keep definition identity, authorized input and output shape, placement
identity and effective presentation distinct. Explain each inherited value
and each unavailable mapping. Reusing a definition twice must not conflate
drafts or grant another field.
See [Visual Application Authoring](HOPE-333--Visual-Application-Authoring.md).
