# HOPE 333 -- Visual Application Authoring

| | |
| --- | --- |
| HOPE: | 333 |
| Title: | Visual Application Authoring |
| Author(s): | Timothy Crosley |
| Status: | Accepted |
| Type: | Informational |
| Created: | 27-Dec-2026 |
| Updated: | 28-Dec-2026 |

## Start anywhere, keep going in either direction

Visual authoring is foundational to hug. A developer can begin with a
blank canvas, a sketch of one result, an existing Python module or a
working application. They can move between code and hug studio throughout
the life of the project. Every saved application runs independently of
studio. Every visual decision has a readable home in the project.

Consider an ordinary local module with the following functions.

```python
def activities() -> list[Activity]:
    return _activities


def create_activity(activity: Activity):
    _activities.append(activity)
```

Open the module in studio. Put a heading and a short instruction above
the creation form. Place recent activities alongside it on a wide screen
and below it on a phone. Choose a table for the wide view and cards with
a title, author and timestamp for the narrow view. Leave a public export
tool off both layouts. See the effects together while editing. Save and
run. Adding an activity once updates the visible result. The generated
timestamp appears in the result without becoming an editable input.

This should be worth opening studio for within five minutes. Measure the
time and the decisions required, including a second edit by hand. Keep
[ordinary functions](HOPE-331--Progressive-Complexity.md) sufficient for
this workflow. No page decorator, scaffold or generated Dart is required.

## One application, two starting points

* **Code first.** Open the same scope with `hug design .` or
  `hug design --web .` that `hug ui .` and `hug web .` render.
  Begin on the inferred or authored layout. Select visible elements in
  place. Preserve the surrounding screen while editing a small detail.
* **Studio first.** In an empty directory, arrange text, inputs, results
  and navigation. Try synthetic states before any Python exists. Bind
  existing functions or derive typed Python stubs from the selected
  controls. Review files, imports, declarations, effects, routes and
  registration before saving. Jump to the implementation in the chosen
  editor. Reflect external changes and identify unfinished logic before
  Run. A mock must never answer a real submission.
* **Continue either way.** Adding a component to a generated layout does
  not freeze the whole inferred tree. Promote a group to a reusable
  section or an authored page when useful. Preview the exact consequences
  before promotion. Preserve identities, connections and overrides.
  Editing an unrelated area must leave opaque Python and comments intact.

## Design and Run follow the selection

| Selection | Design | Run |
| --- | --- | --- |
| Project or app | Entry points, shared styles, pages and navigation | Launch the reviewed application at its chosen entry |
| Package or module | Membership, groups, order and responsive arrangement | Launch that scope with inherited settings |
| Page or route | Content, parameters and connections | Open that route with reviewed inputs and provider |
| Group, section or component | Definition or one placement, with affected uses listed | Exercise the chosen instance in its required context |
| Function or form | Controls, validation display and result | Run the eligible tool or its bound instance |
| Field, action or result | One control, state, mapping or view | Focus it in the smallest valid enclosing interaction |

Show a breadcrumb, the exact runnable context, dependencies, target and
whether the preview represents saved or draft content. Offer Preview,
Run selection and Run application distinctly. A field does not acquire a
standalone endpoint. If a real run requires a larger scope, parameters,
a save or credentials, explain why and let the developer choose. Refuse
unresolved contexts. Never silently jump to the root, strip a provider
or call a writer to populate a result. Recheck source, settings, access
and reviewed identity at launch. Require deliberate trust and submission.
Stop the managed run without losing the design or stopping unrelated apps.

## Choose what belongs

A public name makes a tool discoverable under the applicable source
rules. Membership controls what appears in a particular interface.
Neither grants permission, publishes an endpoint or revokes access.

* Automatic scopes admit newly eligible items and remember exclusions.
  Curated scopes include only selected items. Show what each mode would
  change before switching. Allow an intentional content-only screen.
* Keep excluded items available in studio for explanation and restoration.
  Never instantiate an excluded live control. A public function may still
  be selected independently where eligible or placed on another page.
  Show affected links and dependencies. Require resolution of broken
  connections before activation. Hiding a view cannot authorize reads.
* Identify definitions by qualified origin and placements by stable local
  identity. Reordering or relabeling preserves bindings. A rename, private
  replacement, ambiguous alias or missing module requires review before
  rebinding. Never widen a curated selection on failure.

## Compose freely

Arrange and resize rows, columns, stacks, grids, cards, groups, tabs and
reusable sections. Add labels, headings, paragraphs, help, icons, images,
links, buttons, dividers and fixed or flexible spacers anywhere appropriate.
Support wrapping, alignment, padding, proportions and min/max sizes. Show
overflow and reading order. Let authors drag, insert, nest, move, duplicate
and remove elements with equivalent keyboard actions and undo. Give each
copy independent placement state. Distinguish editing a shared definition
from detaching or changing one use.

Require meaningful image alternatives or an explicit decorative choice.
Use placeholders until an asset is deliberately selected for local preview.
Do not fetch remote assets, mount directories or publish files on open.
Preserve accessible names, contrast, zoom, focus and keyboard traversal.

## Design results as carefully as inputs

Offer a gallery appropriate to the declared shape. Begin with Automatic,
table, list, cards and grid. Support timelines, calendars, charts, compact
summaries, structured JSON, selection controls such as a dropdown feeding
another form and reusable custom views. Show why an option needs a time,
number, identity or label. Let the author map columns, order, titles,
subtitles, badges, icons, formatting, grouping and selection explicitly.
Explain incompatible shapes and stale mappings at the affected element.
Keep the previous valid design recoverable.

Every view consumes the same authorized projection, including JSON, search,
tooltips and accessibility text. Hiding a column is presentation only.
Two views of one snapshot need no extra read. Preserve pagination and
selection by identity where meaningful. Never imply a page is the entire
dataset. Do not infer a safe read from a return annotation alone.

Show and edit connections at their source and destination. Distinguish
passive snapshots, explicit reads and writes. Make refresh after success,
clear, retain, focus, prefill, confirmation and navigation reviewable.
Selection can fill a draft without submitting it. A failed refresh after
a committed action must offer a read-only retry. Switching layout, opening
studio or resizing must never dispatch application work.

## Compare outputs and override only the difference

Pin simultaneous previews with synchronized selection and independent
sizes and states. Compare desktop, tablet, iPhone and Android dimensions,
narrow and wide browsers, light and dark appearance and enlarged text.
Show empty, single, many, long, loading, invalid, denied, offline and failed
states using synthetic data or reviewed safe examples. Label simulations
and distinguish them from tested devices and live outcomes.

Keep editor host, output renderer, platform, available width and appearance
independent. A desktop editor can design a narrow browser view. A browser
editor can design a native view. Prefer a width rule when space is the
reason. Allow intentional target differences in content, membership,
layout, controls, result views and style without copying the application.

Resolve each property from automatic defaults through project, package,
module, page and nested placement. Within each scope apply shared values
then matching target overrides from general to specific. Reject ambiguous
ties. Explicit authored page settings retain final precedence under
[HOPE 313](HOPE-313--Visual-Interface-Authoring.md). Show the winning declaration and inherited value. Reset one property,
one target or the owned layout to inheritance. Test a parent edit through
both a local override and its reset. Target changes cannot alter validation,
data contracts, bindings, permissions or side effects.

Use shared design tokens and component styles for typography, colors,
spacing, shape and interaction states in Flutter. Offer scoped CSS for
semantic HTML websites with explicit review of assets and external loads.
Explain renderer-specific options. Never pretend CSS styles a Flutter tree.

## Save decisions, preserve ownership

Use the shared Rust description and planner for both studio hosts and
runtimes. Store sparse presentation changes in readable project TOML
alongside existing layout and function settings. Keep consequential
behavior in ordinary Python. Share a versioned contract before introducing
new syntax. No editor database, competing layout files or private runtime
required. Display the smallest exact diff, including affected uses and
separate decisions for exposure, storage, authority and effects.

Plan without imports. Never execute predicates, page factories or handlers
for previews. Keep drafts through external changes. Revalidate the whole
change, refuse stale saves, support comparison, grouped undo, redo and
interrupted-save recovery. Preserve unrelated bytes on reset. Explain
which source must be edited manually when a safe edit cannot be proven.

## Prove both directions

1. Run the activity exercise from code in both studio hosts. Compare
   wide and narrow previews, save, close studio and run both Flutter
   applications. Verify one write, fresh results and retained drafts.
   Reject invalid input without a write. Test a failing refresh separately.
2. Start empty in the other host. Build the equivalent interaction, replace
   a stub by hand and reopen in the first host. Add a page, reuse a section,
   change one placement and verify the other. Run every scope above,
   including a guarded placement with access denied.
3. Add a new public function in Python. Check automatic and curated
   membership, restore an exclusion and reset a phone override. Test a
   duplicate name, stale field, concurrent edit and interrupted save.
4. Use import and invocation sentinels, a private field and fictional
   fixtures. Verify no preview effects or disclosure. Test keyboard-only
   operation, long text and empty results. Record actual device coverage,
   elapsed time and remaining manual steps. Acceptance of this foundation
   describes the destination. Track delivered capabilities separately.

Related contracts include [visual editing](HOPE-313--Visual-Interface-Authoring.md),
[application authoring](HOPE-325--Application-Authoring.md),
[adaptive discovery](HOPE-329--Adaptive-Application-Discovery-and-Layout.md),
[rendering](HOPE-330--Flutter-Application-Rendering.md) and
[public data](HOPE-317--Public-Data-Contracts.md).

## Workshop review

Use the same record form in the saved application and the inert inspector.
Show generated columns without turning them into inputs. An existing-record
picker must open without real data or a plausible preselected ID. Exercise
the same public records as a table on desktop and cards at phone width.
Check target-specific label, spacing and display-only visibility changes
without triggering a lookup, resetting an input or changing a permission.
A destructive action needs visible warning text before its approval step.
Repeat the edit after a schema change and flag stale mappings explicitly.

## [Portable Persistence and Synchronization](HOPE-334--Portable-Persistence-and-Synchronization.md)

Show the provider, scope, effects and unknown policy without connecting. Compare synthetic pending, confirmed, conflict and failed states with distinct event, recording and sync times.

## [First-Class Data Modeling and Relationships](HOPE-335--First-Class-Data-Modeling-and-Relationships.md)

Expose link provenance, embedded values and unresolved access in both inert editors. Require review before changing storage.

## Collection uniqueness

Present [Unique](HOPE-332--First-Class-Invariants.md#unique-text-at-commit)
with its source alias, field, scope, comparison, null and archive behavior.
Differentiate synthetic collisions, pending writes and authoritative rejection.
Keep inspection storage-free. Source review cannot silently apply a migration.
Retain rejected text and focus the addressed field when available.

## [First-Class Terminal Applications](HOPE-336--First-Class-Terminal-Applications.md)

Edit terminal presentation and shortcuts as sparse target overrides. Compare 80×24 and 40×16, reset to inheritance, and verify reviewed launch and independent reopen in both hosts.
