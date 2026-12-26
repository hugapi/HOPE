# HOPE 303 -- Function Discovery

| | |
| --- | --- |
| HOPE: | 303 |
| Title: | Function Discovery |
| Author(s): | Timothy Crosley <timothy.crosley@gmail.com> |
| Status: | Accepted |
| Type: | Standards Track |
| Created: | 24-Dec-2026 |
| Updated: | 26-Dec-2026 |

Part of the [Hug 3.0.0 roadmap](HOPE-300--Hug-3-Roadmap.md). Examples describe the intended interface.

## Find the function I named

A developer remembers `calculate_shipping`. They should be able to run
`hug ui calculate_shipping` from the project root even if the function
lives in `file.py`. Renaming the file should leave that command working.

All [local tools](HOPE-306--Local-Tools.md) share one resolver. Its output
for a named function is a source location and a name. Only a trusted
launch loads the selected module. Both `hug ui greeting` and
`hug web greeting` can select a public `def greeting(name)` by name.
Record the missing annotation separately
from the [local text control](HOPE-305--Python-Type-Mapping.md#where-inference-stops).
An explicitly unsupported annotation still needs an adapter.

## What counts as a target?

| Spelling | Meaning |
| --- | --- |
| `calculate_shipping` | Find a unique public top-level function below the working directory. |
| `file.py:calculate_shipping` | Look only in this file. This works even if a full scan would fail. |
| `reports.shipping.calculate_shipping` | Match a local module path relative to the working directory, including package initializers. |
| `file.py` or `.` with `ui` or `web` | Open the [adaptive application](HOPE-329--Adaptive-Application-Discovery-and-Layout.md). Honor authored pages and browse unfamiliar modules without importing the tree. |

Resolve explicit paths first. Never silently fall back from a missing path to
another module. A bare name uses exact Python spelling. A CLI alias like
`calculate-shipping` belongs to a registered command. It cannot change which
Python function a bare name selects.

### Scan without running the project

1. Use the current directory as the root. For local scans, do not walk up to a repository
   parent or search installed packages. Skip hidden entries, virtual
   environments identified by `pyvenv.cfg`, `__pycache__`, `node_modules`,
   `build` and `dist`. Do not follow symlinks in a scan.
2. Read Python source with its declared encoding. Parse the module body in Rust
   without starting Python. Index public, direct `def` and `async def` declarations. Keep path,
   line, name, signature text and the first docstring line. Do not import
   packages, evaluate annotations, run decorators or calculate defaults.
   Skip imported aliases, nested functions, methods and conditional definitions.
   Apply the [module export rules](HOPE-317--Public-Data-Contracts.md#module-discovery)
   before indexing. A literal `__all__` narrows defaults, even when empty.
   Only local `run` and `inspect` allow private helpers by explicit file and
   symbol. A private file path alone never authorizes UI or HTTP exposure.
3. Sort by relative path and line. Surface unreadable or malformed files.
   An incomplete scan cannot establish uniqueness. Offer an explicit file
   command. A syntax error in another file should never block that command.
4. For a unique match print the chosen source location to the local UI
   terminal. Keep `run` stdout reserved for the result. Never use whichever
   match the filesystem happened to return first.

### More than one match

```text
$ hug ui calculate_shipping
Which calculate_shipping?
  1  file.py:1              Calculate the cost of shipping a package.
  2  reports/rates.py:34    Estimate next year's shipping budget.
Choose 1 or 2, or use hug ui file.py:calculate_shipping
```

Prompt only for interactive `ui` with a terminal. All other ambiguous
commands print explicit alternatives to stderr and exit 2 without importing
anything. Zero matches give the searched root and a spelling suggestion.
Never execute a suggestion automatically. Two definitions in the same file
are ambiguous even with a path. Ask the author to give them distinct names.

## Loading is an explicit boundary

`inspect` and `docs` use source facts by default, including for a project
[documentation site](HOPE-314--Project-Documentation.md).
Mark unresolved annotations or computed defaults as unknown. Redact default
expressions except supported public scalar defaults. Never call `eval`.

`ui`, `web`, `run`, `serve`, `dev`, `test` and explicit `inspect --runtime`
execute trusted project code. Importing even
one file can run top-level statements, package initializers, decorators and
transitive imports. Say this in help. Load package files by qualified name
to preserve relative imports. Use a private module name for standalone files
so the main guard stays inactive. Check the loaded source path against the
selection and require a callable with an inspectable signature. On a mismatch
stop with the expected and actual location. Never try the next candidate.

Pass the selected callable to the [function description](HOPE-304--Function-Description.md).
Build an isolated app for this command. Other decorations in the module
must not publish sibling functions, pages, static directories or debug routes.
Reject conflicting requirements, such as an unavailable authorization
dependency, instead of silently bypassing them.

## Cost and correctness

Use a shared corpus to compare the Rust parser's locations and names with
Python's `ast` in development tests only. Cover encoding declarations,
decorators, multiline signatures and async definitions. Report unsupported
syntax explicitly. Keep sorted results deterministic under parallel scans.

Start with a fresh scan. Measure it before adding a persistent cache.
An explicit file should cost one source read for resolution. A long-lived
picker can reuse parsed records, invalidating them on create, edit, delete
or rename. Pin the selected path during reload. If it disappears, stop
serving it and ask the user to select again.

Test a tree containing two namesakes, a decorated async function, an imported
alias, an invalid file and a module that writes a marker at import. Check
that inspection, ambiguity and picker cancellation never create the marker.
Check that an explicit target still works, relative imports resolve, and
adding a second match invalidates a previously unique lookup.

**Existing libraries are foundational.** Follow [HOPE 328](HOPE-328--Using-Existing-Python-Libraries.md)
for explicit catalog roots, public aliases, standard library and installed
package selection. Preserve local file semantics and source-only browsing.
Never load a module just because its name resembles a missing target.
Automatic project-wide serving and class construction remain out of scope.

[Adaptive application discovery and layout](HOPE-329--Adaptive-Application-Discovery-and-Layout.md) is foundational for private beta 1. Use the same import-free project model and preserve authored access boundaries across both applications and both studio hosts.
