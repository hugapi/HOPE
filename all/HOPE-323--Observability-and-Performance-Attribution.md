# HOPE 323 -- Observability and Performance Attribution

| | |
| --- | --- |
| HOPE: | 323 |
| Title: | Observability and Performance Attribution |
| Author(s): | Timothy Crosley <timothy.crosley@gmail.com> |
| Status: | Accepted |
| Type: | Standards Track |
| Created: | 24-Dec-2026 |
| Updated: | 26-Dec-2026 |

Part of the [Hug 3.0.0 roadmap](HOPE-300--Hug-3-Roadmap.md). Examples describe the intended interface.

## Explain where time went

`hug profile app.py` starts a local instrumented run of a trusted app.
Display time spent in discovery, interpreter startup, import, planning,
admission, routing, binding, Python execution, serialization and rendering.
Separate startup from warm samples. Identify nested or overlapping spans
so totals are meaningful. Report distributions and sample counts. Never
invent a Python application time when only total callback duration is known.

Aggregate by method and route template. Exclude raw paths, arguments,
response bodies, private fields and credentials. Keep export off unless
explicitly configured. Optional tracing follows OpenTelemetry conventions.
Local reports need no external collector. Measure cost with profiling
disabled, enabled locally and exporting.

Profiling observes the selected workload. Starting a profile must never
submit a form, replay a write or generate test traffic. When profiling an
explicit [invariant check](HOPE-332--First-Class-Invariants.md), separate
input generation, reset and shrinking from application time. Count
attempted cases and actual calls separately. Count zero calls for a
pre-dispatch rejection. Count one for an input error raised by the
handler or a failed result check. A failed
refresh after a committed write belongs to the reader. Verify that enabling local
profiling on a fixed run preserves the invocation count and excludes
counterexample values and replay data from traces.

## Test capacity under failure

Set a finite queue and admission deadline per worker. Refuse excess work
before invocation with a clear unavailable response. Never run an expired
queued request later. Track queue wait, depth, refusals, active calls,
client cancellations, unknown write outcomes and recovery time. A timed-out
in-flight write might have committed. Never silently retry it.

Mix slow callbacks, cheap calls and static assets. Saturate, remove load,
then verify bounded memory and recovery. Compare identical applications on
different servers before attributing gains to the framework. Include a
Granian comparison where the same app can run. Keep rejected requests in
the denominator. See [measurement rules](HOPE-315--Performance.md) and
[overload research](Research-Development-Practices.md#6-measure-waiting-and-overload).
