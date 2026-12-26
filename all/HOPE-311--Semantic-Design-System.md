# HOPE 311 -- Semantic Design System

| | |
| --- | --- |
| HOPE: | 311 |
| Title: | Semantic Design System |
| Author(s): | Timothy Crosley <timothy.crosley@gmail.com> |
| Status: | Accepted |
| Type: | Standards Track |
| Created: | 24-Dec-2026 |
| Updated: | 25-Dec-2026 |

Part of the [Hug 3.0.0 roadmap](HOPE-300--Hug-3-Roadmap.md). Examples describe the intended interface.

## Renderer decision

[HOPE 330](HOPE-330--Flutter-Application-Rendering.md) selects Flutter for
desktop, mobile and browser applications and hug studio. Semantic HTML
remains first-class for websites, docs and progressive enhancement.

## A useful default for every state

A tool should remain usable before the author writes CSS. The first
[shipping form](HOPE-307--Browser-UI.md) should demonstrate the same field
structure, errors and focus behavior as a form inside a larger application.

| Intent | Default presentation and behavior |
| --- | --- |
| Primary action | One prominent submit button per form with an action label. |
| Destructive action | Explicit verb and object, distinct treatment beyond color. Never infer this from a function name. |
| Success | Brief status announced politely without taking focus. |
| Failure | Plain-language correction beside the field and a linked summary for multiple errors. |
| Pending | Visible progress text and a busy region. Restore controls after failure. |
| Empty collection | Describe the empty state and retain navigation or an available next action. |

Intent specifies presentation. Access checks, confirmation and duplicate
protection remain separate application decisions.

## A field stays together

```python
from typing import Annotated

import hug


def submit_feedback(message: Annotated[str, hug.TextArea(rows=5)]):
    """Count characters in a draft."""
    return len(message)
```

A field owns the label, control, hint, required state and error association.
Swapping the control keeps its submitted name, value, keyboard access and
error behavior. The [type mapping](HOPE-305--Python-Type-Mapping.md) still
uses `str`. CLI and HTTP ignore the presentation hint. A separate page can
supply the same customization without importing Hug into the business module.

Use native controls, visible labels, a logical heading hierarchy, table
headers and a visible focus indicator. Keep DOM and reading order consistent.
Allow rows to wrap. Scope default styles to the Hug component root and expose
CSS custom properties for spacing, colors and type. Respect reduced motion
and high contrast settings. Ship local assets. Require no font service,
build step or JavaScript for baseline rendering.

## Application identity and navigation

Start with the developer's content. Keep framework branding and editor
controls outside the application. Use the same local styling defaults
when showing an inert preview. Put the preview notice outside the app.

A composed application can declare its choices once in the entry module.

```python
hug.site(
    navigation=[("Compose", "/"), ("Archive", "/archive")],
    accent="#245c90",
    font="serif-headings",
    spacing="comfortable",
)
```

A theme works independently of navigation. Never build a menu from
discovery. Every label and path in the menu is visible to visitors on
every composed page. Check the destination's access rules on each request.
A link to a protected page can reveal its existence, even if following
that link returns a denial. Show this effect during review.

Use ordinary local links with the current page identified. Validate
destinations, distinct readable labels and contrast against the actual
surfaces, including button and focus states. Inert previews show labels
without active destinations. Check navigation with scripts disabled.

## Acceptance checks

Complete the shipping and board flows by keyboard. At 320 CSS pixels and
at 200% zoom check labels, errors, buttons and long unbroken posts. Allow
wide tables to scroll within their region. Check that a screen reader can
associate an error with its field and hear a successful save once. Turn off
CSS and scripts and submit again. Override the primary color and replace
a single control. The submitted arguments and the CLI help must stay identical.

## Native and web parity

[HOPE 326](HOPE-326--Native-and-Web-Interfaces.md) requires both native desktop and browser interfaces for applications and hug studio. Share application decisions and verify each renderer independently.
