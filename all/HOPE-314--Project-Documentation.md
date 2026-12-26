# HOPE 314 -- Project Documentation

| | |
| --- | --- |
| HOPE: | 314 |
| Title: | Project Documentation |
| Author(s): | Timothy Crosley <timothy.crosley@gmail.com> |
| Status: | Accepted |
| Type: | Standards Track |
| Created: | 24-Dec-2026 |
| Updated: | 26-Dec-2026 |

Part of the [Hug 3.0.0 roadmap](HOPE-300--Hug-3-Roadmap.md). Examples describe the intended interface.

## Finding the guide and the function together

A developer writes a shipping calculator and a short README explaining
which weight to enter. A colleague should find the instructions, parameters,
example command and constraints in one place. A separate docs project or
running application should be unnecessary.

```text
$ hug docs calculate_shipping
# calculate_shipping
Calculate the cost of shipping a package.

weight           float   required
international    bool    default False

$ hug docs .
$ hug docs . --build site
```

A single symbol prints Markdown to stdout. A directory opens a loopback
preview of a searchable documentation site. `--no-open` prints the URL
without opening a browser. `--build DIR` writes a standalone static site
and exits. None of these commands registers routes in the user's application,
runs examples or publishes files.

## A project can start with one file

Start with the unannotated `greeting(name)` from
[Progressive Complexity](HOPE-331--Progressive-Complexity.md). Show that
the form offers text and that the Python type is unspecified. Add a
docstring and see it in the reference without configuring a site. Add
`times: int = 1` and confirm the original one-argument example still
works. A guide, a README and a theme can each wait until needed.

Grow the project to this fixture, then remove everything except `file.py`
and verify its reference still builds at the same address.

```text
README.md
docs/
    1.-shipping.md
    2.-refunds.md
file.py
```

1. Use README as Home. If absent, generate an index of guides and public
   symbols in memory. Keep nested guides grouped by directory. Sort numbered
   prefixes numerically and strip them from display labels. Preserve stable
   links when a title changes. Report colliding paths and broken local links
   with the referring file and line.
2. Use [function discovery](HOPE-303--Function-Discovery.md) to produce
   reference entries keyed by module and symbol. Keep both namesakes in a
   project index. Only a single-target request needs disambiguation.
   Render docstring Markdown, examples, required arguments, annotated types
   and CLI spellings. Distinguish inferred usage from declared bindings.
   Never advertise a hypothetical endpoint as live.
3. Put guides and reference entries in the same local search index. Link
   from a guide with `[Calculate shipping](../reference/file/calculate_shipping/)`
   in the fixture's Markdown source. Resolve against the logical source tree,
   then rewrite for the selected output path. Keep ordinary navigation usable
   without scripts. Include assets locally so the export can be served offline.
4. Only include README, guides inside `docs/`, referenced local assets under
   the allowed roots and selected public definitions. Skip symlinks and build
   output. Escape raw HTML, reject executable links, omit source bodies and
   redact sensitive defaults. Never copy the source tree. Public names alone
   cannot establish publication intent. Review the export before sharing it.

## Explain the limits of the evidence

Keep a worked example distinct from a public
[invariant](HOPE-332--First-Class-Invariants.md). A quote for ten units
does not imply a minimum weight. Show the minimum only when the author
declares it. Give its scope and enforcement point when known. An opaque
check inside a handler stays unresolved. Never evaluate predicates,
access providers or storage queries to complete the reference.

Change only the declared minimum and rebuild. The public field guidance
must change without rewriting the example's expected price. Report an
incompatible example for review when the conflict can be determined
statically. Check that the export and search index contain neither
private rule inputs nor rejected values from a live session.

## Configuration should explain itself

Honor optional project settings without requiring package metadata.

```toml
[tool.hug.docs]
title = "Shipping tools"
guides = "docs"
modules = ["file"]
```

Explicit options win over project settings, then inferred defaults. Read
configuration as data. Never execute setup files or plugins. Explain the
selected root, guides, modules, exclusions and origins with `hug docs . --explain`.
Allow the same build operation in Python, for example
`hug.docs.build(".", output="site")`. Both paths use the same Rust plan and renderer. The CLI needs no interpreter.
Keep programmatic return values separate from CLI progress messages.

## Preview and export

Watch only inputs. Build in a temporary location and switch to a complete
generation after validation. A bad edit leaves the last good preview visible
with a prominent stale notice and a diagnostic. A successful edit clears it.
This is appropriate for static reference pages. Executable app reloads stop
serving stale code. Refuse an existing export destination, even if empty,
and never remove an arbitrary directory. Copy no preview controls, local
absolute paths or application tokens into the artifact.

## The installed manual

A developer who installed a wheel on an offline machine should be able to
read the same examples as someone working from the matching source tree.
Run `hug docs --manual` from any directory. Support the same `--no-open`
and `--build DIRECTORY` options as project documentation. Keep plain
`hug docs TARGET` and `hug docs .` for the developer's own code.

The installed manual uses a reviewed set of versioned inputs and the
ordinary documentation renderer. Never scan the current project, import
Python or fetch documentation to fill a gap. Include a self-contained
shipping example and the complete board listing. Identify exercises
requiring additional dependencies or a source checkout.

Compare the entire export, including search data, with the matching
source build. Test with a broken project configuration and no working
Python executable. Check keyboard navigation and script-free reading.
Measure the wheel size impact alongside the [packaging checks](HOPE-321--Native-Packaging-and-Distribution.md).

## Acceptance tests

Build twice into fresh directories and compare file contents, including the
search index. Test nested guides, two functions named `calculate_shipping`,
a private helper, missing README, an unresolved decorator, a broken link,
an import-time marker and an unavailable dependency. Assert zero imports
of project code and zero network dependencies. Rename an argument. Search,
reference and CLI help must agree after one rebuild. Verify that an existing
destination and the source tree stay untouched on failure.

## What Portray taught us

Portray merges authored Markdown and generated references in a temporary
workspace, offers preview and export, and exposes its tools through Python
and a thin CLI. Keep these behaviors. Select a renderer on output quality,
startup and portability. No particular Markdown engine, theme system, site
generator or hosting provider is required. See [source notes](Prior-Art.md#portray).

Apply [module exports and public fields](HOPE-317--Public-Data-Contracts.md) before generating reference entries, examples and the search index. Test an empty `__all__` and nested private fields.
