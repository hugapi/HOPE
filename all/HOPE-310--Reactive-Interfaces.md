# HOPE 310 -- Reactive Interfaces

| | |
| --- | --- |
| HOPE: | 310 |
| Title: | Reactive Interfaces |
| Author(s): | Timothy Crosley <timothy.crosley@gmail.com> |
| Status: | Accepted |
| Type: | Standards Track |
| Created: | 24-Dec-2026 |
| Updated: | 24-Dec-2026 |

Part of the [Hug 3.0.0 roadmap](HOPE-300--Hug-3-Roadmap.md). Examples describe the intended interface.

## Renderer decision

[HOPE 330](HOPE-330--Flutter-Application-Rendering.md) selects Flutter for
desktop, mobile and browser applications and hug studio. Semantic HTML
remains first-class for websites, docs and progressive enhancement.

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
Python, another form or a CLI does not emit an event into this browser.

## One submission

1. Authenticate, authorize and check the form token. Bind external input
   and validate it on the server. Invalid input returns 400, preserves safe
   fields, announces errors and makes zero writes. Editing a field may run
   declared pure checks. Never call the action to validate or preview it.
2. Invoke the action once per accepted submission. Only its successful
   completion triggers the declared effects. If saving fails, preserve the
   draft and suppress success. Never retry a write automatically. A disabled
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

## Two render paths

**HTML baseline.** Submit a normal POST. Return the form with errors on
failure. On success issue a 303 redirect to the page. Carry a short-lived,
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
