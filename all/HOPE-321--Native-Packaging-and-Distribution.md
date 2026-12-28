# HOPE 321 -- Native Packaging and Distribution

| | |
| --- | --- |
| HOPE: | 321 |
| Title: | Native Packaging and Distribution |
| Author(s): | Timothy Crosley <timothy.crosley@gmail.com> |
| Status: | Accepted |
| Type: | Standards Track |
| Created: | 24-Dec-2026 |
| Updated: | 28-Dec-2026 |

Part of the [Hug 3.0.0 roadmap](HOPE-300--Hug-3-Roadmap.md). Examples describe the intended interface.

## [Flutter application platform](HOPE-330--Flutter-Application-Rendering.md)

Package prebuilt Flutter clients separately from the headless Rust and
Python core. Test a matching pair, missing client and incompatible revision
without importing project code. Verify both application hosts without Qt or
a development SDK.

## One installation, native startup

The first deliverable is a compiler-free install in a clean virtual
environment. Start with a release-mode Rust executable that runs
`hug --help` without Python and a matching extension that performs a
version handshake in the selected interpreter. Include type information
and ordinary Python imports for the optional authoring API.

Test the [first steps](HOPE-331--Progressive-Complexity.md) in a fresh
environment with no IDE, project scaffold or test generator. Inspect
a file containing only the unannotated greeting offline. With the
selected renderer installed, open the named function and submit `Ada`.
Expect `Hello Ada`. If the renderer is absent, give a precise install command
before importing the application. Keep other installed commands working.
Verify that adding optional testing support leaves the function, ordinary
test selection and application startup behavior unchanged.

Measure a combined wheel against a single user install resolving separate
version-matched binary and extension distributions. Confirm the build
tool actually supports each candidate before choosing it. Prefer the
simplest successful layout. Keep interpreter-free startup for static
operations. Never download or replace a worker on a mismatch.

Record wheel size, duplicate code, installed bytes, build duration, cold
and cached installs and launch latency. Test active environments, different
interpreters on PATH, paths containing spaces and missing extension builds.
Show expected and actual versions, interpreter and a repair command.
Test a compiled user dependency. Only claim operating systems and interpreter
variants tested by CI. For free-threaded trials record the GIL state after
imports and test shared state independently.

Verify upgrades in a disposable environment, failed imports without worker
leaks and clean removal of installed commands. Keep source builds for
contributors. See [distribution research](Research-Development-Practices.md#4-resolve-the-distribution-risk-early)
and the [runtime](HOPE-302--Native-Tooling-and-Python-Execution.md).

## [First-Class Terminal Applications](HOPE-336--First-Class-Terminal-Applications.md)

Test terminal-only installation and compatibility independently of desktop binaries and display services.
