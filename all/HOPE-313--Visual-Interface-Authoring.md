# HOPE 313 -- Visual Interface Authoring

| | |
| --- | --- |
| HOPE: | 313 |
| Title: | Visual Interface Authoring |
| Author(s): | Timothy Crosley <timothy.crosley@gmail.com> |
| Status: | Accepted |
| Type: | Standards Track |
| Created: | 24-Dec-2026 |
| Updated: | 24-Dec-2026 |

Part of the [Hug 3.0.0 roadmap](HOPE-300--Hug-3-Roadmap.md). Examples describe the intended interface.

## Let people see and change inferred decisions

Explore `hug design calculate_shipping` after [composition](HOPE-309--Composable-Interfaces.md)
works. GuiBuilder's strongest idea was that metadata used by a component can
also drive its property editor. A developer who never opens the designer
should receive the same application.

## First session

1. Resolve the local target using [function discovery](HOPE-303--Function-Discovery.md).
   Open a loopback preview with a searchable component list, a tree and a
   property panel. Selecting a field in the tree highlights it in the preview.
2. Show the current control, where its type and label came from, and which
   properties are editable. Use checkboxes for boolean properties, numeric
   controls for dimensions and selectors for enumerated choices.
3. Rename the Weight label to Weight (kg), move International below a hint,
   and change the submit caption. Preview with synthetic inputs and sample
   output. Preview never invokes a handler, loads a live table or saves data.
4. Show a diff, allow undo and require an explicit save. Reopen the design in
   a text editor and verify the same result through the normal renderer.

## A possible saved representation

For `file.py:calculate_shipping`, try an optional sibling `file.hug.toml`.
Scope overrides to the target. Persist only differences from inferred defaults.

```toml
[calculate_shipping]
button = "Get quote"
order = ["weight", "international"]

[calculate_shipping.fields.weight]
label = "Weight (kg)"
hint = "Include packaging."
```

Apply inferred defaults first, then saved overrides, then explicit authored
page settings. Show the winning source in inspection. A UI-only label cannot
rename the command flag, convert units or change validation. Only allow
declared presentation properties. Reject code, event handlers, credentials,
access rules, paths to arbitrary imports and unknown keys. Never rewrite
Python or serialize a live widget tree.

If `weight` becomes `mass`, report the stale key and location. Offer to
remap or discard it. Keep the original file untouched until the developer
chooses. Never silently hide a required field. Detect concurrent file edits
before saving.

## Review gate

Start with [inspection](HOPE-306--Local-Tools.md) and a hand-edited override
fixture. Test preview with a writer that raises if called. Save and reopen,
then delete the override and confirm the original interface returns. Compare
the CLI, JSON schema and Python signature before and after. Only build the
visual editor if these tests pass and the board reveals repeated layout work.
The file name, format and editor remain exploratory.

The palette follows [public data contracts](HOPE-317--Public-Data-Contracts.md). Reject an override that selects a private member. Reuse [editor diagnostics](HOPE-324--Editor-Integration.md).
