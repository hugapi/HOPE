# HOPE 9999 -- Native Tooling and Python Execution

| | |
| --- | --- |
| HOPE | 9999 |
| Title | Native Tooling and Python Execution |
| Author(s) | Champion to be confirmed |
| Status | Draft |
| Type | Standards Track |
| Created | 24-Dec-2026 |

Part of the [Hug 3.0.0 roadmap](README.md). All new syntax is proposed.

## Decide with a prototype

Can `hug ui calculate_shipping` reach a usable screen faster with a native
launcher while still running ordinary Python in the developer's environment?
The first decision is where Python execution begins. Implementation language
is an experiment. A native rewrite is not a release requirement.

## Boundary shared by both candidates

| Operation | Inputs and outputs | Project code |
| --- | --- | --- |
| Help, discovery, static inspect, docs | Read files and settings. Produce source facts and diagnostics. | Never import it. |
| Resolve a live signature | Given a selected file and symbol, load the module in the project environment. Return safe display metadata. | Trusted import, including decorators. |
| Run a command or serve a tool | Bind inputs, manage resources, invoke and render in the runner. | Execute only the chosen operation and its declared dependencies. |
| Reload | Watch inputs, replace the app generation, close resources. | Start and clean up once per generation. |

A native implementation should run static commands without starting Python.
The Python baseline must provide the same import isolation. Use a parser
that understands the supported Python grammar. Unrecognized syntax gets a
source diagnostic. Never fall back to executing a file to understand it.

The runner owns live objects, annotations, custom conversion, dependency
lifetimes, event loops, generators and tracebacks. Keep them there. Only
source locations, launch options, status and printable descriptions need
to cross a process boundary. For the first experiment the runner owns the
HTTP listener too. No per-request object serialization or internal RPC.

## Two implementations, one fixture

**A. Python baseline.** Build a minimal Python CLI and runner in one checkout.
Delay imports of browser, HTTP and documentation dependencies until needed.
Measure a well-optimized baseline before adding another language.

**B. Rust launcher.** Use a release-mode executable for selection, inspection
and launching the same runner. Prefer an explicit interpreter selection, then
the active virtual environment, then the Python installation associated with
the tool. Report the chosen executable and missing dependencies. Do not install
anything silently. Fail if the selected runner and launcher cannot communicate.
Forward argument boundaries, standard streams, exit codes and interrupts.
Use one runner per invocation or long-lived app generation. Verify child
shutdown on cancellation, reload and launcher failure.

A native executable still requires Python and the project's dependencies for
execution. Test a real virtual environment with a compiled dependency and a
second environment containing a different version of the same module.

## Make a decision

Use the [roadmap measurements](README.md#how-we-decide-whether-30-is-easier-and-faster).
Record raw samples for fresh help, inspection, project discovery, first
successful form submission, cold CLI execution, edit to response, warm HTTP
p95 and throughput. Include peak memory across all processes, installed
size, wheel coverage, CI build time and contributor setup steps.

Test duplicate names, relative imports, a decorated callable, sync and async
results, a failing validator, an exception with a source line, cancellation
and startup/cleanup counts. Exercise the same corpus through both parsers.
Include a project with missing dependencies for static docs. Check that
supported binary installs require no end-user compiler.

Proposed decision rule: keep Python if it meets the user-facing budgets
and native gains are small. Advance Rust only for a demonstrated bottleneck
with a repeatable improvement in an end-to-end task, equal correctness,
no material regression in the other tasks and a supportable distribution
plan. Publish the measurements and maintenance trade-off before committing
to a language split.

## Alternatives to hold in reserve

- A Python extension via PyO3 could speed a measured hot path while keeping
  direct object access. It still starts Python and adds wheel builds.
- Embedding CPython could allow direct calls from a native host. First resolve
  interpreter selection, extension loading, event-loop and packaging costs.
- Native routing, rendering, conversion and long-lived worker pools need
  separate workload evidence. Moving the launcher alone cannot speed a
  Python callback or database query.

Keep the experiments together so the same tests can exercise both. Defer
repository splits, public plugin protocols and other language runtimes.
