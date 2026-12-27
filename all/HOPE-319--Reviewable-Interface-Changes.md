# HOPE 319 -- Reviewable Interface Changes

| | |
| --- | --- |
| HOPE: | 319 |
| Title: | Reviewable Interface Changes |
| Author(s): | Timothy Crosley <timothy.crosley@gmail.com> |
| Status: | Accepted |
| Type: | Standards Track |
| Created: | 24-Dec-2026 |
| Updated: | 27-Dec-2026 |

Part of the [Hug 3.0.0 roadmap](HOPE-300--Hug-3-Roadmap.md). Examples describe the intended interface.

## Show the consequences of a change

```text
$ hug inspect calculate_shipping --json > before.json
$ hug inspect calculate_shipping --against before.json
  CLI    added --speed with choices standard and express
  UI     added Speed selector, initially standard
  JSON   optional string, default "standard"
  Docs   added speed
  Existing calls can omit speed. Review calculation changes in source.
```

For project review, `hug diff before.json after.json` compares two exported
descriptions without executing either revision. Keep snapshots optional.
They can travel as CI artifacts. Never check out or import old code to
compare two files.

## Evidence and reporting

Export a versioned projection containing stable identities, binding names,
public input and output shapes, choices, requiredness, safe defaults,
declared access rules, source locations and the origin of each inference.
Exclude addresses, timestamps, raw credentials and interpreter handles.
Sort unordered data, preserve meaningful order and ignore line-only moves.
Report incompatible versions. Mark opaque values unknown. Separate inferred
possibilities from runtime registrations and flag mismatched evidence.

Review changes to known input rules even when the underlying Python type
stays the same. For example, removing `hug.NonEmpty()` from the board
writer lets a blank message reach storage. Distinguish plain text,
`hug.NonEmpty()` and `hug.Email()` in source evidence, including known
record fields. Treat missing validation evidence for those inputs as
unknown. Compare structured declarations without interpreting help text
or invoking validators.

When `greeting(name)` gains `name: str`, report the declaration change
even though both local forms send text. Conversely, changing the
[shipping rule](HOPE-332--First-Class-Invariants.md) from `weight >= 0`
to `weight > 0` excludes zero without changing the float type. Identify
all affected bindings, defaults and examples that rely on zero.
Compare direct Python enforcement separately
when explicitly declared. Verify the difference with a zero-weight
fixture. An unchanged opaque predicate reference cannot establish
equivalent behavior.

For a standalone `hug.File` input, report changes to the byte limit
separately from the optional MIME hint. The byte limit applies during
binding. The hint guides selection and cannot establish content type.
Require review of either change without opening any files described by a
snapshot. Exercise changes in both directions and compare them with
actual form submissions.

A provider count cannot identify a policy. A
[one-for-one replacement](https://github.com/hugapi/hug/blob/0898ef1b/tests/test_review_diff.py)
changed a real response from 403 to 200 with byte-identical snapshots.
Mark unchanged nonzero counts as unknown when that is the only evidence.
Never export private provider identities to resolve this ambiguity.
Require application-level denial tests. Re-exporting an unchanged
baseline cannot establish access equivalence.

Whole-application review includes public asset mounts and changes to
their relative directories. Do not open files named by an untrusted
snapshot. Review file additions inside an existing mount separately.
An individual function export must not reveal sibling registrations.

Report additions, removals, renamed flags, changed defaults, narrowed choices,
removed access requirements and output expansions separately. Never infer a
business effect from a signature alone. A changed default can affect existing
callers even when the input remains optional.

```text
User.email became public after _email was renamed.
  Expanded   GET /users, user export, generated schema
  Unchanged  GET /directory (explicit include list)
  Unknown    manually rendered report
```

Apply [public selection](HOPE-317--Public-Data-Contracts.md) to each
binding. Correlate a rename only with evidence. Otherwise report a newly
public field without disclosing earlier private values. The optional
`--strict` CI mode fails on new public exposure, reduced declared protection
or incomplete comparisons until reviewed against an explicitly updated
baseline. Never approve a baseline automatically.

Test whitespace-only changes, explicitly empty selections, an additional
public subclass field, changing the default to express, a removed permission
and an unknown serializer. Compare the reported expansion to the actual
bytes observed by [cross-interface tests](HOPE-320--Cross-Interface-Testing.md).

## An actor declaration is review evidence

A runtime snapshot can say whether a registration explicitly asks for an
actor without exposing the callable, account or credentials. Replacing
an actor provider with a resource dependency leaves the count unchanged
and changes that declaration. Flag the difference. Even an unchanged
declaration cannot establish policy equivalence. Keep direct access and
revocation tests. Older evidence with a positive provider count and no
actor declaration remains unresolved in strict comparison.

## Review affected placements

Show the inherited value, proposed override and affected placements on each
target. Separate visibility changes from endpoint and permission changes. A
removed result field must identify affected mappings and block unsafe
rebinding.
See [Visual Application Authoring](HOPE-333--Visual-Application-Authoring.md).
