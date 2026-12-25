# HOPE 323 -- Observability and Performance Attribution

| | |
| --- | --- |
| HOPE: | 323 |
| Title: | Observability and Performance Attribution |
| Author(s): | Timothy Crosley <timothy.crosley@gmail.com> |
| Status: | Accepted |
| Type: | Standards Track |
| Created: | 24-Dec-2026 |
| Updated: | 24-Dec-2026 |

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
