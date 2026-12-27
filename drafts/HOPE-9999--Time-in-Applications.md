# HOPE 9999 -- Time in Applications

| | |
| --- | --- |
| HOPE: | 9999 |
| Title: | Time in Applications |
| Author(s): | hug 3 development team |
| Status: | Draft |
| Type: | Standards Track |
| Created: | 27-Dec-2026 |

## Keep four decisions separate

1. A local date or time is what the user picked. Show the same value
   after a failed submission or a switch between desktop and phone.
2. An instant is when something occurred. Generate it at the authority
   responsible for recording the event. Preserve its original value on
   correction. Accept a backdated entry only when the application allows it.
3. A duration measures elapsed time. Declare a unit and its bounds. For
   elapsed time between two instants, compare them on a UTC timeline.
4. A reminder requires delivery. A stored preference, a due instant and a
   foreground countdown each have value independently. None promises a
   notification after the app closes.

### A workshop spanning a clock change

```python
from datetime import datetime, timedelta
from zoneinfo import ZoneInfo

import hug

shop = ZoneInfo("America/Los_Angeles")


def inspection(started: datetime):
    try:
        start = hug.schedule.instant(started, zone=shop)
    except ValueError as error:
        raise hug.InputError("started", str(error)) from None
    return hug.schedule.next_due(start, every=timedelta(hours=2), after=start)
```

The workshop chooses its time zone. A server locale is unsafe as a silent
default for users elsewhere. Refuse nonexistent local times. Require a
choice between earlier and later if a time occurs twice. Round-trip through
UTC even for a non-hour transition. Offset-free form and CLI inputs continue
to mean local readings. Aware result values must retain their offsets.
Persist the zone identifier as well when future wall-clock rules depend on it.

An inclusive pair of local calendar dates maps to a half-open interval,
from local midnight through the midnight following the last day, excluded.
Refuse ambiguous boundaries. Use the same interval to filter pages and
totals. Sort by occurrence with a stable tie breaker. Calendar grouping
uses the application-selected display date. A view clock can update the
elapsed text or recompute overdue status on resume without re-reading
records, dispatching an action or overwriting a draft.

### Recurrence and execution

Calculate the next elapsed occurrence strictly after an explicit observation
time, anchored to the original start. A missed occurrence can remain overdue
until acknowledged or the app can skip ahead. Choose that behavior visibly.
For a fixed local appointment, resolve the next local date separately.
Adding 24 elapsed hours gives a different result across clock changes.

A future delivery adapter needs permission, a delivery owner, a stable
occurrence ID, revocation and cancellation, duplicate suppression, missed
delivery policy and evidence on the intended platform. Never request
permissions during discovery, preview or form opening.

### Acceptance

Test an ordinary day, 23 and 25 hour days, a half-hour change, a skipped
date and a leap day. Round-trip generated timestamps and an open session
through SQLite. Correct the finish only. Refuse an earlier finish and a
stale second correction. Compare wide and narrow views for open and closed
intervals, including an elapsed view overridden by a relative one.
Use fixed observations for arithmetic tests and one real foreground tick.
Count reader calls. Report background delivery separately.
