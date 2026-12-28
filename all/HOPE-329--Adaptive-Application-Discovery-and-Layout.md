# HOPE 329 -- Adaptive Application Discovery and Layout

| | |
| --- | --- |
| HOPE: | 329 |
| Title: | Adaptive Application Discovery and Layout |
| Author(s): | Timothy Crosley |
| Status: | Accepted |
| Type: | Standards Track |
| Created: | 25-Dec-2026 |
| Updated: | 28-Dec-2026 |

## Renderer decision

[HOPE 330](HOPE-330--Flutter-Application-Rendering.md) selects Flutter for
desktop, mobile and browser applications and hug studio. Semantic HTML
remains first-class for websites, docs and progressive enhancement.

Use the reviewed section order and membership from the same Rust model on
Flutter desktop and web. Preserve drafts when filtering the navigation list
and resizing. Never construct live forms for hidden or excluded names.

## Open the application

This foundational requirement comes from the first private beta walkthrough.
Start with the [unannotated greeting](HOPE-331--Progressive-Complexity.md).
`hug ui greeting` or `hug web greeting` deliberately selects that ordinary
local function for raw text. The catalog keeps the annotation unknown.
Opening the directory must not silently opt every unannotated helper
into that mode. Explain how to select a function by name or add a type.

Once a file has several eligible tools, let the developer run it without
writing an application shell or choosing a function in the terminal.
For example, save these two functions in `file.py`.

```python
def calculate_shipping(weight: float, international: bool = False):
    """Calculate the cost of shipping a package."""
    return weight * (4.50 if international else 1.25)


def sum(number1: int, number2: int) -> int:
    """Adds 2 numbers together"""
    return number1 + number2
```

`hug ui .` opens one native window. `hug web .` opens one local browser
application. Both forms appear immediately when they fit. Submit 10 in
Weight, then 12 and 8 in Sum. The answers 12.5 and 20 and the inputs
remain available together. Turn on International and submit again.
The price changes to 45 and the sum remains 20. Reflow, navigation
and filtering preserve drafts, results, validation state and focus
within the session. No generated Python or mandatory configuration.

## One description, four hosts

Discovery produces an ordered tree of groups, identities, provenance,
signatures, summaries, field and result evidence, eligibility and reasons.
Use project-relative paths and qualified names. Library identities also
distinguish selected roots and export paths. Never rely on position or
a bare label. Preserve explicit group and registration boundaries.

Use a shared deterministic layout decision. One eligible tool gets a form. Small
sets can stack or share a responsive grid. Consider control complexity,
description length, relationships, available space, explicit preferences
and hierarchy. Related groups may use tabs. Larger sets need searchable,
collapsible navigation with breadcrumbs, keyboard traversal and a visible
current selection. Explain which settings and facts determined the layout.

Apply this to files, directories, modules, packages and API groups.
Traverse large trees lazily. Search names, paths, signatures and docs.
Show distinct paths for collisions, identify re-exports and explain
unsupported functions. Retain direct selection. AI, favorites and usage
history must remain optional.

## Authority and effects

Static discovery, search, editing and previews never import a project or
run a handler. Starting a trusted app can import its selected code. Never
import a whole tree to populate navigation. Keep unfamiliar modules behind
explicit trust. Recheck identities and bindings at runtime. Authored pages,
providers, exposure, access and publication choices take precedence.
Private names remain excluded. Never detach a guarded action from its
provider. Discovery grants no authority and publishes no API or route
per callable. Require deliberate submission and isolate session state.
Never repeat effects on resize, navigation, recovery or refresh.

An example can explain an input. A declared [invariant](HOPE-332--First-Class-Invariants.md)
can explain a rule. Neither makes a helper an application action. Never
generate inputs or invoke checks to choose layouts, rank tools or fill
empty states. Keep test helpers out of automatic navigation when they
are declared solely for testing.

## Edit the same application

`hug design .` and `hug design --web .` start with the same generated
overview. Drill into project, package, module, function, input and result
by pointer or keyboard. Preview changes without running code. Show
inherited defaults and their origin. Override layout, grouping, order and
visibility and reset to automatic. Hiding an item does not change access.
Keep existing form settings. Save minimal, reviewed TOML separately from
ordinary Python. Show exact diffs, detect conflicts and support undo,
recovery and reopening. New eligible functions join automatic groups
without erasing prior choices.

## Private beta acceptance

1. Verify both forms in both application hosts after success, invalid
   input, switching and resizing. Compare saved changes, undo and reset
   from both editors. Check that the Python bytes are untouched.
2. Use a nested fixture with name collisions, a re-export, an unsupported
   callable, a protected route and an import sentinel. Demonstrate lazy
   browsing, keyboard search, deliberate invocation, denial and per-level
   overrides across all four hosts. Check stale edits.
3. Deliver matched packages through the existing private beta updater.
   Retain personal edits and the previous working pair. Measure cold
   discovery and navigation separately from application imports.
4. Add the unannotated greeting to the two-tool file. Keep the typed
   tools usable and the raw-text option explicit. Submit `007` through
   the named launch and check for `Hello 007`. Add `name: str` and
   reopen. The newly eligible form can join automatic layout without
   creating an endpoint or calling any of the three functions.

## Choose automatic or curated membership

At each design scope, retain automatic discovery with explicit exclusions
or select a curated set. Show omitted items for restoration in studio.
Support a deliberately empty set, including a content-only module. Never
treat an empty curated set as automatic. Add a public tool and prove that
only eligible automatic scopes admit it. Verify independent named access
under existing rules.
See [Visual Application Authoring](HOPE-333--Visual-Application-Authoring.md).

## [First-Class Terminal Applications](HOPE-336--First-Class-Terminal-Applications.md)

Resolve visible membership before terminal layout. Reflow in cells without changing active readers or invoking a hidden action.
