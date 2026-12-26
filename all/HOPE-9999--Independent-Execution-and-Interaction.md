# HOPE 9999 -- Independent Execution and Interaction

| | |
| --- | --- |
| HOPE: | 9999 |
| Title: | Independent Execution and Interaction |
| Author(s): | Timothy Crosley |
| Status: | Draft |
| Type: | Standards Track |
| Created: | 26-Dec-2026 |

A proposed foundation for Hug 3. [HOPE 1](HOPE-1--HOPE-Purpose-and-Guidelines.md)
reserves 9999 for drafts. The commands illustrate the design.
Implementation evidence and release decisions belong in the framework
repository. This draft leaves the accepted [roadmap](HOPE-300--Hug-3-Roadmap.md)
in force.

## Change where the calculation runs

A small workshop wants to keep its pricing implementation on one
computer. The person taking orders prefers a native form. A colleague
needs the same calculation in a script. Neither needs a public website.

Start with `file.py`.

```python
def quote(weight: float, international: bool = False) -> float:
    """Quote a parcel by weight in kilograms."""
    return weight * (4.50 if international else 1.25)
```

Run `hug run quote 10 --international` for 45.0 or `hug ui quote` for
a form. Keep direct Python calls ordinary. No account, server, destination
registry, configuration file or cloud dependency enters the local path.

To try a separate execution process, start this in a trusted project.
Choose a fresh socket path inside a directory private to the user.

```sh
hug serve quote --socket ./quote.sock
```

In a second terminal in that directory, choose one interaction at a time.

```sh
hug inspect quote --on ./quote.sock
hug run quote 10 --international --on ./quote.sock
hug ui quote --on ./quote.sock
hug web quote --on ./quote.sock
hug ui --flutter quote --on ./quote.sock
```

Change only the interaction and keep the same executing process. Then
remove the destination and use the original local path. The socket
supports a same-user development trial. It grants no identity to
individual workshop members. Plain `hug serve quote` retains its
[loopback JSON contract](HOPE-306--Local-Tools.md).

Review the Lambda artifact offline with `hug deploy quote --aws --build
quote.zip`. For an authorized account, choose an existing execution role.
The first command below reads provider state. Review the exact change
and authorize its digest separately before applying it. Use the last
two commands independently to interact with that deployment.

```sh
hug deploy quote --aws --account "$account" --profile "$profile" --region "$region" --role "$role"
hug deploy quote --aws --account "$account" --profile "$profile" --region "$region" --role "$role" --approve "$digest"
hug ui quote --aws --account "$account" --profile "$profile" --region "$region"
hug web quote --aws --account "$account" --profile "$profile" --region "$region"
```

The browser still opens locally. The trusted local client uses the
developer's selected identity for private invocation. No new HTTP route
on AWS is required. A future named destination such as `--on staging`
must resolve visibly and unambiguously before sending any application
data. Keep the first local interaction free of that concept.

## Five decisions to review

| Decision | Owned by | Example of an independent change |
| --- | --- | --- |
| Behavior | Python function and its rules | Change the international rate |
| Interaction | Selected adapter and presentation | Replace a desktop form with a CLI |
| Execution | Explicit destination and deployed version | Move calculation to a trusted worker |
| Authority | Application policy and deployment grants | Revoke one operator without changing the form |
| State | Explicit collection and storage binding | Substitute a disposable store for a test |

Independence means the author can change one decision without restating
the others. A combination still needs to work. A caller lacking access,
a phone without connectivity or a store lacking conditional updates
may make a choice unavailable. Explain the missing capability and keep
the other choices intact. Never switch destination, identity, renderer
or storage implicitly. A destination choice cannot override a guard.

## One operation, two kinds of evidence

Preserve the [Rust execution model](HOPE-302--Native-Tooling-and-Python-Execution.md)
and [function description](HOPE-304--Function-Description.md). A local call
continues to use its prepared plan directly. A selected remote destination
introduces one explicit boundary for describing and invoking the selected
operation. Keep the launcher out of per-request forwarding. Only bounded
public data crosses that boundary. Callable handles, Python objects,
providers and compiled predicates stay in the executing worker.

1. Local discovery and previews read source without starting project
   Python. Never infer remote eligibility from a name, a visible control
   or permission to run a local helper. Require an explicit operation and
   preserve its registration, access checks and result projection. Refuse
   an ambiguous binding or unsupported provider before dispatch.
2. Remote inspection is explicit I/O. Show the destination and disclose
   possible cost and startup work. A trusted service may already have
   loaded application code. Isolate description from handler dispatch.
   Never invoke a handler, evaluate predicates, run examples or query a
   reader to discover a shape. A cold start that imports project code
   must be identified as runtime activity. Keep static inspection offline.
3. A client may deliberately choose the remote description alone, for
   example `hug ui quote --on "$socket" --remote-only` from an empty
   directory using an absolute path to the socket. Never select that mode to
   work around unexpected local drift. The client needs no application
   source, dependencies or local import.
4. Authenticate the selected destination before sending inputs. Check
   permission to describe, invoke and read separately. A deployment may
   intentionally give the same principals those rights. Report that
   limitation. Never trust client-supplied actor, role or storage scope.

Expose a versioned, declarative view of public names, supported kinds,
omission, nullability, safe defaults, public constraints and result shape.
Label unknowns. Allow approved documentation, examples and presentation
hints. Apply [public data rules](HOPE-317--Public-Data-Contracts.md) at
the origin. Exclude credentials, private defaults, arbitrary code, local
paths and provider state. A source file packaged with a function may
contain literal examples. Review those bytes even when the description
and test protocol omit them.

Treat incoming descriptions and results as untrusted. Bound bytes,
depth, counts and text. Reject duplicate fields, unknown required
features, invalid control references and unsupported versions. Render
plain text safely in the terminal, HTML and native widgets. A description
cannot choose a new endpoint, load scripts or files, open a URL, execute
code or name arbitrary methods. Keep browser origin and session
protections. A shared [Flutter client](HOPE-330--Flutter-Application-Rendering.md)
can render supported forms from the same view. Keep cloud credentials
out of the form, browser and distributed client.

## Pin the decision through submission

| Identity | What changes it | Required response |
| --- | --- | --- |
| Operation | Different application or public binding | Select explicitly, even for an identical signature |
| Destination | Different service, account, region or resource | Review before connecting |
| Contract | Changed input binding, visible rule, default or projected result | Compare before dispatch, refuse incompatible or unknown changes |
| Implementation | New package or deployed version | Report it even when the public shape is unchanged |
| Presentation | Changed local label or order | Re-render without redeploying behavior |
| Protocol | Changed message format or supported capability | Negotiate a supported version or refuse |

Bind a submission to the reviewed destination, operation, version and
contract. Check at the destination before invoking, including when a
deployment changed after the form opened. Pin an immutable target or
reject a stale generation. Report what ran in diagnostics separately
from the script's result stream. A contract match cannot establish
equivalent behavior, permission or trust. Start with exact comparison
of supported facts. Mark unresolved output or dynamic behavior explicitly.
A worker can enforce private checks without exposing their details.

Change the rate to 4.60. A compatible client should still work after
explicitly selecting the new version. An independent example expecting
45.0 must now fail. Change `weight` to `kilograms` while a form is open.
Refuse its stale submission without calling either version. Show the
affected field and let the user review a fresh description. Never
forward a draft across a change of destination or account.

## What happened to my request?

Apply [invariants](HOPE-332--First-Class-Invariants.md) at the trusted
boundary, including on handcrafted requests. Preserve missing, empty,
zero, false and explicit null values. Validate after binding defaults.
Keep authorization and transition checks at their required phases.

| Evidence | Report | Next action |
| --- | --- | --- |
| Reliable refusal before handler entry | Rejected, handler did not run | Correct input, access or destination |
| Handler entered and a checked failure came back | Execution failed or a correction was requested | Explain the safe correction, check effects separately |
| Confirmed validated result | Succeeded | Show only projected data, refresh linked readers |
| Delivery or execution may have occurred without a trustworthy result | Outcome unknown | Reconcile against authoritative state |

A field correction can come from inside a handler. A failed output
guarantee withholds the result and success events, even if a write
committed. A failed refresh retries only the authorized read. A deadline,
disconnect or cancellation cannot prove that work stopped. Never
automatically retry a consequential submission, including through an SDK,
proxy, redirected request or client resume. Apply [HOPE 9](HOPE-9--Built-in-Retries-and-Timeouts.md)
and test a lost reply with an independent write counter.

Recheck access on resume, refresh and each submission. Retire protected
views on revocation. Preserve unrelated drafts within the same authorized
session. A server restart must never cause pending input to execute.
Bound queues and deadlines, propagate remaining time where supported
and release acquired resources. Surface cold starts and wait time
separately from handler duration without logging submitted values.

## Deploy, invoke and publish separately

Deploy selected code to a reviewed resource. Invoke it only on an
authorized request. Publishing a URL, granting another principal access
or attaching an event source requires its own deliberate decision.

- Show exact files, runtime, dependency origins, architecture, owner,
  role, permissions, configuration, state, retention, exposure, expected
  sources of cost and recovery plan. Identify unknowns. Bind approval
  to the reviewed bytes and proposed changes. Recheck drift on apply.
- Keep a previously verified version available during an update. Detect
  an unchanged deployment. Report partial changes after interrupted work.
  Recover by reading actual state. Avoid replacing unrelated resources.
  Rollback selects code. Removing code retains durable state unless its
  destruction is separately authorized.
- A scheduled quote or queued workshop event requires a declared input
  mapping, trusted event source, retry policy, duplicate handling and
  failure destination. Acknowledging delivery cannot establish business
  success. For batches identify individual failures and ordering needs.
  Test duplicates before enabling delivery.
- A phone user's application membership differs from a developer's cloud
  identity. Use a trusted service to establish membership. Restrict any
  alternative invocation path that could bypass its checks. A device
  need never hold long-lived cloud credentials.

## Where state lives

For the workshop journal, a relative SQLite path belongs to the process
that opens it. Show that location to the authorized developer. A new
worker can own a different empty journal. Moving execution transfers
no data. Keep the existing database until an explicit migration has
been backed up, checked and approved. Never treat temporary Lambda files
or warm process memory as a shared durable store.

A remote store must preserve the [required guarantees](HOPE-312--Application-Storage.md)
or refuse the affected operation. Check membership, record scope, expected
revision and allowed changes against authoritative state at commit.
Keep cursors scoped to the selected collection and audience. An operation
receipt requires an explicit scope, lifetime and atomic link to the
write. A request ID alone provides no duplicate protection.

## Alternatives and scope

A decorator naming a provider couples application behavior to deployment.
A transparent Python proxy hides network failure and encourages transporting
live objects. Generating a website first adds a publication choice to
private computation. A universal plugin layer would make the first two
destinations pay for untested possibilities. Instead exercise one private
worker and one cloud destination against existing prepared operations.
See [comparisons and implementation tradeoffs](Independent-Execution-Research.md).

If accepted, cross-link the selection rules in HOPEs 302, 304 and 306,
the authorized remote example boundary in HOPEs 320 and 327, and the
explicit remote client path in HOPE 330. Retain the local defaults,
static guarantees and privacy rules. This proposal does not promise
every Python dependency, guarded page, streaming operation or device
can run on every destination.

## Evidence for review

1. Run the same unmodified quote through CLI, native, browser and Flutter.
   Vary interaction and destination independently. Show the executing
   process or deployed version. Repeat from a directory without source.
2. Deny discovery and invocation, inject a malformed description, change
   the binding between review and submit and lose the connection during
   a write. Count handler entries. Verify no fallback or second attempt.
3. Declare a nonnegative finite weight and result. Accept zero. Reject
   a negative weight before entry. Withhold a broken negative result
   after one call. Separately catch the incorrect rate with an explicitly
   authorized [example](HOPE-327--First-Class-Examples.md). Keep private
   cases local. Never run production examples by selecting a destination.
4. Use two fictional members. Race a revision-checked edit, revoke one
   member, restart and verify count and identity. Disconnect after commit.
   Reconcile without writing again. Test retention through rollback.
5. Inspect the exact deployment archive, test no-op, update, interrupted
   update, rollback and cleanup. Check for retained resources and charges.
   Record offline, separate-process, emulated, actual provider and physical
   device results independently. Keep skipped combinations visible.
