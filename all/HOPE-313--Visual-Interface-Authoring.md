# HOPE 313 -- Visual Interface Authoring

| | |
| --- | --- |
| HOPE: | 313 |
| Title: | Visual Interface Authoring |
| Author(s): | Timothy Crosley <timothy.crosley@gmail.com> |
| Status: | Accepted |
| Type: | Standards Track |
| Created: | 24-Dec-2026 |
| Updated: | 28-Dec-2026 |

Part of the [Hug 3.0.0 roadmap](HOPE-300--Hug-3-Roadmap.md). Examples describe the intended interface.

## Renderer decision

[HOPE 330](HOPE-330--Flutter-Application-Rendering.md) selects Flutter for
desktop, mobile and browser applications and hug studio. Semantic HTML
remains first-class for websites, docs and progressive enhancement.

Use one Flutter editor across desktop and web. Reuse the actual form
controls in inert mode. Verify a reviewed edit survives reopening on the
other host and running without the editor installed.

## Let people see and change inferred decisions

hug studio is Hug 3's first-class, optional visual development environment.
Start with `hug design calculate_shipping`. A developer can install, build,
run, test, review and maintain the same application without the editor.
Opening a project requires no scaffold, account, network service or AI.

Hug owns discovery, descriptions, component semantics, binding, diagnostics,
presentation validation, inert rendering and the launch contract. hug studio
owns the visual workflow, adapters, draft history, diff and explicit save.
Ship the editor as the separate `hug-studio` distribution. The `hug design`
command launches `hug_studio` only after checking the selected interpreter
and the handoff protocol. Keep the core wheel usable by itself.
A missing editor should give local installation
guidance and leave every other command usable. A project chooser must
preserve ambiguity and private-name rules from ordinary discovery.

The [composition model](HOPE-309--Composable-Interfaces.md) is shared.
Use the same metadata for controls and their property editors. Label
unresolved and read-only decisions honestly. Never infer a writable
page tree by executing a Python page factory.

## Build and manage an application

A developer can open a project, drag ordinary Python functions onto a
canvas, compose components, connect their behavior, review the proposed
application, save it and run it locally. Offer the same operations by
keyboard. hug studio takes care of file creation, imports, bindings, route
registration and repetitive wiring. A draft alone does not finish the task.

Treat pages as first-class project items. Create, rename, move, duplicate
and remove them. Change routes, integrate and replace functions, arrange
components, select public data and manage success connections. Show affected
references, access rules and registrations before a change. Removing a
page must preserve business functions and stored data. Allow a developer
to undo a saved change, recover an interrupted operation and reopen a
project another person has edited. Aim for ordinary, independently
maintainable Python throughout.

The reverse journey starts with a design. Create typed Python functions
from selected controls, open the implementation point in the developer's
chosen editor and refresh the running local app after a valid save.
Keep implemented bodies intact on subsequent visual changes. Distinguish
unfinished operations from working ones. Never simulate a successful write.

Explore deterministic application proposals from existing modules, including
control choices, layout, relationships and reactive connections. Explain the
evidence for each suggestion and what remains unknown. Make the entire
workflow useful offline without AI. Follow the [shared authoring contract](HOPE-325--Application-Authoring.md)
for source planning, review, execution and recovery.

## First session

The default is the native editor. Use `hug design --web` for the
browser editor. Choose the application renderer separately for each
trusted run. Either editor can launch `hug ui` for desktop or `hug web`
for a local browser. Show the chosen renderer and destination in review.
Never substitute a broader development server for a failed page launch.
Both editors share this workflow.

1. Resolve the local target using [function discovery](HOPE-303--Function-Discovery.md).
   Open an inert preview with a searchable component list, a tree and a
   property panel. Selecting a field in the tree highlights it in the preview.
2. Show the current control, where its type and label came from, and which
   properties are editable. Use checkboxes for boolean properties, numeric
   controls for dimensions and selectors for enumerated choices.
3. Rename the Weight label to Weight (kg), move International below a hint,
   and change the submit caption. Preview with synthetic inputs and sample
   output. Preview never invokes a handler, loads a live table or saves data.
4. Show a diff, allow undo and require an explicit save. Reopen the design in
   a text editor and verify the same result through the normal renderer.

## A possible saved representation

For `file.py:calculate_shipping`, try an optional sibling `file.hug.toml`.
Scope overrides to the target. Persist only differences from inferred defaults.

```toml
[calculate_shipping]
button = "Get quote"
order = ["weight", "international"]

[calculate_shipping.fields.weight]
label = "Weight (kg)"
hint = "Include packaging."
```

For pasted spreadsheet data, `rows = 8` on a plain string field requests
a multiline editor. Allow 2 through 40 visible rows. Reject the override
if the field becomes a number or a choice. A function-level
`wrap_result = false` preserves text columns with keyboard-accessible
horizontal scrolling. Test a leading blank line, quotes, tabs, literal
markup and a narrow viewport. Browser line-ending normalization still
applies. These display choices do not authorize file access or raw HTML.

Apply inferred defaults first, then saved overrides, then explicit authored
page settings. Show the winning source in inspection. A UI-only label cannot
rename the command flag, convert units or change validation. Only allow
declared presentation properties. Reject code, event handlers, credentials,
access rules, paths to arbitrary imports and unknown keys. For ordinary function presentation edits, leave Python untouched.
Never serialize a live widget tree.

If `weight` becomes `mass`, report the stale key and location. Offer to
remap or discard it. Keep the original file untouched until the developer
chooses. Never silently hide a required field. Detect concurrent file edits
before saving.

## Edit an explicitly selected page

A developer can choose a particular `@hug.page` and opt into editing its
literal layout calls in Python. This is a separate workflow from changing
a generated function's presentation. For example, move a heading within
a literal `hug.column`, or edit the caption on an existing form.

- Identify supported expressions from source without importing the project.
  Show the exact source location and operation. Leave dynamic expressions,
  unsupported syntax and ambiguous targets read-only. Keep every unrelated
  byte intact, including comments, formatting, encoding and line endings.
- Keep presentation changes separate from explicit application operations.
  A layout operation cannot change a route,
  authorization condition, callable binding, exposed columns, validation,
  storage or effects. Never move a control across a conditional or other
  access boundary. Require the developer to edit behavior in code.
- Show an exact Python diff and an inert preview before an explicit save.
  Reparse the proposed file. Reject edits outside the selected layout.
  If source or companion settings changed, stop and show the conflict.
  Never regenerate the module from a tree or run a formatter over it.
- Test undo, failed and interrupted saves, a concurrent text editor,
  mismatched revisions, repeated controls, protected pages and a second
  edit after reopening. Compare the original and resulting source and
  exercise normal page behavior independently of the editor.

The restrictions on layout edits do not prevent a developer from deliberately
changing behavior through an application operation. For example, reconnect
a table to another form only after showing which read will follow which
successful action. Use the wider review and recovery checks in HOPE 325.

## Review each capability

Start with [inspection](HOPE-306--Local-Tools.md) and a hand-edited override
fixture. Test preview with a writer that raises if called. Save and reopen,
then delete the override and confirm the original interface returns. Compare
the CLI, JSON schema and Python signature before and after. Require these checks before making a property editable.
Exercise repeated layout work on the board before enabling page layout
editing. A successful standalone form rehearsal does not establish a
need for a page editor. Repeat on the other example applications and
record the second edit, recovery, keyboard use and review cost.

The commitment covers hug studio and its integration. Scope each new
capability using evidence. Keep unsupported edits read-only. Review the
diff against the actual saved text, preserving comments and unrelated
targets. Refuse to overwrite concurrent changes to either the source or
its companion. Check malformed input and interrupted saves. Confirm that
the saved result renders through Hug without the designer installed.
The exact storage format and adapter protocol can evolve together.

The palette follows [public data contracts](HOPE-317--Public-Data-Contracts.md). Reject an override that selects a private member. Reuse [editor diagnostics](HOPE-324--Editor-Integration.md).

## Native and web parity

[HOPE 326](HOPE-326--Native-and-Web-Interfaces.md) requires both native desktop and browser interfaces for applications and hug studio. Share application decisions and verify each renderer independently.

## Working examples

Follow [HOPE 327](HOPE-327--First-Class-Examples.md) in both editor hosts.
Show origin and eligibility, let a developer load a reviewed example into
a draft stub without running it, and repair stale cases with the same
diff, conflict detection and undo as other edits. Keep simulated results
separate from explicit disposable runs.

[Using existing libraries](HOPE-328--Using-Existing-Python-Libraries.md) is foundational. Browse public modules without importing them. Review the selected callable and input evidence before trusted use. Keep dependencies read-only.

[Adaptive application discovery and layout](HOPE-329--Adaptive-Application-Discovery-and-Layout.md) is foundational for private beta 1. Use the same import-free project model and preserve authored access boundaries across both applications and both studio hosts.

## First edit before composition

Exercise [Progressive Complexity](HOPE-331--Progressive-Complexity.md)
in both hosts. Open `greeting(name)` by name with no annotations, settings,
generated stub or page. Show an inert text control, its provisional
origin and unknown Python type. Change just its label. Review one override,
save, reopen elsewhere, then add a second input in Python. It should
appear automatically. Refuse a stale save against the older preview.

Reset the label to its inherited value. Remove only the owned override
and any now-empty table it introduced. Remove an editor-created file
only when ownership is known and no other content would be lost. Keep
comments, unrelated bytes and unfamiliar settings intact. Offer exact
undo and show the effective label after reset.

For [each rule](HOPE-332--First-Class-Invariants.md) show its source,
scope, phase and enforcement per adapter including direct Python. Mark
hints, unsupported representations and unchecked behavior distinctly.
An opaque predicate stays inert on open. Offer navigation to its source
without translating it into a second validation rule. A broken output
promise must never put the user into a loop correcting valid input.

## Design the running scope

Open directly on the composed or inferred canvas. Synchronize selection
across the tree, property inspector and pinned previews. Support keyboard
placement, result galleries and an explicit choice between editing one
instance and all uses. A blank canvas accepts content before a function
exists. Verify that both hosts can edit the same module without creating a
page.
See [Visual Application Authoring](HOPE-333--Visual-Application-Authoring.md).

## [First-Class Terminal Applications](HOPE-336--First-Class-Terminal-Applications.md)

Compare inert terminal and graphical previews side by side. Expose focus order and truncation before a reviewed Run.
