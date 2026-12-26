# HOPE 328 -- Using Existing Python Libraries

| | |
| --- | --- |
| HOPE: | 328 |
| Title: | Using Existing Python Libraries |
| Author(s): | Timothy Crosley |
| Status: | Accepted |
| Type: | Standards Track |
| Created: | 25-Dec-2026 |
| Updated: | 26-Dec-2026 |

## Start with software that already works

A developer who found a useful Python package should be able to explore
it, understand one function, try it and use it in an application. This is
a foundational Hug capability. The library stays independently useful.
For a supported call this needs no wrapper file, source changes, project
migration, AI or type stub package. If a function requires an object the
interface cannot construct, explain what is missing. Show how a small
Python wrapper can express the developer's choice of representation.

```sh
hug ui calendar
hug web colorsys
hug design statistics
hug design --web some_package
hug ui calendar.isleap
hug web math.sqrt
```

A module opens a searchable browser in the chosen interface. Show where
the module came from, submodules, public callables, documentation, input
evidence and unsupported cases. Open one level at a time. Preserve the
user's search and location when they return from a function. A qualified
selection opens the same details directly. Let a person enter 2024, try
isleap, see True and try another year.

## Find the right code

Keep [local discovery](HOPE-303--Function-Discovery.md) deterministic.
Explicit files stay local. A missing file never triggers an installed
package search. Distinguish a local function, local module, standard
library module and installed dependency. Expose collisions before
loading ambiguous targets. Offer an explicit origin choice. An unmatched
name or spelling suggestion cannot authorize an import. Preserve declared
export restrictions and private names. Show both the public name and
defining origin for aliases and supported re-exports.

Build a reusable catalog, module browser and callable selector for
applications, the command line and both studio hosts. Associate selections
with a trusted root, a qualified public name, defining origin and a
revision. Scope client identifiers to the current reviewed catalog.
Never turn browser input into an arbitrary interpreter, file path, module
import or expression. Request fresh review when the origin changes.

Static browsing reads files. It does not process executable search-path
configuration, instantiate classes, load extensions, import packages,
call providers, evaluate annotations or run code to discover members.
Prefer the Rust source parser. Use the selected environment's actual
standard library and dependency roots. Describe unsupported loaders,
dynamic exports and partial modules without hiding useful neighbors.
Bound traversal, linked modules and resources.

## Explain every suggested control

Start with the [ordinary local function](HOPE-331--Progressive-Complexity.md).
For an unregistered `greeting(name)`, `hug ui greeting` or `hug web greeting`
selects a temporary form that passes raw text for the simple required
parameter with no default. Preserve `007` literally.
This says nothing about which values an installed library expects.
Keep the library browser's explicit origin and trust steps even if a
function has the same name.

Use Python annotations first. Treat a literal default as evidence of
one value, never a declaration of the accepted input domain. Inspect matching
sibling stubs, optionally including typeshed, for additional evidence.
Show conflicts and alternatives for overloads. A stub never proves a
runtime object exists. Keep compiled callables usable through deliberately
trusted inspection when a signature is available.

Use deterministic suggestions from operations, comparisons, calls and
structured Google, NumPy or Sphinx documentation. Show why each suggestion
was made. For example, a remainder operation with 4 in calendar.isleap
suggests a numeric input. It cannot prove a year is an integer or define
a permitted range. Separate declarations, suggestions, explicit developer
choices and unknowns. Let developers correct a suggestion without editing
the library. A suggestion cannot silently become validation, authorization,
data exposure or permission to save or publish.

Do not probe a function with guessed inputs to improve a suggestion.
A documented example or observed exception cannot establish a
[business invariant](HOPE-332--First-Class-Invariants.md). Keep any
developer-authored tests in the consuming project, independently of
the library. Trust to inspect a signature or submit one call grants
no permission to generate or replay other calls.

## One reviewed call at a time

Before import explain that loading Python can execute code. A trusted
worker checks the selection and live signature, applies reviewed input
choices and preserves positional-only and keyword-only semantics. Stop
on incompatible signatures, different origins or unsatisfied access rules.
Refuse to strip a registered interface's guards. Apply the same public
input, output, error and resource rules as ordinary application tools.
Invocation requires a separate deliberate action. Browsing must never
register all functions as endpoints. Do not send live input to a service
or persist it for later use without an explicit application decision.

Both [studio hosts](HOPE-313--Visual-Interface-Authoring.md) can browse,
review, correct controls and drag a selected function into a user-owned
application. Under [application authoring](HOPE-325--Application-Authoring.md),
show the proposed import, typed binding, behavior, access, route and
publication decisions in the application diff. Keep library files
read-only. Save with conflict detection, undo and recovery. The resulting
application runs without the editor.

## Evidence before release

1. Browse calendar, select isleap and check a leap year and a non-leap
   year. Run a colorsys conversion and display its three returned values.
   Verify a compiled math.sqrt, including a domain failure.
2. Inspect a legacy unannotated normalize function. Explain suggested
   inputs, correct one, and use it without modifying its source. Count
   zero calls during inference and exactly one on submission. Contrast
   this with `statistics.mean`, where choosing how to supply the iterable
   belongs to the developer. Never guess a list by splitting text.
3. Install a nested fixture with an import marker, aliases, re-exports,
   a matching and conflicting stub, private names and unsupported inputs.
   Verify zero imports during browsing, typo handling and previews.
   After explicit trust verify the origin, calls and failures.
4. Run the same exercises on native and web, including both editor hosts.
   Verify back navigation, keyboard use, denial, stale selections, no
   sibling publication and reviewed reuse in a clean application.
   Measure cold and repeated searches in real trees.

[Adaptive application discovery and layout](HOPE-329--Adaptive-Application-Discovery-and-Layout.md) is foundational for private beta 1. Use the same import-free project model and preserve authored access boundaries across both applications and both studio hosts.
