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

## Renderer decision

[HOPE 330](HOPE-330--Flutter-Application-Rendering.md) selects Flutter for
desktop, mobile and browser applications and hug studio. Semantic HTML
remains first-class for websites, docs and progressive enhancement.

## One application, two first-class interfaces

Developers can run both an application and [hug studio](HOPE-313--Visual-Interface-Authoring.md)
in a native desktop window or in a browser. Native means an installed interface with independent rendering, keyboard navigation and platform
accessibility. It must work without a browser, HTML rendering, JavaScript
or a WebView. Websites retain ordinary forms and links without mandatory scripting.

Try the same untouched Python function in both environments.

```sh
hug ui calculate_shipping
hug web calculate_shipping
hug design calculate_shipping
hug design --web calculate_shipping
```

Use the same four commands with an application file such as `board.py`.
The studio host and the application renderer are independent choices.
Both use the same source, access rules, validation and actions. A native
launch never opens a web server as a fallback.

`hug web --no-open` prints the local URL without opening a browser.
`hug web --preview` uses source and sample inputs for an inert function
preview. Keep `hug ui --web` as an alternate browser spelling. Existing
`hug ui --preview`, `hug ui --no-open` and `hug design --no-open`
continue to select the browser. Reject an explicit `--native` in
combination with these browser options before importing the project.
Decorators and the meaning of explicit registrations stay unchanged.

During migration install `hug[native]` for desktop applications or `hug[native,studio]`
for the editor. Keep the base wheel independent of Qt for CLI, web and
server users. Missing desktop dependencies or a missing display should
produce a direct explanation of the install and browser choices.
Use the same explicit backend at the editor handoff so a version mismatch
cannot change the interface.

A trusted Python file declaring component pages opens its application.
Keep ordinary Python files available as function choosers. A qualified
target such as `file.py:calculate_shipping` always selects a function.
Use `--page /review` with `hug ui` or `hug web` to open an exact fixed page.
A protected desktop start needs `--sign-in` and its own provider. Never forward
the session to a different provider or fall back to the home page.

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

[Using existing libraries](HOPE-328--Using-Existing-Python-Libraries.md) is foundational. Browse public modules without importing them. Review the selected callable and input evidence before trusted use. Keep dependencies read-only.

[Adaptive application discovery and layout](HOPE-329--Adaptive-Application-Discovery-and-Layout.md) is foundational for private beta 1. Use the same import-free project model and preserve authored access boundaries across both applications and both studio hosts.
