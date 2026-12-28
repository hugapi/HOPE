# HOPE 335 -- First-Class Data Modeling and Relationships

| | |
| --- | --- |
| HOPE: | 335 |
| Title: | First-Class Data Modeling and Relationships |
| Author(s): | hug 3 development team |
| Status: | Accepted |
| Type: | Informational |
| Created: | 27-Dec-2026 |
| Updated: | 28-Dec-2026 |

## Start with a dataclass

This foundational decision extends [Application Storage](HOPE-312--Application-Storage.md)
and [Portable Persistence and Synchronization](HOPE-334--Portable-Persistence-and-Synchronization.md).
Choose how values relate before choosing a provider, transport, interface or
execution location. A local record needs no account or network. The API
for synchronized models is experimental.


An embedded record describes a value. A reference selects an existing record.
A workshop can keep a copy of a delivery address as supplied that day,
while every work session should point to the same current project. Both
choices are useful. A Python class name cannot tell us which one to make.

```python
from dataclasses import dataclass
from typing import Annotated

import hug


@dataclass
class Project:
    title: str
    archived: bool = False


db = hug.store.sqlite("workshop.sqlite3")
projects = db.collection("projects", Project)
ProjectID = Annotated[int, hug.Reference(projects, label="title", archived="archived")]


@dataclass
class Task:
    title: str
    project: ProjectID | None = None


tasks = db.collection("tasks", Task)


def add(task: Task):
    return tasks.add(task)
```

The example deliberately shares all active project titles with everyone who
can use that picker. It declares no routes. Direct Python still receives
an integer or None. `tasks.recent(where={"project": selected})` gives the
reverse view after the application authorizes the reader. No second list
of task IDs or implicit object graph needs to be maintained.

## Selection and authority

- A static preview shows an empty picker and declared input kind. Never
  evaluate a query, load a label or populate it with a made-up usable ID.
- Search explicitly, page within scope and refresh on request. Keep sibling
  drafts when a new project is created. Send only an approved label and ID.
  Two projects may have the same title. Store and submit the stable ID.
- For per-member data use an explicit owner field, a trusted actor and
  matching source owner in storage. Recheck on every read and submission.
  A permission change invalidates a previous selection. Make missing and
  inaccessible targets indistinguishable. A guessed ID grants nothing.
- Bind a collection to the same store as its target. Check the link and
  ownership inside the write transaction too. Protect historical links on
  deletion or owner change even if the writer did not bind the child table.
  No cascades. An archive flag blocks new links. It allows an unrelated
  correction to a historical task. Restoring the project is a separate write.
- An existing integer becomes a reference after a reviewed migration checks
  every row. Refuse dangling IDs, changed ownership, retargeting or a
  concurrent change. See [Application Storage](../all/HOPE-312--Application-Storage.md).
- An ID selects current state. If the business rule also depends on a
  particular revision, require and check that revision in the transaction.
  A picker alone cannot promise the price on a quote is still current.

## Alternatives and acceptance

An implicit ORM relationship couples ordinary reads to queries and can
publish an entire record by accident. A text choice duplicates titles,
cannot disambiguate them and breaks on rename. An app needing arbitrary
joins or audience rules can keep its own explicit reader and writer.

Use the same typed declaration with a form, a nested task, a local store and
a signed-in workshop. Test empty, missing, optional, duplicate-label,
archived and revoked choices, including archive between selection and
commit. Keep caller-specific scopes out of cached results. Verify retained
drafts at phone width, one write and one refresh. Compare historical links
after restart and after adding an optional field. Include denial without
a submitted handler call and persistence refusal after a concurrent change.

## Identity and cardinality

Keep generated integer IDs and revision checks as the ordinary local path.
A business identifier can be an explicitly unique alternate key. Declare
its type, normalization, namespace, null handling, reuse after archive and
rename policy before relying on it. Decline unsupported custom keys.
A label may repeat or change. Show a stable distinguishing value alongside
duplicate labels. Require a selected ID. Never resolve by label or list index.

One required reference on Event gives one Activity many Events. A nullable
reference may be absent. An explicitly unique reference gives at most one
dependent per target. A requirement that every target have a dependent needs
a separate transactional rule. Model many-to-many as an association record
with two references, optional extra fields and an explicit unique pair if
repeats are forbidden. Events normally allow repeated pairs. Check uniqueness
and links in the same conditional commit as the write, including on retries.
Never delete related history or restore an archived target as a side effect.

## Disconnected creation

A client must be able to create an Activity, then an Event that names it
before either has a server receipt. Preserve target type, scope and creation
identity through upload, recovery and conflict handling. A generated key
collision must fail visibly. Binding a child to the winner of a collision
would silently corrupt history. A rejected parent leaves the dependent
draft recoverable with a failed dependency. A timeout leaves both operations
retryable with their original operation IDs. A corrected draft is a new
operation and needs deliberate review.

The first bounded trial can use random exact integers plus an independent
creation token. Time-ordered UUIDs impose a new key representation and can
disclose creation time. Temporary IDs require an atomic remap of every
pending and confirmed link, including replay receipts. Typed handles such
as a future generic Ref must state the actual collection and access scope
when the record type alone is ambiguous. Keep direct Python values simple.

## Boundaries and migration

Authorize every related read and write at the authority, including retries,
search, lookup by ID and synchronization. Verify both ends of a link in the
same scope. Keep private or unavailable targets indistinguishable. State
which records may remain cached offline and what revocation can and cannot
erase. Offline choices are provisional. A successful picker lookup cannot
authorize a later change. Embedded values travel with the parent. Loading a
link never silently loads, publishes or grants the target. Batch explicit
related reads with get_many or an equally bounded provider operation.

Review changes to keys, target type, requiredness, uniqueness, ownership,
archive rules, embedded shape and pending references. Validate existing
data and queued writes before switching. Preserve identities, revisions,
links, receipts and rollback together. Refuse unsupported migrations and
leave the original usable. Declaring a synchronized model does not copy
an existing local store. Merging existing households needs separate consent.

## Joint acceptance

- Start with fictional Activity, Person and Event dataclasses. Two offline
  replicas create distinct activities with identical labels and immediately
  link events. Reopen, reconnect in both orders, lose a response and retry.
  Check every ID, count, revision and link. Rename a target and show its
  updated label without rewriting events.
- Deny cross-household reads and writes, stale edits, missing targets,
  concurrent archive and a rejected parent. Demonstrate optional links,
  duplicate association prevention and preservation of historic links.
  Repeat with SQLite and the AWS adapter. Report emulator, real service,
  simulated client and physical device evidence separately.
- Both studio hosts must distinguish embedded values, live links, identity,
  label, optionality, cardinality, scope, policy and unresolved facts using
  synthetic data only. No import, lookup or handler call on discovery or
  preview. Review explicit changes, including the smallest diff, validation,
  recovery and undo. Close studio and reopen independent apps. Verify the
  same relationships, one write and one refresh.

## Collection uniqueness

A [Unique](HOPE-332--First-Class-Invariants.md#unique-text-at-commit)
text annotation is a field key, independent of generated identity. A model
inherits it from the dataclass. Reserve explicit model tuples for unique
reference keys and association pairs. Two individually unique fields impose
two constraints, never an implicit unique pair. A picker label alone implies
neither rule. Preserve same-label links where uniqueness is absent.

## [First-Class Terminal Applications](HOPE-336--First-Class-Terminal-Applications.md)

A terminal picker shows a public label and stable discriminator. Row edits bind the observed revision and identity independently of sort order or label changes.
