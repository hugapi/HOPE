# HOPE 331 -- Progressive Complexity

| | |
| --- | --- |
| HOPE: | 331 |
| Title: | Progressive Complexity |
| Author(s): | Timothy Crosley |
| Status: | Accepted |
| Type: | Informational |
| Created: | 26-Dec-2026 |
| Updated: | 28-Dec-2026 |

## Earn the next concept

Every stage is a legitimate place to stop. A new idea should buy an
immediate improvement proportional to the effort of learning, reviewing
and maintaining it. This is a foundation for hug and hug studio alongside
[Human-Reviewable Software](HOPE-301--Human-Reviewable-Software.md).

Start with a working program.

```python
print("Hello world")
```

Give the person running it a choice.

```python
name = input("Name? ")
print(f"Hello {name}")
```

Extract a value another caller can use.

```python
def greeting(name):
    return f"Hello {name}"
```

Save that last definition in `file.py`. Choose `hug ui greeting` or
`hug web greeting`. Enter Ada and get Hello Ada. Nothing in the file
needs to know which interface was chosen. The earlier interactive script
remains useful on its own. Discovery never runs it to find a function.

For this simple required public parameter with no annotation or default,
offer literal text, retaining spaces and leading zeroes. Test an explicit empty
string separately from a missing argument. Describe the
Python type as unknown. The user chooses to pass text by using the
control. This is an adapter convention, never evidence that the function
accepts every string. An unresolved annotation, computed default, private
argument or injected dependency cannot become a text box this way.
[Library selections](HOPE-328--Using-Existing-Python-Libraries.md) retain
their own origin, trust and type review.

Adding `name: str` now documents the contract for other callers. Adding
`times: int = 1` and using it to repeat the greeting earns a numeric input,
conversion errors and an optional argument. Keep the existing one-argument
call working. A developer can add docs or a second function before either
change.

## Independent next steps

| Need | Smallest change | What should stay optional |
| --- | --- | --- |
| Explain the greeting | Add a docstring for help and authorized docs | A docs project or public site |
| Teach a case | Add one [example](HOPE-327--First-Class-Examples.md) with an independently chosen result | A test harness in application code |
| Bound repetition | Declare one [invariant](HOPE-332--First-Class-Invariants.md) on times | Repeating it in every renderer |
| Offer a second tool | Add another typed function beside the typed greeting and open [the directory](HOPE-329--Adaptive-Application-Discovery-and-Layout.md) | Routes, a menu and layout files |
| Rename a label | Save one [presentation override](HOPE-313--Visual-Interface-Authoring.md) | Python edits or freezing the rest of the form |
| Remember an entry | Choose [local storage](HOPE-312--Application-Storage.md), identity and an explicit write | A server, account or generated CRUD API |
| Show entries alongside the action | Compose a form with a reader and choose visible columns | Live updates |
| Refresh after success | Connect the writer's success to that reader | Polling, a second write or a client framework |

A saved page should still call the same Python. Removing a local choice
reveals the inherited choice or automatic behavior. If the last presentation
override disappears, avoid materializing defaults. Never undo stored data
or withdraw a guard as a side effect of resetting presentation. Crossing a
trust boundary earns a separate decision even if that costs an extra step.
Running locally implies no publication.

## Review the next change

For each step keep the before and after files, commands, visible benefit,
new concepts, declarations repeated by hand and decisions the user had
to make. Try the reverse change and then add an unrelated field. Flag
any step that needs scaffolding to preserve yesterday's behavior. Explain
each unavoidable cost, such as choosing who may read stored records.

Pass the greeting exercise in both app renderers and both studio hosts.
Open with no generated files, change only the label, reopen and reset,
then add a second function. Keep the greeting reachable by name. Add
`name: str` to let it join other eligible forms automatically. Compare the fifth
and tenth changes on the [board](HOPE-316--The-Fifteen-Minute-Application.md)
as well as time to first success. Record unsupported steps beside measured
results. Acceptance here describes the design, independent of beta coverage.

## Stop after a visual change

A label, spacer, image or result view can be the entire change. Count how
many declarations it takes and verify reset restores the inherited layout.
Repeat from a sketch with no business logic yet.
See [Visual Application Authoring](HOPE-333--Visual-Application-Authoring.md).

## [Portable Persistence and Synchronization](HOPE-334--Portable-Persistence-and-Synchronization.md)

A local journal needs no account. Add sharing and then offline delivery independently, showing the changed durability guarantee each time.

## [First-Class Data Modeling and Relationships](HOPE-335--First-Class-Data-Modeling-and-Relationships.md)

Start locally. Add a link without requiring synchronization or a new class hierarchy.

## [First-Class Terminal Applications](HOPE-336--First-Class-Terminal-Applications.md)

A plain function can gain an interactive terminal interface with one command. No terminal-specific annotation or second implementation is required.
