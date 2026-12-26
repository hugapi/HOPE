# HOPE 330 -- Flutter Application Rendering

| | |
| --- | --- |
| HOPE: | 330 |
| Title: | Flutter Application Rendering |
| Author(s): | Timothy Crosley |
| Status: | Accepted |
| Type: | Standards Track |
| Created: | 25-Dec-2026 |
| Updated: | 26-Dec-2026 |

## One application across device sizes

Flutter is the shared application renderer for hug applications and hug
studio on desktop, mobile and the web. This foundational decision supersedes
the toolkit choice in [HOPE 326](HOPE-326--Native-and-Web-Interfaces.md).
Keep semantic HTML for websites, documentation and progressive enhancement.
A developer can still serve a useful page with scripting disabled.

A person should be able to build a small tool on a laptop, use it offline
on a phone, and change one Python definition when the workflow evolves.
They own their data, corrections, validation, permissions and presentation
decisions. hug owns the Dart, platform runners, build tools and adapters.
A normal project needs no Flutter SDK, Dart source, generated application
shell or editor metadata to use a prebuilt runtime.

Follow [Progressive Complexity](HOPE-331--Progressive-Complexity.md)
through a change of screen size. Open two independent tools side by side.
Narrow the window until they stack, add a label to one and widen it again.
Keep both drafts and their separate results. Remove the label override
and verify that the layout still adapts. A desktop author need not design
a phone layout or accept a device permission to reach this point.

## Commands and boundaries

Keep `hug ui` and `hug web` for applications and `hug design` and
`hug design --web` for studio. The editor host never selects an application's
authority or deployment. During migration, expose Flutter explicitly with
`--flutter` on each command. Keep working paths until their replacements
pass acceptance. Reject unsupported actions visibly without switching hosts,
downgrading access checks or invoking a second handler.

- Use the same Rust descriptions, field identities, presentation settings,
  adaptive hierarchy, bindings and validation. Share widgets between live
  apps and inert studio previews. Preserve zero, false, null, omitted values,
  choices and errors. Keep private values and provider state out of views.
- Use an independent native Flutter engine. A desktop process can exchange
  bounded messages over private pipes with the selected runtime. It needs
  no HTTP listener or WebView. A browser uses a separate origin-checked
  session. Restrict requests to the selected app and declared operations.
  Never expose a general Python evaluator, file browser or method dispatcher.
- Keep discovery and studio previews import-free. A live application is a
  deliberate trust decision. Reads require their own authorization. A
  successful action may refresh linked views, clear named inputs and move
  focus. A failed read never resubmits a write. Preserve unrelated drafts,
  position, keyboard focus and error context through reflow.
- Design for installable phone packages, platform permissions, touch,
  accessible text scaling, screen readers, safe areas, backgrounding and
  durable storage. Bundle a compatible local runtime for offline-capable
  dependencies. Identify unsupported dependencies before packaging. A remote
  backend requires an explicit choice of endpoint, transport, authentication
  and data policy. Never silently move data to a service.
- Keep studio edits reviewable under [HOPE 325](HOPE-325--Application-Authoring.md).
  Use the same inspection, exact diff, save, stale check, undo and recovery
  on all hosts. Keep application releases independent of studio.

## Which side enforces a rule?

Apply [First-Class Invariants](HOPE-332--First-Class-Invariants.md) in
the trusted runtime. Flutter can explain a rule and offer immediate
feedback. Repeat the submission without its widget checks. For a bound
nonnegative weight, reject a negative value with zero handler calls.
With an output guarantee, suppress a negative quote after one call and
show an application failure. A presentation change cannot move either
check into Dart alone.

Exercise a log correction across backgrounding and resume. Change the
entry from a second session while the first is suspended. On return,
recheck access and the current revision before commit. A stale draft
cannot overwrite the change. Losing access retires the protected view.
For a committed correction followed by a failed history refresh, resume
and retry the read only. Reopen and verify that exactly the intended
note changed, preserving the scoped identity, timestamp and entry count.

## Evidence

First verify a named function and two compact forms on Linux and in a
browser. Test both studio hosts with a presentation edit. Reopen saved
source outside studio. Exercise a disposable local activity journal from
an empty directory with timestamped choices, optional notes, validation,
linked history, correction, restart and a newly added choice.

Before switching defaults, repeat the interface suite on supported platforms
with packaged artifacts. Include denial, revoked access, interrupted writes,
keyboard and assistive technology, resize, offline startup, updates and
rollback. Measure install size, first usable frame, memory and interaction
latency. Check a website separately with JavaScript off. A narrow browser
or simulated widget test cannot certify phone installation, offline execution,
platform accessibility or application-store readiness. Record the evidence
for each host and runtime separately.
