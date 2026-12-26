# HOPE 302 -- Native Tooling and Python Execution

| | |
| --- | --- |
| HOPE: | 302 |
| Title: | Native Tooling and Python Execution |
| Author(s): | Timothy Crosley <timothy.crosley@gmail.com> |
| Status: | Accepted |
| Type: | Standards Track |
| Created: | 24-Dec-2026 |
| Updated: | 26-Dec-2026 |

Part of the [Hug 3.0.0 roadmap](HOPE-300--Hug-3-Roadmap.md). Examples describe the intended interface.

## Build Hug in Rust from the first commit

Rust owns the CLI, discovery, descriptions, binding plans, HTTP service,
forms, static rendering, documentation and reload supervision. Python owns
the developer's functions and everything that requires Python semantics.
Ship one implementation of each rule. Do not build a parallel Python
framework or require developers to write Rust.

The initial integration uses a native executable and a Rust extension
loaded into the project's CPython process. That keeps the interpreter chosen
by the developer and puts the Rust server in the same process as the Python
callables. The bridge and packaging details can change on evidence. The
choice of Rust for the framework is settled for this plan.

## One workspace, two entry points

| Proposed workspace unit | Owns | Must work without |
| --- | --- | --- |
| `hug-core` | Source facts, types, field errors, normalized inputs and immutable binding plans | Python, network and filesystem |
| `hug-source` | Python source parser, project walk, target resolution, change tracking | Starting an interpreter |
| `hug-render` | Escaped HTML, components, help, Markdown, OpenAPI and static documentation | Importing user code |
| `hug-http` | Listener, routing, request limits, form sessions and response streaming | Knowledge of Python object layouts |
| `hug-python` | Rust extension, callable handles, Python values, lifecycle and exceptions | A second HTTP stack |
| `hug-cli` | Native executable, command selection, diagnostics and process supervision | Linking the static CLI to a project interpreter |

Start with these as module boundaries. Split crates where dependencies or
build times justify it. Use a single Cargo workspace, lockfile, fixture
corpus and release version. A small Python package supplies type information,
optional authoring helpers and the worker bootstrap. Use PyO3 as the first
bridge candidate. Test wheel layout and executable installation in the first
milestone, before committing to a release matrix.

## Follow one command

1. `hug inspect calculate_shipping` resolves a public symbol using the
   [source rules](HOPE-303--Function-Discovery.md). Help, static inspection,
   project documentation and CLI completion run entirely in Rust. No Python
   startup, imports or background index service. Unknown syntax produces a
   location and explanation. Never import a file to complete a static scan.
2. `hug web calculate_shipping` uses the same resolution. After one target
   is selected, start the project's interpreter with the worker bootstrap.
   Prefer explicit interpreter selection, then the active virtual environment,
   then the interpreter associated with the installation. Show the resolved
   path in diagnostics. Reject incompatible worker versions before importing
   the target. Never silently install a dependency or switch environments.
3. The worker imports the selected module once per generation, checks its
   identity, resolves decorators and reads the live signature. Compile one
   [binding plan](HOPE-304--Function-Description.md) per interface. Keep
   defaults, validators, dependency factories and callables as worker-local
   references. Static descriptions can be incomplete. Runtime facts decide
   execution. Report differences in `inspect --runtime`.
4. The Rust HTTP service inside that worker opens the loopback listener.
   Announce readiness only after startup succeeds. Render GET from the plan
   without calling the calculator. On POST enforce request limits, access
   rules and form protections, then bind fields. Invalid weight yields a
   field error and zero calculator calls.
5. For a valid submission build the Python arguments, call once and render
   the result. Weight 10 with International checked must yield 45. Bind
   and render native scalars directly. Keep arbitrary objects in Python
   until an explicit adapter produces a supported value. Never transport
   them through an internal JSON API.

The supervisor receives readiness, reload and exit notifications on a
control channel separate from user stdout and stderr. It never proxies
individual requests. `hug run` uses a one-shot worker with the same plan
and preserves argument boundaries, exit status, streams and interrupts.

## Work paid once and work paid on every call

Precompute option names, required flags, converters, routes and static
form fragments at registration. Compile supported declarative input
[invariants](HOPE-332--First-Class-Invariants.md) once with the plan.
Evaluate them against each submission after conversion, before dispatch.
Test a reload that changes an inclusive bound. The new generation must
use the new bound without probing a Python predicate at startup.

Never cache a user's values, session token or access decision in a
shared fragment. Warm requests should perform zero
source reads, signature inspections or route rebuilds. Count those events
in tests. Keep one ordinary invocation path for both tiny and large apps.

Use bounded admission and queues. Keep blocking Python work off the Rust
network executor. Schedule async functions on an owned Python event loop.
Release interpreter access during native waits. Bound buffering for streams
and stop producing when the consumer disconnects. Propagate cancellation
where supported and always close resources. Never promise cancellation can
undo a committed write or preempt an arbitrary synchronous Python call.

Start with a single worker. Measure process scaling separately. Python CPU
work, external I/O and custom callbacks remain real costs. A fast native
route is a diagnostic control, never a substitute for a Python benchmark.

## Reload and failure behavior

Pin the resolved file. On a change, stop admitting new work to the old
generation, drain with a deadline, run cleanup and start the replacement
on the same development address. Report unavailability while restarting.
Keep watching after syntax errors. Never route to a different namesake.
On a crash surface the Python traceback locally and stop outstanding work.
Do not replay requests. Ensure Ctrl+C leaves no child processes or sockets.

Test relative imports, conflicting environments, a compiled dependency,
decorated sync and async functions, failing validation, a generator closed
on disconnect, a startup failure and a reload during a slow write. Count
startup and cleanup per generation, including failures after partial setup.

### What the first reload trials taught us

Holding a port number is insufficient. Closing and reopening a listener
left connection refusals even when every edit eventually worked. In the
[Unix implementation](https://github.com/hugapi/hug/blob/477b39fe/ARCHITECTURE.md#development-worker-handoff)
the supervisor keeps the listener across edits. A worker receives a
duplicate before importing application code. It signals readiness after
building the router and waits for a grant. Recheck the pinned source
before granting access. Keep control messages separate from application
stdin, stdout and stderr.

While the worker is unavailable, a bounded temporary responder can answer
new local requests with HTTP 503. Never pass an accepted connection,
request body or unfinished operation to a replacement. A 503 generated
before dispatch can say the operation never ran. A lost response after
dispatch cannot promise this. Test both cases with a real write counter.
On Windows the supervisor grants permission through a per-launch local
pipe after import and a fresh source check. The worker still rebinds the
port. The [hosted execution](https://github.com/hugapi/hug/actions/runs/51830813965/job/160238978564)
verified a second edit during import, failed startup and slow writes.
A Windows client can still see a connection failure during replacement.
Keep that distinction visible in availability claims.

In the [worker interruption rehearsal](https://github.com/hugapi/hug/blob/0898ef1b/research/interruptions.md)
the proxy returned 502 both immediately before and immediately after a
database commit. Never retry an uncertain write automatically. Reconcile
against application state. Keep credentials out of failure logs too.

## Distribution is part of the design

Aim for one install with a native `hug` executable and matching extension.
Test a clean virtual environment on Linux, macOS and Windows before declaring
each platform supported. Verify executable selection, paths with spaces,
a relocated checkout and compiler-free installation from a wheel.
Keep source builds available to contributors. Track release size, build
duration and peak memory alongside [performance budgets](HOPE-315--Performance.md).

If process launch dominates short commands, compare direct process replacement
where available and an embedded interpreter against the same fixture. Require
environment fidelity and reliable shutdown. Never introduce an always-running
daemon merely to make a cold-start chart look faster.

The [distribution decision](HOPE-321--Native-Packaging-and-Distribution.md) requires a working handshake before selecting the final wheel layout.
