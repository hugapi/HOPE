# HOPE 309 -- Composable Interfaces

| | |
| --- | --- |
| HOPE: | 309 |
| Title: | Composable Interfaces |
| Author(s): | Timothy Crosley <timothy.crosley@gmail.com> |
| Status: | Accepted |
| Type: | Standards Track |
| Created: | 24-Dec-2026 |
| Updated: | 28-Dec-2026 |

Part of the [Hug 3.0.0 roadmap](HOPE-300--Hug-3-Roadmap.md). Examples describe the intended interface.

## A page can use a tool without taking it apart

A shipping estimate can start as a [standalone form](HOPE-307--Browser-UI.md).
Adding a second independent tool needs no page. Let
[discovery](HOPE-329--Adaptive-Application-Discovery-and-Layout.md) offer both.
The first reason to author this page is to put the calculator beside the
shop's instructions at a chosen address. The function still owns its
parameters, validation and result.

```python
import hug
from file import calculate_shipping


@hug.page("/help")
def help_page():
    return hug.column(
        hug.heading("Shipping"),
        hug.text("Weigh the package after wrapping it."),
        hug.form(calculate_shipping, button="Get an estimate"),
    )
```

This returns a description of a page. Building the description never calculates
a quote. The standalone form and embedded form must accept the same arguments
and report the same errors. Neither creates a public JSON API.

Apply [Progressive Complexity](HOPE-331--Progressive-Complexity.md) one
placement at a time. Override the button here, change the function's default
and verify both forms pick up the new default. Remove the button override
and recover the current inferred label. Removing this page leaves the
original tool usable. No step requires copying its fields or adopting a
site, a store or a project template.

## Smallest useful vocabulary

| Expression | Purpose |
| --- | --- |
| `hug.column(*children)` | Stack children in reading order. |
| `hug.row(*children)` | Lay out related children side by side when space allows. |
| `hug.heading(text)` | Name a page or section. |
| `hug.form(function, ...)` | Describe an action, its fields and its result. |
| `hug.table(reader, columns=..., ...)` | Present public fields from a read operation. |

Use ordinary functions to build reusable pieces. Avoid requiring controller
classes. A page returns a component tree, trusted markup, escaped text or a
template context according to the [website contract](HOPE-308--Websites.md).
Adapters can supply custom components without extending the function binder.

## Identity and dispatch

Give each interactive instance a key local to its parent. Use the callable's
name when unique. Require distinct explicit `key=` values for repeats or
dynamic collections. Never key by list position. When the same form appears
twice, isolate its errors and values. Give each control a distinct identity
in the [application renderer](HOPE-330--Flutter-Application-Rendering.md)
and a unique ID in HTML.
Reject duplicate keys and links to components outside this page before rendering.

Build the tree for the current user. On submission rebuild the same authorized
description, match the key path and bind only the target form's fields. A
missing or changed target requires a reload. Never import a name supplied
in a request. Reserve framework routing and CSRF metadata outside the
function arguments. A component may narrow the page's access rules. Recheck
both rules on direct reads and actions. A denial ends dispatch.

## Public tables and pagination

```python
def history(reader):
    return hug.table(reader, columns=["created", "text"], page_size=20)
```

For a small sequence, slice locally. A paged reader accepts keyword arguments
`cursor` and `limit` and returns `hug.Page(items, next_cursor=...)` or an
adapter implementing those two attributes. Start with `cursor=None`. A
missing continuation means the end. Pass the declared page size to the
reader with a server-side bound. Never infer a total by exhausting an iterator.
Reject invalid cursors. Preserve separate cursor state for each table.
Render ordinary navigation links that work without scripts.

The reader is responsible for authorized rows. Apply the
[public projection](HOPE-317--Public-Data-Contracts.md) before the table
chooses columns. Omitted columns default to public declared fields. Reject
private column names. The table selects
and escapes the listed columns before emitting HTML or partial responses.
Do not embed the original rows as hidden JSON. Missing fields are configuration
errors. Never call arbitrary methods named by a column. Defer full-text search,
sorting and charts until readers can advertise the operations they support.

## Let the reader offer a choice

For a reader with `category: Literal["All", "Books", "Tools"] = "All"`
as a keyword-only parameter, opt in with
`hug.table(recent, columns=["title"], filters=["category"])`.
Only named, public, non-sensitive choices with an explicit valid default
become controls. The selection is public URL state. Keep it scoped to a
single placement. Applying a change resets that table's cursor and
preserves sibling navigation. Use ordinary GET forms without scripts.

Check choices against the authorized layout before reads or writes. Never
derive an actor, write permission or action argument from table selections.
Exercise two placements of the same reader, a revoked actor, invalid
choices, a successful write and a refresh with an unfinished draft.

## Prove reuse

Run the [board exercise](HOPE-316--The-Fifteen-Minute-Application.md).
Place two copies of a form on one page with different labels and keys.
Submit one invalid form, then one valid form. Only its errors and declared
[success connections](HOPE-310--Reactive-Interfaces.md) may change.
Test a 21-row source with a 20-row page, a hidden email and two independently
positioned tables. Verify that the first render asks for one page per table.

## Binding a resource on the server

A page can use ordinary Python to show which record a writer edits.

```python
from functools import partial

@hug.page("/books/{book_id}", provide={"_actor": identify})
def edit(book_id: int, *, _actor):
    check_access(_actor, book_id)
    return hug.form(partial(rename, _book_id=book_id))
```

Require a stable function and required private keyword-only identifiers
such as `_book_id`. Copy the values when placing the control. Keep them
out of the form and reader query. Recheck actor and resource on submission.
A different binding requires a fresh form. The writer still checks access
and any expected revision inside its transaction. A reader enforces access
again for each read. Never bind the actor through a partial.

An ordinary partial makes the mapping visible even when the page uses
two different identifiers. Matching public parameter names implicitly
would make renaming a field change which records a submission can target.
Static tools leave arbitrary partial expressions opaque.

Exercise [First-Class Invariants](HOPE-332--First-Class-Invariants.md)
with two workshop logs containing the same local entry number. Add a
correction form to one selected entry. Its placement key identifies a
control. The authorized log and record identify the entry. Sorting the
history or inserting a newer entry cannot retarget the draft. Changing
the log or selection requires a fresh binding. Submit the old form and
verify neither entry changes. Merely displaying a table never adds an
edit action or exposes its private identifiers.

## Links inside a page

Use `hug.link("Review queue", "/triage")` for an ordinary local link to
a registered fixed page. Keep navigation independent of action and refresh
events. The author chooses whether to reveal the destination. Following a
link always goes through the destination's own access policy. A source
preview shows the label without activating a link. A visual route edit
must account for references before removing the old destination.

## One read shared by multiple pages

A tool library can use the same inventory list at checkout and returns.

```python
def availability(*, title: str):
    return hug.column(
        hug.heading(title, level=2),
        hug.table(shelf, columns=["tool", "status"], key="inventory"),
    )
```

The helper is ordinary Python. A visual editor can opt into recognizing
this narrow shape and placing it once on each page. Disclose the reader,
scoped key, public columns, filter defaults and any account passed to
the reader. Recheck the page guard and key collisions on a proposed edit.
Use a literal title or a required keyword-only string per placement. Keep
the definition and unrelated uses untouched when changing that argument.
A source preview renders a sketch and never reads data. Preserve opaque
behavior for unsupported helpers and display-only editors.

## Compose before creating a page

Allow presentation groups around inferred tools without a new route. A
second placement can display the same authorized snapshot differently. Test
that moving the result across a spacer preserves its identity and that
duplicating a view causes no read.
See [Visual Application Authoring](HOPE-333--Visual-Application-Authoring.md).

## [First-Class Terminal Applications](HOPE-336--First-Class-Terminal-Applications.md)

Map the same public component tree to keyboard controls and navigable panes. Keep stable placement keys when stacking a narrow layout.
