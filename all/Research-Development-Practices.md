# Hug 3 research · Show the consequences of a Python change

24 December 2026 · Research note for the [roadmap](HOPE-300--Hug-3-Roadmap.md). The commands
below illustrate design choices. The linked projects demonstrate individual
practices. The proposed combination and experiments are recommendations
for Hug. No benchmarks or user studies of Hug 3 have been run.

## Recommendation

Make the Rust binding plan useful to a human reviewer. Generate a stable,
readable description of what a change exposes, validate it before launch
and compare it with a previous description. Use the same data for help,
OpenAPI and the UI. Avoid a second source of truth that developers must edit.

The accepted designs already call for inspection, shared descriptions, accessible
forms and bounded queues. The additions below specify what to compare,
where to fail, and how to know whether those features work together.

| When | Change | First proof |
| --- | --- | --- |
| Before committing to wheel layout | Measure native launcher and extension distribution | Clean compiler-free install, no interpreter started by help |
| First shipping example | Capture a deterministic description and run checks | Detect a missing field before opening the browser |
| Second edit | Compare two descriptions and test each adapter | One change produces four accurate, explained consequences |
| First authored app | Separate output data from table presentation | Adding a private field cannot expand a public response |
| First concurrent requests | Measure queue delay and overload separately | Slow Python cannot silently consume the whole service |
| Board | Test stale validation, ambiguous saves and assistive navigation | A completed write stays completed even if the browser loses the response |

## 1. Make an application change reviewable

[Oasdiff](https://github.com/oasdiff/oasdiff) compares OpenAPI documents.
[Cargo public-api](https://docs.rs/crate/cargo-public-api/latest) compares
Rust crate interfaces across revisions. A change to a Hug function has
consequences beyond either format. Start with the existing
[inspection proposal](HOPE-306--Local-Tools.md) and compare two exported
descriptions. No special Git integration is needed.

```text
$ hug inspect calculate_shipping --json > before.json
$ hug inspect calculate_shipping --against before.json
calculate_shipping • file.py
  Added speed: Literal["standard", "express"] = "standard"
  CLI     --speed {standard,express}   optional
  Form    Speed selector              Standard selected
  JSON    speed                       optional string, two choices
  Docs    new parameter               default "standard"
  Existing calls may omit speed.
  Price calculation and side effects require source review.
```

This is an inferred preview for a bare function. Distinguish it from
registered application routes. For a negative fixture change the default
to `"express"`. The parameter remains optional but existing callers can pay
more. Highlight the changed default even when the API schema is structurally
compatible. Never claim to know how prices changed from the signature alone.

**Implementation.** Keep the private execution plan separate from a
versioned, redacted projection. [Pydantic's architecture](https://docs.pydantic.dev/latest/internals/architecture/)
uses a schema between Python model definition and Rust validation and
serialization. Hug can use one projection for several adapters. Include
stable qualified identities, declared bindings, user-facing names, types,
requiredness, safe public defaults, public output fields, declared access
rules and the source of each decision. Mark opaque defaults and dynamic
behavior unknown. Exclude interpreter handles, absolute paths, credentials,
timestamps and volatile ordering. Keep source locations for navigation
but exclude line movement from semantic comparisons.

**Test.** A whitespace edit produces no change. A renamed flag, changed
default, newly published field and removed authorization declaration each
produce a distinct finding with a source location. Comparing static and
runtime snapshots must label differences in certainty. Never import an
old checkout or run a handler to produce a diff. Keep snapshots local or
in CI artifacts. No generated file is required in the developer's project.

## 2. Catch mistakes before the first request

[Django system checks](https://docs.djangoproject.com/en/6.0/topics/checks/)
offer actionable diagnostics and separate deployment checks.
[Phoenix verified routes](https://hexdocs.pm/phoenix/Phoenix.VerifiedRoutes.html)
and [component declarations](https://hexdocs.pm/phoenix_live_view/Phoenix.Component.html)
catch broken links and missing attributes early. Python can be dynamic, so
Hug should label the limits of its evidence.

```text
$ hug check board.py
board.py:26  HUG-FORM-001
  clear_on_success refers to "message".
  create_post accepts "email" and "text". Did you mean "text"?
  No application code ran.
```

Use literal declarations that can be resolved from source. Unknown computed
arguments remain unresolved. A separate trusted `--runtime` mode may import
the selected app and check its registrations. Do not call an arbitrary
page builder to inspect a tree. For trees constructed during a request,
validate before dispatch and exercise the page in an explicit fixture.

Assign stable IDs, locations, related declarations and one suggested fix.
Reject duplicate routes, invalid field references and conflicting input
sources. [Axum](https://docs.rs/axum/latest/axum/extract/index.html) limits
consumers of a request body. Give each Hug route one body decoder and let
multiple field binders read the decoded data. Check that two decoders cannot
compete. Run checks once per plan generation, never per warm invocation.

Share diagnostics between terminal, JSON and later editor integration.
[ty](https://docs.astral.sh/ty/) uses fine-grained incremental analysis.
First test whether editing one docstring can update its reference page
without restarting the live app. Fall back to a full reload whenever the
edited Python module could observe that change. Prioritize precise errors
over building a language server.

## 3. Declare public results once

[FastAPI response models](https://fastapi.tiangolo.com/tutorial/response-model/)
filter responses to their declared fields. For Hug the same boundary should
govern public data across JSON, HTML fragments and generated examples.

In the [board](HOPE-316--The-Fifteen-Minute-Application.md), keep the
reader's explicit projection. Try a small `PublicPost` record containing
only `created` and `text`. Compile that declaration into an output filter.
A table may show fewer fields. Hiding a column cannot grant access to any
other data. Treat input and output declarations as separate decisions.
The accepted [public data contract](HOPE-317--Public-Data-Contracts.md) uses Python naming by default. Explicit narrowing remains available when audiences differ.
Keep the local calculator effortless.

**Test.** Add `moderation_notes` to storage, then return an internal record
from a faulty reader. Verify the declared filter or a clear failure before
serialization. Inspect nested rows, error bodies, page source, partial
updates and documentation examples for private values. Compare the actual
response to the advertised schema. Do not equate projection with authorization.

## 4. Resolve the distribution risk early

[Maturin's bindings guide](https://www.maturin.rs/bindings.html) explains
binary wheels and warns about duplicated size when shipping both a binary
and library. A Python entry point trades away the native startup property
in the [Rust plan](HOPE-302--Native-Tooling-and-Python-Execution.md).

Run a packaging experiment before building a server. Produce a native
`hug --help` and an extension exposing a version handshake. Compare a
combined artifact with a single user install that resolves two version-matched
distributions. Verify feasible build tooling first. Measure compressed and
installed size, clean and cached installs, startup and mismatched versions.
Use the [uv benchmark distinction](https://github.com/astral-sh/uv/blob/main/BENCHMARKS.md)
between cold and warm caches. Record any extra build infrastructure.
Prefer the simpler working installation unless measurements justify a split.

Test an active virtual environment, a conflicting interpreter on PATH and
paths containing spaces. Require a native executable for static commands.
For an additional free-threaded CI lane, inspect the actual GIL state **after**
importing the worker and its dependencies. [CPython documents](https://docs.python.org/3/howto/free-threading-python.html)
that an extension can re-enable it. Follow [PyO3's guidance](https://pyo3.rs/main/free-threading.html)
before claiming support. Do not make this lane a prerequisite for first use.

## 5. Keep one-file projects portable

[Python inline script metadata](https://packaging.python.org/en/latest/specifications/inline-script-metadata/)
can declare Python and package requirements inside a script.
[uv](https://docs.astral.sh/uv/guides/scripts/) supports adjacent script
lockfiles. [marimo](https://docs.marimo.io/guides/package_management/)
uses inline requirements for portable notebooks.

Have Rust inspection describe declared requirements without changing any
environment. When the selected environment cannot satisfy them, name the
missing requirement and explain the fix. Keep dependency installation an
explicit developer operation. Leave locking and solving to existing tools.
Test a single file on a clean machine with no network and a missing package.
Docs and inspection must still work. No inferred dependency installation.

## 6. Measure waiting and overload

[Granian](https://github.com/emmett-framework/granian) exposes queue limits,
timeouts and overload responses. Add it as a comparison alongside the
existing FastAPI case. Hold the FastAPI application constant across servers
first, then compare Hug on equivalent work. This helps distinguish server
cost from framework cost.

Measure admission wait, Python execution and rendering separately. Expose
queue depth, refusals and completed requests. Use [OpenTelemetry HTTP
conventions](https://opentelemetry.io/docs/specs/semconv/http/http-spans/)
for optional traces. Label by route template, never by user-provided path
values or request bodies. Require no telemetry collector to run Hug locally.

**Test.** Saturate a small worker with controlled slow Python calls, mix in
fast requests and a static asset, then remove the load. Report queue p99,
refusals, peak memory and time to recover. Verify a rejected request never
starts later. Count timed-out writes with unknown outcomes separately.
Measure instrumentation overhead with export disabled and enabled.

## 7. Design for stale responses and interrupted writes

[htmx request synchronization](https://htmx.org/attributes/hx-sync/) documents
a race between field validation and form submission.
[marimo's lazy execution](https://docs.marimo.io/guides/reactivity/) shows a
useful alternative to automatically rerunning expensive or consequential work.

On submit, invalidate outstanding validation responses for that form.
A delayed error must not repopulate a field after a successful reset.
Allow expensive views to show a stale indicator and an explicit refresh.
A browser abort does not establish that a write was cancelled.

Test by committing a board post and dropping the response before the client
receives confirmation. The UI must distinguish an unknown outcome from a
known failure. Offer to reload the list. Never silently replay the POST.
For actions that need deduplication, let the application opt into a durable
operation ID stored with the write. A token held only in process memory
cannot cover a restart.

## 8. Turn the examples into a test suite

| Practice and precedent | Small Hug test |
| --- | --- |
| [trycmd](https://docs.rs/trycmd/latest/trycmd/) supports Markdown-compatible CLI snapshots. | Execute the curated shipping quickstart in CI. Check stdout, stderr, help and exit codes. Do not execute arbitrary Markdown during docs builds. |
| [Schemathesis](https://schemathesis.readthedocs.io/en/stable/) derives property-based tests from API schemas. | Run against the disposable shipping fixture. Independently assert the expected Python answer, explicit zero, missing weight and rejected extras. |
| [Playwright ARIA snapshots](https://playwright.dev/docs/aria-snapshots) describe the accessible tree. | Snapshot the name and role of each shipping control. Test focus and keyboard behavior separately, with scripts on and off. |
| [Loom](https://docs.rs/loom/latest/loom/) explores concurrent executions of modeled Rust code. | Model only admission, cancellation and worker replacement. A request cannot belong to two generations. Test real processes separately. |
| [SQLite crash testing](https://www.sqlite.org/testing.html) exercises interrupted updates. | Inject board failures before commit, after commit and during refresh. Assert durable rows and visible outcomes for each case. |

Do not derive the implementation, expected answer and tests solely from the
same description. Keep independent examples and human assertions. A shared
mistake can otherwise pass every adapter test.

## 9. Evaluate understanding alongside completion

In [a randomized study of developers learning Trio](https://www.anthropic.com/research/AI-assistance-coding-skills),
the AI-assisted group averaged 50% on an immediate quiz versus 67% without
AI. The completion-time difference was not statistically significant. This
was a particular unfamiliar library and task. It cannot predict the effect
of AI on experienced Hug users.

Add a short unaided follow-up to the [review exercise](HOPE-301--Human-Reviewable-Software.md).
Ask participants to predict the consequences of changing the shipping
default, identify the source of a field error and repair a stale form
reference. Compare ordinary help with explanations and a diff. Record correct
answers, elapsed time, wrong fixes and confidence. Repeat with a different
change the next day. Keep AI-assisted development trials separate.

## Sequence the work

Start with the wheel handshake, one correct CLI transcript and one static
diagnostic. Next implement the two shipping snapshots and compare them.
Repeat with a real runtime binding and test public output on the board.
Defer a custom package manager, editor server, distributed event system and
general-purpose diff language. If the checks and comparison do not improve
unaided reviews, revise their output before adding more commands.
