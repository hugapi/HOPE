# HOPE 326 -- Native and Web Interfaces

| | |
| --- | --- |
| HOPE: | 326 |
| Title: | Native and Web Interfaces |
| Author(s): | Timothy Crosley |
| Status: | Accepted |
| Type: | Standards Track |
| Created: | 25-Dec-2026 |
| Updated: | 28-Dec-2026 |

## One application, two first-class interfaces

Developers can run both an application and [hug studio](HOPE-313--Visual-Interface-Authoring.md)
in a native desktop window or in a browser. Native means an installed
interface with independent rendering, keyboard navigation and platform
accessibility. It must work without a browser, HTML rendering, JavaScript
or a WebView. Websites retain ordinary forms and links without mandatory scripting.

Start with one command and one ordinary Python file. A developer
chooses an interface without first choosing an editor, build system or
server. These are independent ways to use the same function.

```sh
hug ui calculate_shipping
hug web calculate_shipping
hug design calculate_shipping
hug design --web calculate_shipping
```

Follow [Progressive Complexity](HOPE-331--Progressive-Complexity.md)
with the unannotated greeting. Enter `007` and preserve the leading
zeroes. Add a defaulted repeat count, then a second function and open
the directory. A saved label override for the first function must
survive adding the second. Reset the label from the other studio host
and check that both apps again use the current inferred label. The
Python file is unchanged by both presentation edits.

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

The release uses Flutter for applications and studio. Select semantic
HTML explicitly with `hug web --html`. Retire Qt after parity checks.
Follow the
[Flutter packaging decision](HOPE-330--Flutter-Application-Rendering.md)
for replacement hosts. CLI and server use must not pull in a desktop
toolkit. Missing desktop dependencies or a missing display should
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

Test [First-Class Invariants](HOPE-332--First-Class-Invariants.md)
across hosts with the same disposable log. Open one entry in a desktop
window and in a browser under the same authorized account. Save the
desktop correction. The older browser submission must fail against the
current revision, even if its local check passed. Reverse the hosts
and repeat the [storage checks](HOPE-312--Application-Storage.md#when-an-append-only-log-needs-corrections).
If a host cannot preserve the revision or scope, explain why saving is
unavailable before the user invests in a draft.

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

For [library targets](HOPE-328--Using-Existing-Python-Libraries.md) and
[project browsing](HOPE-329--Adaptive-Application-Discovery-and-Layout.md),
check all four hosts against the same import-free catalog. Review the
selected callable and input evidence before trusted use. Preserve authored
access boundaries and leave dependencies read-only.

## Choose the output independently

Exercise each editor host against each application host. Switching preview
targets retains the draft and trust boundaries. Starting a real run
requires explicit context and must never launch another renderer on
failure.
See [Visual Application Authoring](HOPE-333--Visual-Application-Authoring.md).

## [First-Class Terminal Applications](HOPE-336--First-Class-Terminal-Applications.md)

Include terminal interaction in cross-renderer acceptance. Keep shell automation and semantic websites independent.
