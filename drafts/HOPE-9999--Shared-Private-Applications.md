# HOPE 9999 -- Shared Private Applications

| | |
| --- | --- |
| HOPE: | 9999 |
| Title: | Shared Private Applications |
| Author(s): | hug 3 development team |
| Status: | Draft |
| Type: | Standards Track |
| Created: | 27-Dec-2026 |

## Motivation

Two members of a workshop need to know whether a job has finished.
One member may correct a note while the other is still looking at an
older revision. The simplest useful shared system keeps one authoritative
store and gives each person a session. It need not synchronize databases
between devices. A single-user app should still work without any account.

## Boundaries

- Opening a folder, editing a view, running a local app and granting remote
  access are separate decisions. A local launch listens only on loopback.
  Never silently publish an app or advertise it on the network.
- A launch capability identifies an app session. It cannot identify a
  member. Use a separate sign-in and let the application decide which
  members can read or write each collection. Never accept a caller-supplied
  actor field. Recheck permission before every read, lookup and write.
- Each reader and its pagination must be scoped to the authorized audience.
  Apply the same restrictions to related labels, filtered counts, caches,
  exports and change signals. A hidden view cannot enforce authorization.
- Bind a correction to the ID and revision the operator reviewed. Check
  those facts in the same transaction as the write. On conflict keep the
  proposed changes available for comparison, require a fresh review and
  never manufacture a new revision for the client.
- After a confirmed write, update each visible dependent result once.
  A reader failure offers a read-only retry. Invalidation marks the old
  view stale and prevents editing from it until refreshed. Background
  refresh should be explicit, pause while inactive and respect drafts.
- A disconnected client cannot know whether an interrupted save committed.
  Pause writes. Recheck the original session, inspect current history and
  distinguish an unknown outcome from a rejected operation. Never replay a
  write on resume. Clear protected content on sign-out, revocation or loss
  of the authorized session. Prefer losing a draft to showing it to another
  member. Persistent offline drafts require a separate privacy decision.

## Progression and evidence

Start with direct calls and a private SQLite file. Add a provider and one
shared page before choosing where to run the process. Use two isolated
profiles, separate short-lived identities and disposable storage. Cover
a stale edit, an interrupted reply after commit, a failed dependent read,
reconnect, revocation while editing and restart. Verify one committed row
with an unchanged identity and one revision increment. Check the UI and
the store independently. Keep secrets and row contents out of diagnostics.

Report the following trials separately. Passing one does not satisfy the next.

1. Local desktop and narrow browser. Exercise keyboard, touch-sized
   targets, scrolling, dates, focus and retention of a draft after denial.
2. A private local HTTPS proxy rehearsal. Check allowed origins, credential
   handling, body limits, asset paths and denial before application dispatch.
3. Real private network access. The owner controls trusted TLS, network
   reachability, identity management, revocation and backups. Require
   separate operator consent and a clear way to turn sharing off.
4. Two real phone clients. Verify on each operating system with the keyboard
   open, after suspension, after sign-out and across a changed server.
5. Offline device execution. Test independent local storage through restarts
   and upgrades. A separate synchronization design must specify conflicts,
   encrypted data handling, account scope, ordering and duplicate suppression
   before advertising a shared offline history.

See [Reactive Interfaces](../all/HOPE-310--Reactive-Interfaces.md) and
[Public Data Contracts](../all/HOPE-317--Public-Data-Contracts.md).

The accepted [Portable Persistence and Synchronization](../all/HOPE-334--Portable-Persistence-and-Synchronization.md) defines the boundary for optional replicas. A private application can still use one authority without offline storage.
