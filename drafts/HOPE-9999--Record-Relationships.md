# HOPE 9999 -- Record Relationships

| | |
| --- | --- |
| HOPE: | 9999 |
| Title: | Record Relationships |
| Author(s): | hug 3 development team |
| Status: | Draft |
| Type: | Standards Track |
| Created: | 27-Dec-2026 |

## Decision to review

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
