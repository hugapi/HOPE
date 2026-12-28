# HOPE 305 -- Python Type Mapping

| | |
| --- | --- |
| HOPE: | 305 |
| Title: | Python Type Mapping |
| Author(s): | Timothy Crosley <timothy.crosley@gmail.com> |
| Status: | Accepted |
| Type: | Standards Track |
| Created: | 24-Dec-2026 |
| Updated: | 27-Dec-2026 |

Part of the [Hug 3.0.0 roadmap](HOPE-300--Hug-3-Roadmap.md). Examples describe the intended interface.

## Let Python describe the controls

A type should answer three questions. What can I enter? What will Python
receive? How do I fix a mistake? The [function description](HOPE-304--Function-Description.md)
records the answers once. Each interface presents them in its own vocabulary.

### First implementation

| Python parameter | Browser | Command line | JSON body |
| --- | --- | --- | --- |
| `weight: float` | Required decimal, no fixed increment | Positional decimal | Finite number |
| `count: int` | Whole-number field | Base-ten integer | Integer |
| `name: str` | Text field | One string | String |
| `international: bool = False` | Unchecked checkbox | `--international` | Boolean |
| `notify: bool = True` | Checked checkbox | `--no-notify` | Boolean |
| `*, priority: bool` | Required yes/no choice | `--priority true` or `--priority false` | Required boolean |

A number field must preserve the submitted text until the shared binder
can validate it. Use a text control with a decimal or numeric keyboard
hint. Some browser number controls can silently turn `1,25` into `125`
or `1k2` into `12`. A different valid number is a worse outcome than a
correction. For these examples retain the draft, identify the field and
skip the handler. Show how to enter a decimal point. Check real typing
with and without scripts, including correction and a successful retry.
Keep JSON numbers and Python annotations unchanged.

For discovered functions, required positional parameters use signature order.
Defaulted parameters and keyword-only arguments use named options. Turn
underscores into hyphens for flags. Preserve names in JSON and Python.
Bind positional-only arguments by position even when the form uses names.
Reject conflicting flag names, including generated negative flags, before
running a command. Use one spelling per option unless the author declares an alias.

For a submitted complete form, an unchecked checkbox means false, including
when the Python default is true. Missing JSON keys and absent CLI flags
use the applicable default. An empty numeric field is invalid. An empty
string is a string. Preserve zero. Never use Python truthiness to convert
the text `"false"`. Reject booleans in numeric JSON fields.

Use the first docstring paragraph as the description. Humanize underscores
in titles and labels. Keep parameter order. Show Python names and sources
in `inspect`. A missing return annotation is normal. Render the actual result
after invocation, without calling the function to generate a preview.
For shipping, display `12.5` as a number. A float alone tells us nothing
about currency or decimal places.

## A second edit using only the standard library

Replace the original function with this version in the same file.

```python
from typing import Literal


def calculate_shipping(
    weight: float,
    international: bool = False,
    *,
    speed: Literal["standard", "express"] = "standard",
) -> float:
    """Calculate the cost of shipping a package."""
    base = weight * (4.50 if international else 1.25)
    return base + (8 if speed == "express" else 0)
```

The next iteration should offer a dropdown, show
`--speed {standard,express}` in help and generate an enum in OpenAPI.
Weight 10, international shipping and express service produce 53.
Reject `overnight` with the two available choices and zero calls.

### Extend one mapping at a time

| Python | Browser | CLI and JSON | Python receives |
| --- | --- | --- | --- |
| String `Literal` or string-valued `Enum` | Select | Exact value from the choices | Literal value or enum member |
| `date`, `time`, `datetime` | Date, time or local date-time input | ISO text | Matching standard library object, no inferred time zone |
| `T \| None` | Explicit null choice | Dedicated null flag or JSON null | Converted value or `None` |
| `list[str]` | Repeatable text controls | Repeated option or JSON array | Ordered list |
| Dataclass with supported fields | Labeled field group | Dotted options or JSON object | Constructed instance after field validation |

Support each row only when its adapters and errors have tests. Nullable
and optional are independent. A required nullable argument needs either
a value or an explicit null. Reject recursive models and ambiguous unions
with the field path. Never construct a dataclass to discover its fields.

### What the shipping record taught us

[The nested shipping example](https://github.com/hugapi/hug/blob/477b39fe/docs/records.md)
uses one address across Python, a labeled form, CLI and JSON. In the first
implementation, `--parcel.address.zip-code 02139` preserves the leading
zero of a string. JSON takes `{"parcel":{"address":{"zip_code":"02139"}}}`
as the corresponding partial shape. Reject duplicate keys at every depth
and literal dotted JSON keys. Otherwise a request can supply the same
field twice under different spellings.

Resolve only selected constructor fields. Check that a record can be
called with all public fields and with defaults omitted. Avoid executing
default factories during planning. Bound both the depth and total work
of expanding a type used in many places. Finish validation before
constructing children or parents. Keep private fields out of input paths.

For nullable fields, `--null-parcel.discount` chooses null explicitly.
An unselected disabled dropdown placeholder is absent from a form
submission. If the user cleared the null checkbox and left that placeholder,
return a field error even when the Python default is None. CLI and JSON
omission still use the default.

## Where inference stops

Following [Progressive Complexity](HOPE-331--Progressive-Complexity.md),
start with a function that declares no types.

```python
def greeting(name):
    return f"Hello {name}"
```

Select it with `hug ui greeting` or `hug web greeting`. Pass `007` as
the three characters entered. Preserve spaces and the empty string. The
control takes raw text for this required public parameter with no
annotation or default. Show the Python type as unknown. Keep private
inputs, injected values, computed defaults and unresolved annotations
outside this convention. A supported scalar default can supply a
separately labeled hint. Never guess a type from a parameter name or
sample input.

Start with concrete supported annotations and a small parser for their
string equivalents. Do not evaluate arbitrary annotation expressions during
discovery. Dynamic types, arbitrary objects, variadic arguments and streams
may require an explicit adapter or a small typed wrapper. A file path is
not permission to read or upload a file.

Keep the original Python function callable without Hug. Allow a separate
app module to register presentation overrides, including a title and
submit label, without changing the function's signature or source file.

### An explicit file choice

Use `Annotated[bytes, hug.File(max_bytes=24_000, accept="image/png")]`
for one required file on a [local form](HOPE-307--Browser-UI.md).
The size bound is mandatory. The MIME suggestion is optional. A plain
string, a path, bare bytes or a presentation override cannot enable file
transfer. Keep the byte value separate from serializable form drafts.
Reject adapters that cannot honor the declaration before invocation.

## Validation and presentation metadata

A `float` permits negative values. After the author adds the
[shipping invariant](HOPE-332--First-Class-Invariants.md), require finite
weight greater than or equal to zero. Accept zero. Reject a negative
value, infinity and NaN before the calculation. Keep a conversion error
for malformed text. Test a signed temperature alongside the calculator
to catch a minimum accidentally applied to every float.

For the [board experiment](HOPE-316--The-Fifteen-Minute-Application.md)
try `Annotated[str, hug.Email()]` and `Annotated[str, hug.NonEmpty()]`.
The former checks address syntax without checking mailbox ownership. The
latter rejects empty or whitespace-only text without trimming valid content.
Run constraints after scalar conversion on all external interfaces. Plain
Python calls keep normal annotation semantics. Expose field-level corrections
in help and forms. Never invoke the writer for live feedback.

A [presentation hint](HOPE-311--Semantic-Design-System.md) affects only
its adapter. Preserve the underlying type. Static inspection may describe
known syntax but must never execute metadata constructors. The board's
`hug.Page` result serializes as an object with `items` and `next_cursor`
in JSON and CLI output. The table consumes the same two attributes.

Apply [public field selection](HOPE-317--Public-Data-Contracts.md) to every record in a page. A type annotation never overrides private names.

## A record through its lifecycle

Try a nested task with a required project, an optional note and a generated
timestamp. Include an ordered list of line items. Preserve row identity
during edits and report errors by row and field. A public stored
`init=False` value may appear in an authorized result while having no
input. Never run a factory, property getter or post-init hook to discover
or preview it. Validate the actual returned value independently.

An embedded dataclass alone cannot authorize a lookup. See the
[relationship decision](HOPE-335--First-Class-Data-Modeling-and-Relationships.md).
A date picker alone cannot identify an instant. See the
[time draft](../drafts/HOPE-9999--Time-in-Applications.md).

## [First-Class Data Modeling and Relationships](HOPE-335--First-Class-Data-Modeling-and-Relationships.md)

Preserve annotated integer links and nullable references. A type name alone cannot choose a collection.

## Collection uniqueness

Resolve literal [Unique](HOPE-332--First-Class-Invariants.md#unique-text-at-commit)
on text or a reusable Annotated alias without querying a collection. Keep
computed options opaque. Preserve ordinary text controls and Python values.
