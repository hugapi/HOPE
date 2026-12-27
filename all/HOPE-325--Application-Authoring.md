# HOPE 325 -- Application Authoring

| | |
| --- | --- |
| HOPE: | 325 |
| Title: | Application Authoring |
| Author(s): | Timothy Crosley <timothy.crosley@gmail.com> |
| Status: | Accepted |
| Type: | Standards Track |
| Created: | 25-Dec-2026 |
| Updated: | 27-Dec-2026 |

This is the shared application contract for [hug studio](HOPE-313--Visual-Interface-Authoring.md).
It follows [Human-Reviewable Software](HOPE-301--Human-Reviewable-Software.md).
A person who has never installed the editor should be able to run, test
and change the resulting Python.

## Renderer decision

[HOPE 330](HOPE-330--Flutter-Application-Rendering.md) selects Flutter for
desktop, mobile and browser applications and hug studio. Semantic HTML
remains first-class for websites, docs and progressive enhancement.

## From functions to a working page

Open a module containing ordinary shipping and packing functions. Select
shipping, place it on a new page and choose a route. Let the environment
handle the import, readable name, controls, binding and registration.
A first page might be the entire contents of a new file.

```python
import hug
from shipping import calculate_shipping


@hug.page("/shipping")
def shipping_page():
    return hug.column(
        hug.heading("Shipping"),
        hug.form(calculate_shipping, button="Get quote"),
    )
```

Save and run locally from the canvas. Add another page, compose several
forms and connect a successful write to a selected reader. Give repeated
instances distinct identities. Offer layout, grouping and refresh suggestions
with reasons. Never make a write a consequence of a read, preview or inferred
relationship. Keep submitted names, private dependencies, pagination,
retained fields and error behavior consistent with the ordinary runtime.

## From a canvas to business logic

Design a form and choose its names, types, required inputs, explicit
defaults and result. Offer a small function with an unmistakably unfinished
body. A blank field does not decide between omission, an empty string and
None. Ask only for meaning the developer has yet to express.

```python
def quote(*, weight: float, international: bool = False) -> float:
    raise NotImplementedError
```

Create the selected files on save. Open the implementation at the exact
source location through an editor adapter. Avoid shell interpolation.
Respect the user's editor and support copying the location. Watch edits in
the explicitly running development session. On a failed edit, keep the
last good source revision available for recovery. Mark any retained inert
preview as stale. Follow [the development server](HOPE-306--Local-Tools.md)
and keep the executable application unavailable until the error is fixed.
An old worker could still grant access the developer just revoked.
Keep watching, show the failure location and resume on a valid edit.
Never replay a write or regenerate an implemented body. Reconcile later
signature changes with all consumers.

## Shared responsibilities

1. Hug analyzes a revision of project sources and unsaved buffers without
   executing Python. Describe public functions, provenance, type and
   component choices, direct registrations, unresolved bindings and
   relationships. Sort deterministically. Never include sensitive defaults
   in suggestions. A name match is weak evidence. Show ambiguities.
2. hug studio captures explicit intentions and supports keyboard and pointer
   operations. Hug plans code from structured choices and exact input text.
   Return candidate files, source locations, inert layouts, diagnostics,
   affected references and review items. Equal inputs produce equal output.
   Applying a proposal twice must never duplicate an import or registration.
   Reuse the parser and renderer for new and existing pages.
3. Make ordinary Python the durable application. Avoid a parallel executable
   model, generated controller hierarchy, opaque identifiers or mandatory
   build step. Preserve unrelated code, encoding, comments, local formatting
   and line endings. Respect user-owned regions. For unsupported dynamic
   syntax, explain the boundary and offer direct navigation to source.
4. hug studio presents a readable summary and exact per-file diffs. Recheck
   the full input revision and destination before writing. Reject escapes,
   links to unexpected destinations, changed dependencies, name collisions
   and conflicting routes. Never overwrite an unrelated file. Stage related
   changes as one recoverable operation. Coordinate reload so a running app
   cannot observe a partly applied plan. Test interruption between writes,
   undo, redo, external changes and recovery after restart. Recovery must
   never silently overwrite newer work or replay application actions.

## Copy, move or share

A copied desk on a lending page may use the same loan action and reader
as the original. Give each placement a stable identity for submissions,
feedback, paging and refreshes. Review the event target for each copy.
Keep unrelated drafts and readers independent. Preserve existing keys
through moves. Show any changes to old cursor links or session feedback.

For shared content, keep one ordinary Python definition and use explicit
calls. A weekend shipping notice can appear on both the store and checkout
pages. Adding a reference should add a call. Changing the notice should
show the definition diff and previews of affected pages. Preserve access
checks on each page. When a reference cannot be resolved, distinguish
verified uses from unknown effects and leave unsafe edits to the author.

An initial display-only section can use a same-file function with no
arguments returning a literal group of text and headings. Treat every
call as Python execution at runtime. The source preview can describe that
restricted shape without invoking the function. Do not expand arbitrary
helpers, actions or queries to discover what they do.

A second placement can need a different opening day while sharing the
same card reminder. Accept required keyword-only `str` parameters used
directly as heading or text content. Keep each argument a named string
literal at its call site. A change to one day must show one placement
diff. A change to the shared reminder must show every verified audience.
Preserve the same access checks for both. Treat computed arguments as
opaque, never substitute application expressions in a preview, and bound
the size of expanded output even when a parameter is repeated.

## What requires a decision

[Public Python names](HOPE-317--Public-Data-Contracts.md) make candidates
discoverable. Show exactly which entry point will load which modules, each
route and method, submitted inputs, visible outputs, selected reader columns,
providers, authorization scope and side effects. Highlight missing guards,
unknown behavior, removed checks and increased exposure. Keep deliberate
choices explicit in source. Do not infer a permission from a component,
route, underscore, type, function name or another page. A protected page
must retain its guard when moved or copied unless separately changed and
reviewed. Treat application import as execution, including code at module
scope. Keep review, save, trusted local run and publication distinct.
A request to run locally grants no permission to deploy.

## Evidence for delivery

- From a directory with an untouched shipping module, create a page, save,
  run, submit both cases and add express shipping in an external editor.
  Verify the second change, broken annotation and recovery.
- Build the board from its functions. Exercise validation, persistence,
  selective clearing, focus, pagination and independent updates with two
  sessions. Add a second form and change a connection without losing a draft.
- Start with a blank canvas. Create typed stubs, implement a function in an
  editor and see the running application change. Rename an input, repair
  its dependencies and undo a saved change after reopening.
- Manage several pages sharing functions. Check route conflicts, public
  columns, hidden data, authenticated and denied requests, concurrent edits,
  interrupted saves and source-only maintenance after removing the editor.
- Compare unaided work against hand-written applications. Measure time to a
  working result, review accuracy, corrections, code owned, keyboard use,
  second and later changes and recovery. Publish reproducible limitations.
  A passing generator test alone cannot establish usability.

## Native and web parity

[HOPE 326](HOPE-326--Native-and-Web-Interfaces.md) requires both native desktop and browser interfaces for applications and hug studio. Share application decisions and verify each renderer independently.

## Review the smallest change

Apply [Progressive Complexity](HOPE-331--Progressive-Complexity.md)
to both directions of authoring. Show the smallest Python or TOML diff
that achieves the change. A caption needs no function stub. A reusable
function needs no route. A form needs no stored record. Separate display
review from consent to changes in access, persistence and effects. Do
not ask again about unchanged choices or infer any of them from layout.

Follow [First-Class Invariants](HOPE-332--First-Class-Invariants.md)
through a fictional log. Add a reader beside a writer, then link refresh.
Show which declarations constrain the edit and which checks actually run.
Verify a correction keeps identity and count, leaves unrelated rows alone
and rolls back on a failed state check. Report a committed write and a
failed read separately. Retry only the read. If exploring a shorter
failing sequence, require reviewed isolation and reset for each replay.
Redact the reproducer and confirm the expectation independently before
saving an example.

## Run what was designed

Support design and reviewed Run throughout the hierarchy. Resolve the
smallest valid enclosing context for a selection, show the exact target and
retain provider and route bindings. Verify a field on a protected route
under denial and a section used twice. An unresolved instance cannot fall
back to a public function.
See [Visual Application Authoring](HOPE-333--Visual-Application-Authoring.md).
