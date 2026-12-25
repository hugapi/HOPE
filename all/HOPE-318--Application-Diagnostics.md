# HOPE 318 -- Application Diagnostics

| | |
| --- | --- |
| HOPE: | 318 |
| Title: | Application Diagnostics |
| Author(s): | Timothy Crosley <timothy.crosley@gmail.com> |
| Status: | Accepted |
| Type: | Standards Track |
| Created: | 24-Dec-2026 |
| Updated: | 24-Dec-2026 |

Part of the [Hug 3.0.0 roadmap](HOPE-300--Hug-3-Roadmap.md). Examples describe the intended interface.

## Catch the error where the developer can fix it

```text
$ hug check board.py
board.py:26  HUG-FORM-001
  clear_on_success refers to "message".
  create_post accepts "email" and "text". Did you mean "text"?
  No application code ran.
```

Run the same checks during development and in CI. The default Rust pass
reads source only. Each finding has a stable code, severity, file and span,
related declarations, a reason, a suggested correction and the evidence
available. `--json` provides the same facts for editors. Keep machine output
on stdout and progress on stderr. Return 0 for success, 1 for errors and
2 for invalid invocation. With `--strict`, unresolved checks also fail.

## Check at the earliest reliable point

| Phase | Examples |
| --- | --- |
| Source | Invalid exports, literal route duplicates, misspelled reset fields, invalid public selections |
| Trusted `hug check --runtime app.py` | Load the selected module and check final registrations, provider availability and option collisions |
| Page construction | Resolve dynamic keys, action targets and refresh connections before dispatch |

Do not invoke arbitrary page builders, validators or actions to complete a
static report. Import itself can execute trusted code. Mark computed facts
unknown until their phase. A skipped check is never evidence of safety.

Compile one request-body decoder per route. Fan decoded fields out to the
binders. Reject two competing consumers or conflicting sources before a
request is accepted. Cache static and registration results per generation.
Recheck request-dependent authorization every time.

Test two duplicate routes with both locations, a computed export, a missing
dependency and an invalid field. Ensure static check creates no import
marker. Verify diagnostic parity between terminal and JSON. See the
[research on checks](Research-Development-Practices.md#2-catch-mistakes-before-the-first-request).
