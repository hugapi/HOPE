# HOPE 307 -- Browser UI

| | |
| --- | --- |
| HOPE: | 307 |
| Title: | Browser UI |
| Author(s): | Timothy Crosley <timothy.crosley@gmail.com> |
| Status: | Accepted |
| Type: | Standards Track |
| Created: | 24-Dec-2026 |
| Updated: | 26-Dec-2026 |

Part of the [Hug 3.0.0 roadmap](HOPE-300--Hug-3-Roadmap.md). Examples describe the intended interface.

## Renderer decision

[HOPE 330](HOPE-330--Flutter-Application-Rendering.md) selects Flutter for
desktop, mobile and browser applications and hug studio. Semantic HTML
remains first-class for websites, docs and progressive enhancement.

## Give a function a usable screen

Run `hug web calculate_shipping` against the [plain function](HOPE-300--Hug-3-Roadmap.md#the-first-five-minutes).
Use [discovery](HOPE-303--Function-Discovery.md) to select one function.
Serve GET and POST at `/` for the lifetime of this command. Open the form
only when the server is ready. Stop the server on Ctrl+C.

Use `hug web board.py` for a trusted page application. Serve its pages and
mounted assets on loopback. Start at `/` unless the developer names an
exact registered fixed page with `--page /review`. Missing destinations
fail before launch. Keep all page access checks. Selecting a start page
does not restrict navigation or expose unrelated API routes. Use
`hug serve` for a temporary JSON endpoint. Neither command publishes a site.

A read-only page can render without creating a form session. Keep
authorization on every read. A full visit that replaces a form with
read-only content retires that form. Preserve the outcome of a write
already in progress. Explain capacity failures to new browser visitors
without exposing protected content or offering to replay a submission.

```text
Calculate Shipping
Calculate the cost of shipping a package.

Weight (required)  [ 10     ]
[ ] International

[ Calculate Shipping ]

Result
12.5
```

Derive the button label from the function name. Use the
[Python type mappings](HOPE-305--Python-Type-Mapping.md) for every control.
After an invalid weight, keep the checkbox state and focus the error summary.
On the next valid submission replace the previous result. Never display a
stale quote next to a failed calculation.

For the [unannotated greeting](HOPE-305--Python-Type-Mapping.md#where-inference-stops),
show a single text field with no type setup. Enter `007` and verify the
result is `Hello 007`. An annotation can refine a control later.

## Choosing a permanent URL

A person who needs to convert a duration should be able to open a link,
fill in two values and read the answer. A developer should be able to give
them that link without designing an API client.

```python
import hug


@hug.ui("/timer")
def seconds(minutes: int, extra: int = 0) -> int:
    """Convert minutes and leftover seconds to seconds."""
    return minutes * 60 + extra
```

The registered website form uses the HTTP adapter for routing, middleware
and lifecycle, and the [function description](HOPE-304--Function-Description.md)
for binding. There is no internal network call or implicit JSON endpoint.

## What the visitor sees

```text
Seconds
Convert minutes and leftover seconds to seconds.

Minutes (required)  [ 2     ]
Extra               [ 5     ]
[ Seconds ]

Result
125
```

- GET renders a single-column HTML form. It never calls the function.
  Use the function name as the heading and the docstring as plain text.
  Humanize underscores in visible labels and preserve the input names.
- Use text fields for strings and preserve the original numeric text
  with integer or decimal keyboard hints. Use checkboxes for defaulted booleans and
  a yes/no select for required booleans. Show defaults. For nullable fields provide
  an explicit null choice. Preserve empty strings separately from omission.
  Unsupported types need a custom control or an authored page. Report this
  at registration with a link to the relevant local help.
- POST validates on the server. On error return 400 with a linked summary,
  inline messages associated via `aria-describedby` and the editable values
  escaped in their controls. Never refill secrets.
- On success return 200 with the form and a headed result region. Render
  scalars as escaped text and structured values as escaped, formatted JSON.
  A returned string containing HTML displays literally. The page works with
  keyboard navigation, a narrow viewport and JavaScript disabled.

## Correcting a domain input

When the author declares the [shipping invariant](HOPE-332--First-Class-Invariants.md),
show the inclusive minimum before submission. Submit `-1` with browser
checks bypassed. The server must reject it with zero calculator calls.
Correct to `0` and verify one call and a visible zero result. The same
rule applies to a Flutter form and a website form with scripts disabled.

For an explicit [input rejection](HOPE-304--Function-Description.md),
retain the submitted public values, link the error to its field and omit
the previous result. Escape the message. A rejected form must not clear
fields or trigger success events on any page. Exercise both full and
partial responses with another form bound to the same action.

## Choose a local file

A browser can send small binary files without a script or base64 field.
Start with one required [typed file](HOPE-305--Python-Type-Mapping.md)
and ordinary scalar siblings on an unregistered function launched with
`hug web`. Show the byte limit and explain that submitting sends the entire
file, including metadata and its name. Selection alone sends nothing.

Use a native multipart form. Bound the entire request and independently
enforce the declared file size before invocation. Keep ordinary session,
origin and submission checks. Pass only the selected bytes to the Python
parameter. Discard the filename. Let application code validate the format.
A MIME hint is only a picker preference. Preserve other editable values
on field errors and explain when to reselect. Keep file contents out of
automatic logs, returned drafts, and diagnostic text.

Test binary data, an empty selection versus an empty file, duplicate parts,
correction and denial. Verify an inert preview, keyboard use with scripts
disabled, and equal-size PNGs with very different URL-encoding costs.
Require a separate design review before exposing files on shared pages.

## Reuse on a page

The same field wrapper appears in [composed forms](HOPE-309--Composable-Interfaces.md).
Use the [semantic design defaults](HOPE-311--Semantic-Design-System.md) for
labels, help, focus and custom controls. The standalone calculator displays
a result directly. Composed writes use the [redirect and refresh lifecycle](HOPE-310--Reactive-Interfaces.md)
to keep reloads from repeating completed submissions.

## One identity for a registered form

Apply an explicitly selected identity provider to both methods.

```python
@hug.ui("/quote", provide={"_actor": identify})
def quote(weight: float, *, _actor):
    return rate_for(_actor) * weight
```

The application verifies the request and returns a stable account name
or raises `PermissionError`. Check access before rendering on GET.
On POST check session and token, then resolve identity again before
showing validation messages or dispatching the action. A caller cannot
supply `_actor`. A GET under another account invalidates the old token.
Check the specific operation inside the action as well.

A denied request must never redisplay a protected draft. When access
fails before dispatch, provide a keyboard link to a fresh GET. Never
resubmit automatically or promise that an action which started made
no changes. [Exercise both orders of an account switch](https://github.com/hugapi/hug/blob/0898ef1b/browser_tests/test_form_identity.py).

## Boundaries and checks

For registered apps, register GET and POST explicitly at the same path. Reject conflicts with
another handler for either method. Apply the site's access rules to both.
Generate and verify a session-bound CSRF token for submissions, remove it
before binding and reject missing or invalid tokens with 403. The default
local runner supplies the form session. Require configured session support
when deployed. Keep submitted values out of URLs.

Each successful submission invokes the function once. Refreshing a POST
can resubmit it. Use an authored workflow with duplicate protection and
a redirect for operations such as placing orders. Do not infer write safety
from the function name.

Test with a call counter. GET, invalid tokens and invalid minutes leave it
at zero. Correcting minutes to 2 with extra 5 shows 125 and increments it
once. Verify that a second browser session cannot reuse the first token.
Test literal markup in both input and output. Finally stack the CLI and
JSON decorators and confirm neither receives form fields or token handling.

For websites, render a complete HTML response. Layer partial updates on
top according to the composed form lifecycle. Use the [public output
rules](HOPE-317--Public-Data-Contracts.md) for all generated results,
including nested objects, before emitting any HTML or embedded data.

## Native and web parity

[HOPE 326](HOPE-326--Native-and-Web-Interfaces.md) requires both native desktop and browser interfaces for applications and hug studio. Share application decisions and verify each renderer independently.
