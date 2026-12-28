# HOPE 311 -- Semantic Design System

| | |
| --- | --- |
| HOPE: | 311 |
| Title: | Semantic Design System |
| Author(s): | Timothy Crosley <timothy.crosley@gmail.com> |
| Status: | Accepted |
| Type: | Standards Track |
| Created: | 24-Dec-2026 |
| Updated: | 28-Dec-2026 |

Part of the [Hug 3.0.0 roadmap](HOPE-300--Hug-3-Roadmap.md). Examples describe the intended interface.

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

Use visible labels, a logical heading hierarchy, table headers and a visible
focus indicator. Align keyboard and reading order. Allow rows to wrap.
Respect reduced motion and high contrast. Ship local assets.
[Flutter applications](HOPE-330--Flutter-Application-Rendering.md) expose
these relationships to platform accessibility services. In HTML use
semantic controls and scope CSS properties for spacing, colors and type to
the component root. The HTML baseline needs no build step or JavaScript.

An author can change a single label without taking ownership of the whole
form. Test [Progressive Complexity](HOPE-331--Progressive-Complexity.md)
by adding a hint, changing one control and then removing the hint. Keep the
control choice and recover any current inferred hint. A new Python parameter
must still appear without editing a copied field list.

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

On [each interface](HOPE-326--Native-and-Web-Interfaces.md), use
[First-Class Invariants](HOPE-332--First-Class-Invariants.md) to check
the message heard after correcting a log entry. Distinguish a stale
edit from a saved correction whose history failed to load. In the latter
case label the next action “Refresh history”. Activate it by keyboard and
verify the reader runs alone. Neither a disabled control nor a warning
color enforces the rule.

## Style the same screen at several sizes

Expose shared tokens and component states in the inspector. Compare focus,
disabled and error states at enlarged text sizes. Test a decorative image,
a meaningful alternative and a flexible gap that collapses before controls
clip. Preserve logical keyboard order after reflow.
See [Visual Application Authoring](HOPE-333--Visual-Application-Authoring.md).

## [First-Class Terminal Applications](HOPE-336--First-Class-Terminal-Applications.md)

Supply cell-aware spacing, focus, contrast and monochrome alternatives. Preserve meaning without relying on color or glyph width.
