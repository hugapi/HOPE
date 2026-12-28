# HOPE 312 -- Application Storage

| | |
| --- | --- |
| HOPE: | 312 |
| Title: | Application Storage |
| Author(s): | Timothy Crosley <timothy.crosley@gmail.com> |
| Status: | Accepted |
| Type: | Standards Track |
| Created: | 24-Dec-2026 |
| Updated: | 27-Dec-2026 |

Part of the [Hug 3.0.0 roadmap](HOPE-300--Hug-3-Roadmap.md). Examples describe the intended interface.

## A small persistence experiment

The [message board](HOPE-316--The-Fifteen-Minute-Application.md) should
survive a restart. Its functions should be easy to test with an empty store.
Keep application data independent of session state and make storage optional
for the rest of Hug. A dataclass describes a record. Only an explicit
collection binding makes it persistent.

```python
from dataclasses import dataclass
from datetime import datetime

from hug import store


@dataclass
class Post:
    _email: str
    text: str
    created: datetime


database = store.sqlite("board.sqlite3")
posts = database.collection("posts", Post)
```

Resolve relative paths against the documented working directory and print
the resolved location in local development. Open the database lazily.
Describing an app, generating documentation or previewing a form must
never create a database. Keep data files outside public asset directories.
For tests substitute `store.memory()` and bind the same record type.
Following [Progressive Complexity](HOPE-331--Progressive-Complexity.md),
let an application keep its own Python repository. Adding a durable
adapter must not require rewriting the form, adding routes or moving
business rules into a model hierarchy. Swapping test adapters never
copies or deletes durable data.

## Two operations to prove first

- `posts.add(record)` validates the declared fields, commits one insertion
  and returns a unique identifier. Signal success only after commit. Propagate
  failures without automatic retries. Treat records read back as snapshots.
- `posts.recent(cursor=None, limit=20)` returns a bounded page with `items`
  and `next_cursor`. For this append-only collection use descending insertion
  ID. Read at most one extra record to determine continuation. Continue below
  the last returned ID. Newer inserts cannot shift the next page. Cap the
  limit, reject invalid cursors and scope every query to its collection.

Use explicit encodings for supported scalar types and timezone-aware
timestamps. Reject unsupported types and incompatible schema changes with
a migration diagnostic before writing. Never recreate a populated table as
a side effect of editing a dataclass. Do not deserialize arbitrary objects.

## When an append-only log needs corrections

Adding entries and correcting entries are different decisions. Keep
append-only collections useful without an edit protocol. When the author
allows correcting workshop notes, apply
[First-Class Invariants](HOPE-332--First-Class-Invariants.md) to the
proposed change and current stored state. The application chooses which
fields can change and who can change them.

In one atomic operation, resolve the authorized log and entry, check its
expected revision and the applicable rules, change only permitted fields
and verify exactly one intended row changed before commit. An application
can use an existing transaction or conditional update. An adapter lacking
the necessary guarantee must refuse the edit and explain why. Never recover a
missing match by inserting a replacement.

Seed two logs with overlapping entry numbers and identical timestamps.
Correct one note. Compare both logs after reopen. Preserve the entry's
identity, original timestamp, ordering, counts and every unrelated record.
Race two corrections based on one revision. Only one can commit. Repeat
with a missing record, revoked permission, an ignored update, a failing
transition check after the proposed update and a rolled-back commit.
Each refusal leaves the authoritative state unchanged.

## What belongs to the application

The board is a single shared collection. A multi-audience app must scope
queries to the authorized audience before paging. A cursor cannot grant
access. Keep `_email` in storage. Apply the [public field rules](HOPE-317--Public-Data-Contracts.md)
at every external adapter and narrow the result when needed. Keep private email out of responses, diagnostics and caches.
A collection never creates CRUD routes or editable forms by itself.

## RedisStore ideas for later

Experiment with `database.counter("views").increment()` only on adapters
that can guarantee an atomic increment. Concurrent increments must not
lose updates. Prefer explicit bounded reads to a remote list that silently
loads every item during iteration or preview. If slicing is offered, test
Python's exclusive upper bound against the backend's range semantics.

Keep caching opt-in. Specify key scope, expiry and invalidation per reader
before enabling it. Avoid implicit writes, global client changes and
unbounded scans. A Redis adapter, cache decorators and an ORM are outside
the initial experiment.

## Adapter tests

Run the same tests with in-memory and SQLite stores. Insert 21 posts with
identical timestamps. Fetch 20, add another, then continue. The final page
contains exactly the one remaining original post. Reopen SQLite and verify
all 22 persist. Simulate a failed commit and verify no success event and
no partial row. Verify that inspecting the file leaves an empty directory
free of database files.

## Changes an existing collection can survive

Review persistence evolution here because a field addition, ownership
change or rollback must preserve the same identities as a correction.
A second storage proposal would split that guarantee across two contracts.

- Plan before applying. Report affected fields and record count. Accept
  a nullable addition, a checked constant default or expanded choices.
  Never invoke a factory to invent a historical value. Refuse a rename,
  narrowing or deletion in place. Keep an explicit conversion into a
  separate verified copy available to application code.
- Recheck under a write lock. Require a new private backup for a populated
  file before migration. Preserve IDs, revisions and operation receipts.
  Reapply constraints and require explicit consent for application predicates.
  Reject stale writers and roll back on the first bad row. Reopen both the
  result and a separate restored backup. An export for display may omit
  information and cannot stand in for a recoverable backup.
- For related work require an explicit synchronous transaction on one
  store. Reads inside it see pending writes. Each caught operation failure
  must leave no partial mutation. An escaping error rolls back the group.
  Never hold the transaction open during interactive input or across tasks.
  Keep external effects outside this boundary.
- For field ordering apply audience and filters first, sort instants by
  elapsed time, break ties by stable ID and keep nulls last. Carry no
  sort values in a cursor. Revalidate the boundary and restart after an
  edit or deletion. A bounded page may still require a scan. Document
  its cost separately from the insertion-order fast path.

The [record relationships](HOPE-335--First-Class-Data-Modeling-and-Relationships.md)
exercise adds a reviewed integer link and a retire-and-restore policy.

## One value or separate records

A nested dataclass or bounded list can be part of one stored value.
For example, a checklist and its steps can share a single identifier,
revision and transaction. Loading the checklist returns detached values.
Editing a step requires saving the parent against its observed revision.
The included steps acquire no separate read, write or lookup permissions.
A shared station with its own lifecycle instead needs an explicit
relationship. Its owner must decide who can look it up.

Accept this progression when the same dataclass survives a memory and
SQLite round trip, including generated fields and a repeated child.
Reject malformed or excessive values before committing. A stale parent
correction must leave every child intact. Loading and backup verification
must not replay constructors, factories or application predicates. Include
the child shape in schema checks. Refuse an unsupported child conversion
without modifying the original. Keep private storage separate from the
public projection used for forms, tables and exports.

## [Portable Persistence and Synchronization](HOPE-334--Portable-Persistence-and-Synchronization.md)

Keep collection operations portable within a declared subset. Moving an existing file requires reviewed migration of identity, revisions, schema and receipts.

## [First-Class Data Modeling and Relationships](HOPE-335--First-Class-Data-Modeling-and-Relationships.md)

Check references and uniqueness inside the commit. Preserve existing IDs, receipt history and dependent links in a migration.

## Collection uniqueness

For [Unique](HOPE-332--First-Class-Invariants.md#unique-text-at-commit),
serialize checking and committing even across separate SQLite handles.
Opting in on existing text requires a reviewed migration, a duplicate scan
under the proposed comparison, a backup for files and a repeat of the scan
under the write lock. Preserve IDs and revisions. Refuse duplicate rows
without merging, dropping or renaming them. Reject unsupported rule changes.
