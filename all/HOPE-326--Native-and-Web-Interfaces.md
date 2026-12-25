# HOPE 326 -- Native and Web Interfaces

| | |
| --- | --- |
| HOPE: | 326 |
| Title: | Native and Web Interfaces |
| Author(s): | Timothy Crosley |
| Status: | Accepted |
| Type: | Standards Track |
| Created: | 25-Dec-2026 |
| Updated: | 25-Dec-2026 |

## One application, two first-class interfaces

Developers can run both an application and [hug studio](HOPE-313--Visual-Interface-Authoring.md)
in a native desktop window or in a browser. Native means real desktop
widgets with independent rendering, keyboard navigation and platform
accessibility. It must work without a browser, HTML rendering, JavaScript
or a WebView. The browser experience retains ordinary forms and links
without mandatory scripting.

Try the same untouched Python function in both environments.

```sh
hug ui --native calculate_shipping
hug ui --web calculate_shipping
hug design --native .
hug design --web .
```

These explicit flags are the first experiment. Preserve current behavior
without a flag until the default is decided. If the chosen backend is
unavailable, explain how to install or select it. Never silently launch a
different interface. Evaluate Qt Widgets with optional PySide6 Essentials
first. Toolkit and default selection remain implementation decisions.
Keep web installs independent of desktop packages.

## Shared behavior

Use the same Python application, [binding rules](HOPE-304--Function-Description.md),
layout tree, presentation intent, permissions, domain logic and events.
The native adapter translates values to the same Rust binding plan.
Never infer authorization from a local account, an open window or a
function name. Require an explicit identity boundary for protected work.
An unavailable capability must fail visibly before invoking an action.
Keep native execution local. A desktop request grants no listener,
publication, arbitrary file access or background service.

Respect platform differences. Prefer native menus, dialogs, focus,
shortcuts, typography and accessible widgets. Reuse the semantics of
headings, instructions, errors, form actions, table columns and success
connections. Preserve unrelated drafts. A reset clears stale errors.
A failed refresh cannot replay a write. Do not translate arbitrary CSS,
HTML, templates or JavaScript into native code.

Use the same [authoring](HOPE-325--Application-Authoring.md) plans, exact
diffs, conflicts, undo and recovery in both studio interfaces. Switching
editor or application surface must not fork the user's Python or create
an alternative project format. Previews use inert descriptions. Only an
explicit trusted run may load project code.

## Evidence before release

1. From an offline installation, calculate 12.5 and 45.0 for weight 10
   through the same unmodified function. Repeat with the express choice,
   invalid input, correction, cancellation and a failed action. Check no
   handler ran for invalid input or preview.
2. Open a real board in both interfaces. Verify paging, private email
   projection, a saved message, retained draft, reset, focus, validation
   and an independent refresh. Exercise access denial and revocation.
3. Create a page in each studio, edit in the other, review, save, run,
   undo, recover and reopen. Confirm the same source and behavior with
   the editor absent. Check the native widget tree and run with browser
   launch disabled.
4. Verify platform installs, startup, responsiveness during slow work,
   shutdown, accessibility and packaging costs. Record omissions for
   each interface. A headless test does not prove desktop usability.
