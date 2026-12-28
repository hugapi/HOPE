# HOPE 334 -- Portable Persistence and Synchronization

| | |
| --- | --- |
| HOPE: | 334 |
| Title: | Portable Persistence and Synchronization |
| Author(s): | hug 3 development team |
| Status: | Accepted |
| Type: | Informational |
| Created: | 27-Dec-2026 |
| Updated: | 28-Dec-2026 |

## Start with a journal

A workshop records a firing in an ordinary Python dataclass. Start with
[local storage](HOPE-312--Application-Storage.md) and no login. A second
person can use an authenticated service with one authoritative copy.
Add a durable local replica only when disconnection matters. A desktop
user can stop at any step. This is a foundational design decision.
Provider syntax and device packaging remain experimental.

Persistence, execution location, synchronization and presentation are
independent decisions. A SQLite file does not imply a network listener.
A Lambda function can use another store. A phone layout cannot authorize
background capture. Turning off synchronization leaves pending changes
available for review. Changing the backend must preserve the supported
record and correction logic. Make different return guarantees visible.
An offline token confirms a local commit only. No remote identifier or
successful upload may be invented.

## Each write has a meaning

- Keep record identity, expected revision, client operation identity and
  account scope distinct. Generate the operation identity before dispatch
  and commit it with the local draft. An acknowledgement belongs to that
  exact request. A repeated token with different data fails.
- Verify membership on reads, writes, retries and subscriptions. Serialize
  the membership decision with each mutation. A stale update keeps the
  old identity and current record intact. Return the latest authorized
  snapshot separately and require an explicit new edit to resolve it.
- Persist the outcome atomically with the accepted change. Retry a lost
  response with the same operation identity. Document receipt retention,
  replay limits and restoration behavior. Never promise exactly-once
  delivery of external effects. A committed change followed by a failed
  refresh permits a read retry independently.
- Distinguish pending, confirmed, conflict and failed. A timeout is an
  unknown outcome. Preserve the draft and explain any blocked transfer.
  A rejected login does not prove an earlier write failed. Keep event
  occurrence, first authoritative recording and local synchronization
  times separate. Use aware instants for shared events. Device clock
  order cannot establish causality. Revisions govern correction.
- Reconcile after restart and reconnect without background surprises.
  A pull means one authorized view. Define coverage, pagination, deletion,
  tombstones and cache lifetime before claiming complete convergence.
  New data may wait until the next explicit pull. Do not silently compact
  history when a provider limit is reached.

## Authority, review and replacement

The trusted service obtains a stable identity from verified authentication.
A household name selects a scope, never proves membership. Keep operator
administration separate. A device receives neither database credentials nor
an unrestricted backend. Make the replicated field set, recipients, local
retention, protection at rest, sign-out and revocation policy reviewable.
A disconnected client may retain already delivered rows. Remote revocation
cannot erase them. Never share a cache across principals. Account, service
or dataset changes require an explicit boundary and migration decision.

For the first AWS adapter use a deliberately bounded household journal in
DynamoDB with conditional writes. A Python Lambda behind an authenticated
HTTPS integration may serve it. Require a pinned identity provider, audience,
scopes and restricted invocation. No provider provisioning or deployment
follows from source discovery, presentation changes or installation. Publish
limits for records, throughput, retry contention, cost, backup and recovery.
A small single-document demonstration cannot establish partitioned scaling.

Require an explicit export, backup and restore rehearsal before moving
existing data. Preserve stable identifiers, revisions, operation outcomes
and pending work, or refuse the unsupported transition. Verify schema,
recipient scope, counts and representative values before cutover. Prevent
two simultaneous writers on divergent authorities. Older client and
package rollback must not silently downgrade durable state.

## Shared acceptance

1. Start from fictional activities and reopen SQLite after process exit.
   Reuse the supported operations through an AWS adapter. Report emulator,
   hosted service, simulated clients, browser widths and physical devices
   separately.
2. Exercise two signed-in subjects, a second household, revocation during
   an edit, stale correction, one accepted write and one refresh, lost
   acknowledgement, offline capture across restart and convergence.
   Check identity, revision, count, unaffected rows and conflict drafts.
3. Verify both studio hosts describe provider, public projection, effects,
   enforcement and unresolved policy without reading secrets or opening
   a database. Preview isolated synthetic states. Require exact diffs,
   consent and conflict checks for changes. Never use real records as
   automatic previews or regression inputs.
4. Validate limits, failed transfer, schema drift and recovery. Gate phone
   distribution on real offline storage, authenticated reconnect and
   account isolation. Later subscriptions must resume from an authorized
   position. Reminders need separate consent, time-zone handling, deduplication
   and cancellation after correction or revocation.

## [First-Class Data Modeling and Relationships](HOPE-335--First-Class-Data-Modeling-and-Relationships.md)

Preserve offline identities across retries. Verify dependent records against their original parent and scope in the conditional write.

## Collection uniqueness

For [Unique](HOPE-332--First-Class-Invariants.md#unique-text-at-commit), bind
the rule to the collection schema. Membership, revision, keys, links, record
and receipt participate in one conditional commit. Repeat checks on contention.
A disconnected write is pending. Persist a rejected draft and a field-only
reason. A lost reply replays the original decision after authorization.
Reject dependents of a failed creation even if its name matches a winner.
A corrected draft needs a new operation, and dependent changes need review.

## [First-Class Terminal Applications](HOPE-336--First-Class-Terminal-Applications.md)

A terminal can use the same authorized journal. Distinguish a stale snapshot, pending write and lost acknowledgement. Terminal reconnect never implies retry permission.
