# HOPE 315 -- Performance

| | |
| --- | --- |
| HOPE: | 315 |
| Title: | Performance |
| Author(s): | Timothy Crosley <timothy.crosley@gmail.com> |
| Status: | Accepted |
| Type: | Standards Track |
| Created: | 24-Dec-2026 |
| Updated: | 26-Dec-2026 |

Part of the [Hug 3.0.0 roadmap](HOPE-300--Hug-3-Roadmap.md). Examples describe the intended interface.

## Define the ambition

Aim to be the fastest way to turn ordinary Python into a working tool.
Measure three outcomes separately. How soon can someone use it? How much
work can it sustain within a latency budget? How quickly can someone make
the next change? A win in one category cannot stand in for another.

These are proposed engineering targets for a pinned reference machine.
Use the [first Rust measurements and subsequent trials](https://github.com/hugapi/hug/blob/477b39fe/BENCHMARKS.md)
as development baselines. A shared workstation does not establish release
performance on a pinned reference machine.

## First scorecard

Use the [shipping example](HOPE-300--Hug-3-Roadmap.md#the-first-five-minutes) with no third-party
imports. Measure externally with a monotonic clock. Fresh launches include
process creation, worker startup where required, output and exit for one-shot
commands. Use a warm filesystem and no running Hug processes or persistent
index. Report cold filesystem and repeated in-process numbers separately.

| Task | Start and finish | Initial stretch target |
| --- | --- | --- |
| Native help | Launch to complete stdout and exit | p95 ≤ 5 ms |
| Inspect a named function | Launch to correct report and exit, 100 files of 100 lines | p95 ≤ 25 ms |
| Large project discovery | Launch to report and exit, 10,000 files of 100 lines | p95 ≤ 500 ms |
| CLI invocation | Launch to correct Python result and exit | p95 ≤ 75 ms |
| Open the HTML form | Launch to first complete usable form over loopback | p95 ≤ 150 ms |
| First HTML result | Same launch through a token-bearing POST and correct rendered answer | p95 ≤ 200 ms |
| Edit and reload | Atomic source save to first response proving the new default | p95 ≤ 250 ms |
| Warm JSON request | Loopback POST to complete validated Python result at 1,000 requests/s, single worker | p99 ≤ 2 ms |
| Warm form submission | Same load with session, CSRF, Python and HTML rendering | p99 ≤ 5 ms |

Use at least 100 launches per startup case. For reload, alternate two
observable defaults over 100 saves so a stale response cannot pass. Exclude
browser launch from protocol measurements. Separately report first visible
form and first keyboard interaction in a real browser. Keep baseline HTML forms
usable with zero required JavaScript. Report install time in a clean environment
and first result from an empty directory alongside the protocol timings.

Measure the [progression](HOPE-331--Progressive-Complexity.md) in a
separate series. Start with the plain greeting. Add a defaulted integer,
then one bound on it, then a second independent tool. At each step record
the time to accept input and show a correct result in each application
host. Record imports, plans built and application files the developer had
to maintain. Remove the second tool and repeat. Investigate any unrelated
startup work, such as opening a database for a stateless function.

### Measure availability during each edit

Count previous answers, refused connections, resets, unavailable responses
and unexpected results separately. In the [first Linux handoff trials](https://github.com/hugapi/hug/blob/477b39fe/BENCHMARKS.md#listener-handoff-on-linux),
all three builds eventually served 100 correct edits. One saw 757 refused
connections, another saw 650 explicit 503 responses and no refusals.
Neither was continuously available. Keep the polling interval and request
method in the report. Only repeat an operation known to be safe in the
benchmark. Never automatically replay an application write.

## Throughput that includes Python

Run all cases with equivalent inputs, outputs and validation. The primary
case sends `{"weight":10,"international":true}` to `POST /calculate-shipping`
and expects the JSON number 45. Verify values, status and content type.
For HTML, acquire a real session and token and verify the displayed result.

| Workload | Question |
| --- | --- |
| Native constant response, diagnostic only | How much time is spent on HTTP and transport? |
| Python constant, then typed shipping | What does invoking Python cost? What does binding add? |
| Invalid weight | Do we reject it with the expected error and zero calls? |
| Async function awaiting a controlled 10 ms delay | Can unrelated requests progress during a wait? |
| CPU-bound Python, one and multiple workers | Where does interpreter or process capacity limit throughput? |
| Paginated board, SQLite reads and writes | What happens when storage dominates? |
| Two corrections from one revision | What does enforcing a transition under contention cost? |
| Large streamed output and slow clients | Are buffers bounded and resources released on disconnect? |

For the correction workload, record committed and refused latency
separately. Require [the same invariant](HOPE-332--First-Class-Invariants.md)
in every candidate. Two valid contenders in the same scope produce one
commit and one stale refusal. Verify the winning content, original
identity and timestamp, unchanged count and untouched neighboring rows.
Discard a timing as evidence of speed if these checks fail. Report the
failure with the run. Count refresh attempts separately from writer calls.

Warm for 10 seconds. Run for 60 seconds per offered load. Schedule requests
at a fixed rate and measure from intended send time to completion so stalls
are visible. Step the rate up until the latency budget breaks, then narrow
the interval. Report the highest sustained correct responses per second
meeting the p99 budget with no unexpected errors, timeouts or dropped work.
Report overload and recovery separately. Verify the client has capacity
to drive the load. Do not treat client saturation as server capacity.

## Comparisons worth publishing

Compare the same Python function with a minimal FastAPI application for
JSON and an equivalent Typer command for CLI. Include their normal validation
and formatting paths and disclose unmatched semantics. Use a direct Python
call and a minimal Python script as cost controls. No second Hug implementation
is required. Compare the form to another stack only if the interaction,
session checks and output are equivalent.

Pin versions, hardware, CPU quotas, operating system, interpreter, worker
count, transport, keep-alive, logging and payloads. Benchmark release builds.
Start with one worker and equal CPU and memory limits. Publish scaling curves
separately. Alternate candidates and repeat at least five times. Publish all
runs, p50/p95/p99 where sample sizes support them, errors, throughput,
peak process-tree memory, CPU time per successful request and raw commands.
Show per-workload results. Only claim a lead where reproducible data supports it.

## Build performance into the first pull request

1. Check in deterministic project generators and answers. Include namesakes,
   nested packages and a module that would leave a marker on import. Assert
   no Python process for static commands and no import marker.
2. Add timing around discovery, interpreter launch, import, plan construction,
   serving, binding, Python execution and rendering. Keep detailed tracing
   opt-in. Time externally with tracing disabled for the headline score.
3. On every change run correctness checks and deterministic work counters.
   Assert no repeat inspection on warm paths. Use a dedicated runner for
   timing comparisons and archive raw results with the revision.
4. Investigate a repeatable slowdown above 5% relative to the last accepted
   run when it exceeds measured noise. Profile before optimizing. Record
   deliberate trade-offs, especially accessibility, safety and diagnostics.

Keep the [unaided development exercise](HOPE-316--The-Fifteen-Minute-Application.md)
on the scorecard. Shortening launch time while forcing a developer to maintain
a second schema would miss the goal.

Use [performance attribution](HOPE-323--Observability-and-Performance-Attribution.md) to distinguish queueing from execution and verify recovery under overload.
