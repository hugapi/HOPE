# HOPE 317 -- Public Data Contracts

| | |
| --- | --- |
| HOPE: | 317 |
| Title: | Public Data Contracts |
| Author(s): | Timothy Crosley <timothy.crosley@gmail.com> |
| Status: | Accepted |
| Type: | Standards Track |
| Created: | 24-Dec-2026 |
| Updated: | 27-Dec-2026 |

Part of the [Hug 3.0.0 roadmap](HOPE-300--Hug-3-Roadmap.md). Examples describe the intended interface.

## Use Python's vocabulary first

A public name is eligible for discovery or output. A published operation
is one the application exposes to an audience. Authorization decides which
members of that audience may use it and which records they can see.
Only the first decision follows from spelling.

```python
from dataclasses import dataclass


@dataclass
class Employee:
    name: str
    department: str
    salary: int
    _payroll_id: str
```

An ordinary result includes name, department and salary. It omits
`_payroll_id`. Salary is public on this Python object. A company directory
should deliberately narrow its response, while payroll must independently
check the caller's permissions.

```python
@hug.get("/directory", include=["name", "department"])
def directory() -> list[Employee]:
    return employees_visible_to_current_user()
```

The reader above represents application policy. A field filter cannot
authorize a row. No duplicate record is required. A separate result type
remains useful when an audience needs a different shape or computed values.

## Module discovery

Without `__all__`, discover public functions and classes defined directly
in the module. Only callable functions become automatic tools. Names
beginning with an underscore, including double underscores, are private.
When the module declares a literal list or tuple of strings in `__all__`,
use it as an allowlist, including the empty list. It cannot make a private
name public automatically. Explain excluded private entries. Imported
re-exports may appear as references in docs but need explicit app bindings
to run. Never import another module just to enumerate them.

```python
__all__ = ["calculate_shipping", "available_countries"]
```

Report missing exports, duplicate entries and unsupported computed or
mutated export lists. Treat dynamic exports as unresolved. Do not widen
to every name. Offer trusted runtime inspection or an explicit public
binding. A local developer can deliberately inspect or call a helper by
exact file and symbol through `inspect` or `run`. This creates no route.
Generated UIs, project docs and temporary servers honor the export set.
An authored registration is its own deliberate publication decision.

## Field selection

1. Use the declared return shape where available. For a plain dataclass
   use its declared instance fields, including inherited fields. Exclude
   class variables, initialization-only parameters and private names.
   Do not expose extra subclass fields through a narrower annotated result.
   Do not walk `dir()`, invoke properties, call methods or fall back to
   `repr` for unknown objects. Require an explicit conversion for unsupported
   results. A conversion's output passes through the same filter.
2. For JSON-like mappings, allow string keys and apply the underscore rule
   at each level. Recurse through records, mappings, sequences and page items
   before encoding. Detect cycles and reject unsupported keys or values with
   a location and no raw value. An opaque string cannot be inspected for
   data the application has already interpolated.
3. An interface `include` list narrows public fields for each record.
   Omission means all public fields. An empty list means no fields. Reject
   unknown, duplicate or private selections. Nested records still apply
   their own rules. Use an explicit projection for more complex shapes.
   Apply aliases after filtering and reject collisions. Never enable a
   private field through an alias, column, editor override or serializer.
4. Use the same projected values for generated CLI output, JSON, UI,
   partial updates, data exports and previews. Generate schema, field
   documentation and designer choices from the same public shape. Table
   columns can narrow or reorder output. Never send hidden original rows.
   Authored Markdown, templates and hand-written responses remain the
   author's responsibility.
5. Keep storage and ordinary Python access independent. Private record
   fields can persist. An underscore on a required function argument does
   not create an injected dependency. Suppress it as a public input and
   require an explicit provider or Python default. Reject client attempts
   to supply it. A public input such as email can populate a private stored
   field. Never echo secrets through errors, traces or inspection.

## Corrections respect the same boundary

A [rule](HOPE-332--First-Class-Invariants.md) may involve a public
quantity and a private stock count. Let the application report
“Choose a smaller quantity” on the public input. Never generate the
limit, private field name or current stock from that comparison in a
schema, client check, preview or error. Check both a rejected submission
and its inspection report for the private marker. Recheck availability
at the write boundary when it can change.

## Review an expansion

Rename `_email` to `email`. [Interface changes](HOPE-319--Reviewable-Interface-Changes.md)
must report the newly eligible field and identify which bindings actually
expose it. A fixed include list should stay unchanged. Adding any public
field to a default record expands its output. Prefer a fixed selection or
a dedicated public type when that risk is unacceptable.

Source inspection can establish the eligible public fields of a local
record declared as a return type, including a list or page of records.
Show the fields without evaluating annotations, opening storage or running
a handler. Unknown fields must remain distinguishable from an empty public
selection. For example, a fixed table can remain visually unchanged while
an independently exposed JSON reader gains a new public field. Review
the source change, the registered outputs and the rendered responses
separately. Never infer an HTML page's audience from its reader alone.

## Acceptance cases

Test empty and computed exports, helpers, properties that raise on access,
nested private keys, a declared base type with a richer subclass and a list
of records behind a page cursor. Plant a distinctive value in a private
field. Search the raw response, HTML source, partial updates, generated
examples, CLI and designer preview. Verify persistence retained the value
and all generated public surfaces omitted it. Test a public salary with a
narrow directory and a denied payroll request separately.

## Switch views without expanding disclosure

Project allowed data before dispatch to any result renderer. Test a private
member through table, cards, JSON, selection bindings, accessible names and
sample capture. A hidden public column remains subject to the same
disclosure contract. Omission from navigation provides no authorization
check.
See [Visual Application Authoring](HOPE-333--Visual-Application-Authoring.md).

## [Portable Persistence and Synchronization](HOPE-334--Portable-Persistence-and-Synchronization.md)

Authenticate each transfer. A field available locally may still be excluded from replication. Check membership again on replay.

## [First-Class Data Modeling and Relationships](HOPE-335--First-Class-Data-Modeling-and-Relationships.md)

Authorize each related projection. A visible ID grants no disclosure of related fields.
