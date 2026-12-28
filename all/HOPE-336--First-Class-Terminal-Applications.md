# HOPE 336 -- First-Class Terminal Applications

| | |
| --- | --- |
| HOPE: | 336 |
| Title: | First-Class Terminal Applications |
| Author(s): | hug 3 development team |
| Status: | Accepted |
| Type: | Standards Track |
| Created: | 28-Dec-2026 |
| Updated: | 28-Dec-2026 |

## The smallest useful change

This is a foundational renderer decision. Start with ordinary Python.

```python
def greeting(name):
    return f"Hello {name}!"
```

Run `hug tui greeting` from an interactive terminal. Type 007, submit and
see Hello 007! Add a second function and open `hug tui .`. No wrapper,
page, terminal dependency in the project, theme or generated code is
required. Keep shell commands and pipes useful for scripts. An interactive
application is an explicit choice. Never take over redirected input or
output, start an HTTP server, or silently switch to another renderer.

The same Python, Rust description, binding, validation, access checks,
event graph and public projections drive terminal and graphical apps.
Flutter owns graphical applications. Semantic HTML owns websites.
Terminal rendering owns cells, focus, commands and input events.
Neither selecting a renderer nor changing a viewport grants authority,
chooses a storage provider, moves execution or publishes a route.

## Interaction contract

* A public site menu becomes reachable tabs. Show the current destination,
  preserve Back, support numbers and arrow keys, and expose the same
  actions through pointer hit targets. A keyboard alone suffices. Provide
  discoverable commands, contextual help, jump/search and mnemonic labels.
  Editing text takes priority over global keys. Cancel closes one layer.
* Reflow panes by available cells. Stack or scroll when narrow. Keep
  drafts, errors, cursor, selected stable key and reading order across
  resize. Recompute mouse regions after every frame. Support Unicode cell
  widths, monochrome, reduced glyph sets, high contrast and text summaries.
  Never convey meaning by color alone. Restore echo, cursor, mouse and
  terminal modes on exit, interrupt and failure. Treat escape sequences
  and pasted control characters as untrusted data.
* Present typed controls, nested records, repeated fields, choices,
  references, dates and validation where bound. Distinguish omitted,
  empty, null, zero and false. Preserve identity apart from public labels.
  Do not offer a broken partial submission when a required control cannot
  be represented. File access and clipboard transfer need explicit consent.
* Render records as navigable tables or stacked rows. Offer local search,
  selection, paging, sorting, summaries, lists, calendars and chart views.
  Expose exact values and units alongside graphics. Derive alternative
  views only from authorized, projected cells. Distinguish a page from
  a total over a range. Page movement must respect opaque continuations.
* A row selection fills a draft only. Carry identity and observed revision
  through correction without allowing either to be retargeted. Confirm
  replacement of dirty work. A stale correction cannot overwrite newer data.
  Run the declared success effects once. Failure of a subsequent read
  leaves the write committed. Retry reads separately. Timer redraw, resize,
  chart expansion, typing and focus changes dispatch no application work.
  Explicitly distinguish observation, polling, reminders and device alarms.

## Trust and packaging

Use the same source-first discovery and review rules as
[adaptive layout](HOPE-329--Adaptive-Application-Discovery-and-Layout.md).
Static browsing, completion and Studio previews must not import a project,
open its database, read credentials, or invoke providers, handlers or
predicates. Explain unsupported targets before effects wherever possible.
Bind reviewed runs to their source, settings, selection and authority.
Do not interpolate untrusted arguments into shell commands.

For protected pages, prompt on the controlling terminal with echo disabled.
Keep credentials out of arguments, environment handoffs, transcripts,
history, errors, previews, project files and exports. Reauthorize operations.
Discard protected views, drafts, selections and cursors on denial or expiry.
Remembering a login requires an explicit policy, a visible user choice,
a bounded lifetime, platform secret storage and a way to forget it.
A missing keyring leaves session-only use available. Warn about shared
screens, scrollback, terminal multiplexers and remote hosts.

A terminal installation must work with a compatible runtime, without a
display server or graphical client process. Verify a terminal-only install
without requiring graphical artifacts as a distribution gate. Probe
capabilities and reject incompatible versions. Record actual OS, terminal,
SSH, locales, width and input support separately. Document limitations.

## Studio

A developer can begin in Studio or Python. Compare a synchronized terminal
preview at 80×24 and 40×16 with graphical targets. Simulate keyboard and
pointer use on public synthetic examples. Inspect focus order, overflow,
fallbacks and effective rule origins. Override terminal-specific layout,
density, shortcuts and result presentation without copying logic. A
terminal selector is distinct from native and web. Reset inherits again.
Show a small exact diff, undo, redo, stale refusal and recovery. Keep
provider configuration and policy independent. Launch a real terminal
with contextual review and no implicit submission. Both editor hosts
must explain when a local terminal bridge is unavailable.

## Acceptance through Household Clock

Use a disposable fictional journal. Never require a family's records,
phone, database, sign-in or cloud account. The bespoke client is a
behavioral reference. A feature counts as framework parity only when the
same authored application runs independently and needs no special renderer
branch for this fixture.

1. Start empty. Define activities with icons, optional units, stopwatch
   or countdown and repeat from start or completion. Configure a home
   action. Create, rename and edit while preserving references.
2. Log now, backdate, start, cancel and finish. Require quantity when
   configured, allow zero, preserve original units. Show elapsed, remaining
   and overdue times. Close and reopen with durable identity.
3. Exercise two signed-in fictional users, denied and revoked access,
   stale revisions, interrupted saves and one explicit idempotent retry.
   Correct a row without a write on selection. Confirm removal. Verify
   one accepted write, one linked refresh and independent read recovery.
4. Compare Day, Week and Month by local finish time. Include a 23-hour
   and 25-hour day, a leap month and a year boundary. Four logs of 120 ml
   show 480 ml over four logs. Separate changed units. Count unmeasured
   events. Include data beyond one page and drill down to exact bins.
5. Exercise both Studio hosts, installed terminal and independent graphical
   apps with shared data and controls. Run keyboard-only, mouse, resize,
   interrupted input and no-display trials. Verify no data or permission
   change from styling. Record physical device alarms separately.

Track implementation and missing capabilities in the framework checklist.
Acceptance of this contract does not certify any client or platform.
