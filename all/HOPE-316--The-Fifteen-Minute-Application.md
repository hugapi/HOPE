# HOPE 316 -- The Fifteen-Minute Application

| | |
| --- | --- |
| HOPE: | 316 |
| Title: | The Fifteen-Minute Application |
| Author(s): | Timothy Crosley <timothy.crosley@gmail.com> |
| Status: | Accepted |
| Type: | Informational |
| Created: | 24-Dec-2026 |
| Updated: | 25-Dec-2026 |

Part of the [Hug 3.0.0 roadmap](HOPE-300--Hug-3-Roadmap.md). Examples describe the intended interface.

## Can someone build it and change it tomorrow?

Use the post board from Timothy Crosley's [WebBot demonstration](https://www.youtube.com/watch?v=0L8TsmrZPLg)
as a repeatable design exercise. The original used WebBot, WebElements,
GuiBuilder and Google App Engine with prerequisites and registration already
in place. Keep setup visible in the new results. The targets below are
hypotheses, not measurements.

## Reference design

Start from an empty directory. The participant gets a behavior checklist
and offline help. Keep this sketch for reviewers so a copy-and-paste run
does not count as unaided development. It combines the accepted
[storage](HOPE-312--Application-Storage.md), [component](HOPE-309--Composable-Interfaces.md)
and [update](HOPE-310--Reactive-Interfaces.md) contracts in `board.py`.

```python
from dataclasses import dataclass
from datetime import datetime, timezone
from typing import Annotated

import hug
from hug import store


@dataclass
class Post:
    _email: str
    text: str
    created: datetime


posts = store.sqlite("board.sqlite3").collection("posts", Post)


def create_post(
    email: Annotated[str, hug.Email()],
    text: Annotated[str, hug.NonEmpty()],
):
    """Share a message."""
    posts.add(Post(email, text, datetime.now(timezone.utc)))


def recent_posts(cursor: str | None = None, limit: int = 20):
    """Read public messages, newest first."""
    page = posts.recent(cursor=cursor, limit=limit)
    return hug.Page(page.items, next_cursor=page.next_cursor)


@hug.page("/")
def home():
    composer = hug.form(
        create_post,
        clear_on_success=["text"],
        focus_on_success="text",
    )
    return hug.column(
        hug.heading("Post board"),
        composer,
        hug.table(
            recent_posts,
            columns=["created", "text"],
            page_size=20,
            refresh_on=composer.success,
            refresh_every=30,
        ),
    )
```

The public form input `email` populates the private stored field `_email`.
[Output filtering](HOPE-317--Public-Data-Contracts.md) keeps it out of
serialized page items, even without the table. The table also fixes its
two display columns. Serialize aware timestamps as ISO 8601 strings.

Run `hug dev board.py`. The optional enhancement for polling ships with
the renderer. The author writes no JavaScript. Try `hug ui create_post`
and `hug run recent_posts` separately in the same directory. Use fictional
addresses and disposable local data. This exercise leaves public moderation,
retention policy and production access decisions to the application owner.

## Acceptance script

1. Visit the board. No example posts or validation errors appear. Enter a
   malformed address and a whitespace-only message. See corrections while
   editing with enhancement enabled. Submit with scripts disabled and see
   the same server rules. Confirm zero writes.
2. Correct both fields and submit. Confirm one new row, retained email,
   an empty focused message box and no required error after reset. Refresh
   the page and verify there is still one post.
3. Add 20 more records with a fixture. Walk the pages. Verify 20 plus one
   and no email in the public responses. Restart and verify persistence.
4. With enhancement enabled, start a draft in browser B. Post from A.
   On the newest page B sees the change after the next successful poll
   without losing its draft. On an older page keep its place. Repeat
   with manual refresh when scripts are disabled.
5. Fail a read after saving. Retry the list only. Confirm one write.
   Revoke access in a protected variant and check direct component requests.
6. Make a later change. Replace the message input with a multiline editor
   and change the page size to ten. Retest validation, focus and paging.

## Review before timing

Apply [Human-Reviewable Software](HOPE-301--Human-Reviewable-Software.md).
Ask reviewers to identify which fields leave storage, where a write occurs,
who can read the board and why polling cannot submit the form. Introduce a
private value in a public reader and test whether reviewers catch it even
when the table still omits that column.

## Timing and comparison

Aim for a working local board in five minutes and a deployed demonstration
in fifteen. Record start, first working post, full checklist completion,
and subsequent change separately. Record Python and package installation,
account creation, provider configuration, deployment and verification as
distinct intervals. Publish total elapsed time and any exclusions. An
untested deployment remains unmeasured.

For a deployment trial use an authorized test account, explicit destination,
access policy and durable storage. Check settings, build, then publish only
by deliberate action. Verify a restart and remove test resources afterward.
No provider or deployment command is required by the framework proposal.

First rehearse with the native Rust worker behind a local HTTPS proxy.
Require an explicit origin, a private upstream and an access policy covering
every route. Test that rejected submissions leave storage untouched and
that a restart preserves the post while invalidating the old form session.
The [loopback exercise](https://github.com/hugapi/hug/blob/codex/hug-3/docs/proxy.md)
isolates these integration checks. It supplies no evidence for provider
setup time or how long a person needs to build the board.

Compare with a conventional stack using identical tasks and fixtures.
For the sole owner walkthrough, record task order and prior exposure.
A repeated task is practice, so avoid conclusions about relative
learnability from its elapsed time. Record elapsed time, failed
attempts, passing assertions, dependencies and application code maintained.
Repeat at changes 2, 5 and 10 and include a bug fix. Keep AI-assisted trials
separate, holding the model, prompt and tools constant and recording tokens.
A shorter example counts only if it passes the same behavioral checks.
