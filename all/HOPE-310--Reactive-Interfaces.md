# HOPE 310 -- Reactive Interfaces

| | |
| --- | --- |
| HOPE: | 310 |
| Title: | Reactive Interfaces |
| Author(s): | Timothy Crosley <timothy.crosley@gmail.com> |
| Status: | Accepted |
| Type: | Standards Track |
| Created: | 24-Dec-2026 |
| Updated: | 28-Dec-2026 |

Part of the [Hug 3.0.0 roadmap](HOPE-300--Hug-3-Roadmap.md). Examples describe the intended interface.

## Refresh what changed

After a post is saved, update the list without disturbing a draft in another
form. Express the relationship where the page is [composed](HOPE-309--Composable-Interfaces.md).

```python
composer = hug.form(
    create_post,
    clear_on_success=["text"],
    focus_on_success="text",
)
feed = hug.table(recent_posts, columns=["created", "text"], refresh_on=composer.success)
```

A success belongs to this instance of the form. Calling the function from
Python, another form or a CLI does not emit an event into this view.
Start with a manual refresh. Add the success connection for this writer,
then opt into polling only if other users' changes matter. Following
[Progressive Complexity](HOPE-331--Progressive-Complexity.md), removing
polling must keep the success connection. Removing the connection must
leave a working form and an independently refreshable list.

## One submission

1. Authenticate, authorize and check the form's session and target. Bind
   and validate in the trusted runtime. Invalid input returns 400 over HTTP.
   Preserve safe fields, announce errors and make zero writes. Editing a
   field may apply supported declarative checks. A purity label alone
   never authorizes a predicate call. Never call the action to validate
   or preview it.
2. Invoke the action once per accepted submission. Wait for any required
   commit and output checks before emitting success. If an output check
   fails after commit, withhold the invalid result and report the known
   effect safely. If saving fails, preserve the authorized draft and
   suppress success. Never retry a write automatically. A disabled
   button helps with double clicks. Applications needing exactly-once effects
   still need durable deduplication.
3. Retain other editable, non-sensitive fields. Reset the named fields to
   their initial empty state, remove old errors and focus the requested
   control. Reset fields are untouched. An empty required message should
   stay quiet until edited or submitted again.
4. Refresh each linked reader once with its own filters and cursor. Announce
   completion without moving focus to the table. If the read fails, confirm
   the save and offer a retry for the read alone.

Validate field names and component references when describing the page.
Limit the first release to success triggering reads. A read cannot initiate a
write or emit another success. This keeps cycles out of the first design.

## Refresh, invalidate or submit

`refresh_on=composer.success` schedules a read. For expensive views use
`invalidate_on=composer.success` to mark the last result stale and offer
an explicit refresh. Do not combine both for the same event. A stale view
remains subject to current authorization. Clear it when access is lost.
Only an explicit submission can initiate a write.

Invalidate outstanding field checks when submission begins. Ignore a late
validation failure after a successful reset. If the connection drops during
a write, report an unknown outcome and offer a read to reconcile state.
Never tell the user the write failed without evidence. Applications needing
deduplication must persist the operation ID with the write. Test a dropped
response immediately after commit, including across a restart.

## Delivery

**[Flutter applications](HOPE-330--Flutter-Application-Rendering.md).** A
widget rebuild, navigation back to the form or resuming the app cannot
resubmit a request. Apply each confirmed result once to its originating
placement. Retire responses from an earlier session or resource.

**HTML baseline.** Submit a normal POST. Return the form with errors on
validation failure. On success issue a 303 redirect to the page. Carry a short-lived,
per-session, per-form success notice and safe retained fields through the
redirect. Never put message contents or email in a URL. Consume the notice
once. Reloading the result page must never repeat the write.

**Progressive enhancement.** A small optional browser adapter submits the
same form and replaces only the affected regions. Keep focus, scroll and
unrelated dirty controls intact. Give each read a sequence number per
component and ignore responses older than the latest request. A response
for a previous page or filter must never overwrite the current one.
Use the same access checks and renderer for full and partial requests.
Keep ordinary JSON routes independent. No application-authored JavaScript
or Python model of the browser DOM is required.

## Updates from elsewhere

An explicit `refresh_every=30` requests polling in seconds while the page
is visible and enhancement is available. Default to off. Avoid overlapping
requests, back off after failures and stop when the view disappears.
While browsing older posts keep the cursor and offer a way back to the
newest page. Provide a manual refresh link without scripts. Defer shared
event transports until there is a demonstrated need.

## Failure tests

Run the board with and without enhancement. Submit an invalid message,
correct it, save, then reload. Assert one write and no spurious required
error. Fail the first refresh and retry. Assert the write count is unchanged.
In enhanced mode type in a second form while a poll returns, navigate to
older posts and deliver responses out of order. Keep the draft and cursor.
Revoke access between save and refresh and verify no protected rows appear.

Apply [First-Class Invariants](HOPE-332--First-Class-Invariants.md) to a
correction made from two open copies of a log. Commit one correction and
fail its linked read. Keep the confirmation visible. Retry the read and
verify one writer invocation, the same entry and timestamp, and an
unchanged row count. Submit the stale copy. Report the conflict without
clearing its authorized draft or emitting success. Offer a fresh read
before the user decides whether to apply a new correction.

## Refusal before a change

A handler can explicitly decline work with `raise hug.Busy()` before any
effect. The author owns this guarantee. No database error, timeout or
ordinary exception implies a safe retry. Keep provider acquisition,
cleanup and result conversion outside this contract.

Show a form-level correction, keep ordinary inputs and request file
selection again. Return HTTP 503 without running unrelated readers.
An enhanced form preserves other controls. On a native submission return
the affected form without waiting for the unavailable store. Keep the
retry deliberate. Never issue a second write automatically. JSON clients
can distinguish the code `busy` and CLI callers receive exit status 75.

A switch of account before a redirected receipt arrives can invalidate
the entire display. Retire stale rows, suppress the previous result and
ask the user to verify the outcome. A newer confirmed read takes precedence
over a buffered table in an older response. No client can revoke content
already delivered to a browser.

## Trace a visual connection

Show the source event, recipient, inputs and effects before saving a
connection. Changing a table to cards must preserve a success edge. Test
exactly one write, a failed refresh and a successful read retry. Selecting
a card may prefill a draft without committing it.
See [Visual Application Authoring](HOPE-333--Visual-Application-Authoring.md).

## Two clients and a paused view

Test an explicit dependency between a writer and a parameterless reader.
Opening an inferred tool by name never permits calling unrelated functions.
Require one read after a confirmed change, no read after rejection, and no
automatic repeat of a write after interruption. A refresh failure offers
only a read retry. An invalidation instead marks existing data stale, blocks
actions based on those rows and waits for an explicit refresh. A clock tick,
window resize or theme change is never a submission.

Check a second client after returning from the background. Preserve drafts
within a valid session. On revocation clear protected data and pending
approvals. Exercise these transitions separately from device distribution in
the [private application draft](../drafts/HOPE-9999--Shared-Private-Applications.md).

## [Portable Persistence and Synchronization](HOPE-334--Portable-Persistence-and-Synchronization.md)

Refresh once after confirmation. Keep a failed refresh independently retryable without repeating a committed writer.

## [First-Class Data Modeling and Relationships](HOPE-335--First-Class-Data-Modeling-and-Relationships.md)

A related label refresh must preserve selected identity. A failed lookup must never repeat a committed write.

## [First-Class Terminal Applications](HOPE-336--First-Class-Terminal-Applications.md)

A terminal redraw is local. A successful action refreshes each linked reader once. A failed refresh can retry only that read.
