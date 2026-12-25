# What to bring forward from earlier projects

Design notes for the [Hug 3 roadmap](HOPE-300--Hug-3-Roadmap.md), based on a source review.
The examples are experiments for discussion. The linked HOPEs record the accepted decisions.

## The first two experiments

1. **Explain a generated tool.** Keep `hug ui calculate_shipping` as the
   first milestone. Give each inferred field a human-readable explanation.
   Can a developer change the UI by editing ordinary Python after reading it?
2. **Compose two tools.** Build a message board from a form and an independently
   paginated list. Can a developer change one without learning how the other
   handles a request?

These test different claims. The first tests how quickly a person can start.
The second tests how much code they have to own as the application grows.

## GuiBuilder and WebBot · make a component describe itself

GuiBuilder's property editor looks up a selected element in a factory,
reads its properties, chooses an editor for each type and displays help.
WebBot's bundled WebElements supplies that metadata. Its controls even
describe the events they emit. This is useful before anyone builds a designer.

For Hug, keep two descriptions. The [function](HOPE-304--Function-Description.md)
owns the parameters, types and behavior. A form instance owns labels, order,
controls and success behavior. A page can show the same function twice with
different labels. Neither view changes the CLI or the other form.

Try this output for [local inspection](HOPE-306--Local-Tools.md).

```text
$ hug inspect calculate_shipping
file.py:1  calculate_shipping
  weight          number field    required because no default was supplied
                  float permits fractional values
  international   checkbox        starts unchecked because the default is False
  result          automatic       no return type declared
```

For a static target, show only what the source proves. Mark uncertain mappings
as unresolved. The proposed [`--json` mode](HOPE-306--Local-Tools.md#explain-an-inferred-control) could expose the same decisions and their
origins to editors. Omit secrets, live values and arbitrary executable objects.

**Small test.** Change `weight: float` to `weight: int`. The explanation,
control step, CLI conversion and JSON schema must change together. Changing
only the browser label must leave all four type decisions intact.

Defer a visual editor. Once the component vocabulary settles, a property
panel can edit a constrained set of presentation values. Reject stale field
names after a rename. Preview from sample data without calling a write
function. Avoid a second application definition in XML or generated Python.

## WebBot · make the unit of customization a field

WebElements' `BaseField` groups a label, input, actions and error area.
`AutoField` lets a different input occupy that same structure. This is a
particularly good boundary for [Hug's browser UI](HOPE-307--Browser-UI.md).

Ship the field wrapper first. If a developer replaces a single-line input
with a multiline editor, keep its submitted name, label association, help,
required state, error text and keyboard focus behavior. Leave validation in
the shared binder. A custom widget should not need its own HTTP handler.

The table and pager are also separate in WebElements. Keep that separation,
but let a data source answer a bounded page request without computing a total
or loading every row. Offer Next when a continuation exists. Only offer Last
when the source supports it.

## DynamicForm · give each interaction a boundary

DynamicForm routes requests to nested controls and separates populating
inputs, validating, processing an action and preparing the next display.
WebElements connects signals to receivers. Start with one useful connection
in Hug, a successful action refreshing a specific view.

Here is a sketch for an [authored page](HOPE-308--Websites.md). Assume
`create_post(email, text)` validates and saves a post, and
`recent_posts(cursor=None, limit=20)` returns public rows and a continuation.
Both remain independently callable. The table reads only on explicitly
declared view operations.

```python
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
            refresh_on=composer.success,
        ),
    )
```

Use the **form instance** as the event source. Two forms using the same
function may have different audiences or update different lists. Give each
a stable page-local identity. Resolve actions against the page's declared
components. A browser must never choose an arbitrary Python function to run.

| Interaction | Expected behavior |
| --- | --- |
| First visit or preview | Show a clean form. Never call the writer. |
| Submit invalid text | Keep email and message, focus the error, perform zero writes. |
| Submit valid text | Confirm the save, retain email, clear and refocus text. Reset its touched state so an empty required field stays quiet. |
| Refresh fails after a save | Say the post was saved and offer to reload the list. Retrying that read must never resubmit the post. |
| Page through older posts | Preserve the cursor. Offer “New posts” when a newer page exists. |
| A second browser adds a post | With explicit polling enabled, refresh only the list. Preserve the draft and ignore an older response arriving late. |
| Access is denied | End processing before the protected read or write, including direct requests for individual components. |

Begin with server-rendered HTML, ordinary form submission and a redirect
after a successful write. Test with JavaScript off. Then enhance just the
form and list to preserve unsent edits and focus across partial updates.
Full navigation cannot preserve arbitrary unsent sibling fields by itself.
Measure that behavior separately. Cross-browser updates need an explicit
policy. A local success event cannot notify a different browser.

## RedisStore · give storage operations precise names

RedisStore's `RedisInteger.increment` maps a useful Python operation to one
backend operation. Keep that clarity. Its collection wrappers also show
where the analogy breaks. A list slice passes Python's exclusive stop to
Redis's inclusive range endpoint, and some iteration paths fetch everything.

For the board, start with an injected store exposing just `add` and
`recent`. Use an in-memory implementation for tests and a small SQLite
implementation to demonstrate persistence across restarts. Try Redis only
when a concrete use case calls for it. Keep application records separate
from browser session state.

- Make limits, ordering and continuation explicit. Test 21 records with
  a page size of 20, including an insertion between page requests. No
  overlap or gaps among the original records. Use a unique tie-breaker.
- Scope reads and writes to the authorized audience. Project public fields
  before rendering or serializing. Check that email never appears in the
  public list response, even in hidden data.
- Keep network access out of string formatting, truth tests and previews.
  Avoid implicit pickle loading, global client replacement and automatic
  caching of arbitrary function calls.
- Keep storage and publication opt-in. A dataclass alone grants neither.

## Decisions to revisit after the board

Try declarative visibility and enabled states only if repeated use cases
justify them. A disabled control can guide the user but cannot authorize an
action. Defer tabs, charts and searchable tables until their keyboard
behavior and reader costs are clear. Keep declarative connections small
enough that the author can trace every request from the page definition.

See the [board benchmark](HOPE-316--The-Fifteen-Minute-Application.md)
for the full exercise and the [roadmap](HOPE-300--Hug-3-Roadmap.md#reading-guide) for
the individual proposals.

## Portray

Portray demonstrates the idea behind Hug 3 with a tool people actually
use. Its `portray/api.py` defines operations for preview, export, serving,
configuration and publishing. In `portray/cli.py`, five bindings select
those functions. One customizes the presentation of a configuration
dictionary. There is no second set of signatures for the terminal.

Carry that idea into [local tools](HOPE-306--Local-Tools.md#register-imported-functions-without-wrappers).
A command should be able to live in a different module from its function.
Help should follow a changed parameter without requiring a wrapper edit.
Test with a lightweight pair of reporting functions before tackling Portray's
own dynamic imports and optional dependencies.

Portray also gives us a practical interpretation of
[HOPE 257](HOPE-257-Documentation-Guide-for-Hug-Code.md).
Write the reasoning in Markdown, keep the facts in the signature and make
both discoverable together. Its renderer builds temporary input and output
trees, creates navigation from guides and adds generated reference pages.
The server can refresh a preview. The public API also exposes the effective
configuration, which is useful when conventions surprise the author.

The [documentation proposal](HOPE-314--Project-Documentation.md) starts with
a single unpackaged file. It limits the default inputs, explains where each
choice came from and uses static descriptions so missing runtime dependencies
cannot block a guide build. Keep preview, export and publishing separate.
Avoid executing the project to generate its reference, inheriting a generator
dependency stack by default or deleting a destination during a rebuild.

## Source trail

Paths below are relative to the named repository at the reviewed revision.

| Repository | Starting points |
| --- | --- |
| Portray `f8b6d66` | `portray/cli.py`, `portray/api.py` lines 16–161, `portray/config.py` line 48, `portray/render.py` lines 29–175 and `tests/test_api.py` for external registration, preview, configuration, temporary builds and custom navigation |
| GuiBuilder `91d1807` | `GuiBuilder/GuiBuilder.py` lines 92, 321, 731, 819 and 872 for property editors, filtering, preview selection and documentation |
| DynamicForm `cb64b9c` | `DynamicForm/RequestHandler.py` lines 130–198 and `DynamicForm/PageControls.py` lines 189–226 for routing, access decisions and processing order |
| WebBot `81a1fcf` | Under `instant_templates/create_webbot_appengine/WebElements/`, see `Fields.py` lines 35 and 256, `DataViews.py` line 34, `Navigation.py` line 42, `Factory.py` line 30 and `Connectable.py` for field composition, paging and signals |
| RedisStore `3364905` | `RedisStore.py` lines 52, 422, 548 and 742 for cache behavior, counters, list slicing and sorted-set iteration |

The proposed experiments reuse ideas. They do not require bundling the old
frameworks, copying their implementations or maintaining a compatibility layer.
