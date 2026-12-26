# HOPE 301 -- Human-Reviewable Software

| | |
| --- | --- |
| HOPE: | 301 |
| Title: | Human-Reviewable Software |
| Author(s): | Timothy Crosley <timothy.crosley@gmail.com> |
| Status: | Accepted |
| Type: | Informational |
| Created: | 24-Dec-2026 |
| Updated: | 26-Dec-2026 |

Part of the [Hug 3.0.0 roadmap](HOPE-300--Hug-3-Roadmap.md). Examples describe the intended interface.

## The cost of understanding software

Generating a change can take seconds. Understanding its consequences can
take much longer. Hug should help a person working alone or with AI express
the decisions that matter in code another person can read and challenge.

A reviewer should be able to tell what a user sees, who may act, which
records are read or written, which external effects follow and why.
Repetition is worth removing when the result makes those answers easier
to find. A shorter diff that conceals a decision is a step backward.

This principle applies to every Hug 3 proposal, including the Rust runtime.
It should be possible to review an application without first studying the
HTTP server. The server itself needs independent, rigorous review.

## An approval policy you can review

A manager can approve a USD expense up to and including $500. Finance
can approve larger amounts too. Nobody can approve their own expense.
Only pending expenses qualify. The same decision controls whether the
action is shown and whether it is allowed when the request arrives.

```python
MANAGER_LIMIT_CENTS = 50_000


def may_approve(actor, expense):
    if expense.status != "pending" or actor.id == expense.submitted_by:
        return False
    return actor.is_finance or (
        actor.is_manager and expense.amount_cents <= MANAGER_LIMIT_CENTS
    )


def actions_for(actor, expense):
    return ["Approve"] if may_approve(actor, expense) else []


def approve(actor, expense_id, expenses):
    with expenses.transaction() as tx:
        expense = tx.get_for_update(expense_id)
        if not may_approve(actor, expense):
            raise PermissionError("Approval denied")
        tx.mark_approved(expense_id, approved_by=actor.id)
```

This is ordinary application code illustrating a domain contract. The example
assumes validated nonnegative USD amounts, an authenticated actor supplied
by the server, a scoped repository and a transaction that locks the current
record through commit. The form supplies only an expense ID. Reading access
is a separate decision. A hidden button cannot protect a write.

Ask a reviewer what changes at $500.01, what happens if finance submits
its own expense and what happens when two people approve concurrently.
Change the threshold to $750. The reviewer should find one policy and
boundary tests. They should see no transport changes or duplicated UI rules.

## Where the code belongs

| Owner | Keep here |
| --- | --- |
| Application | Business rules, permissions, public fields, persistence choices, visible labels, consequential actions and when they run |
| Reusable extension | Domain-specific workflows and integrations shared by several applications, with explicit configuration and visible effects |
| Hug | Transport, argument binding, accessible field wiring, serialization, lifecycle, error rendering and enforcement of declared restrictions |

Never infer authority from a parameter name or expose a write because the
function is discoverable. Defaults can choose a checkbox. They cannot choose
who may approve an expense. Keep publication, database writes, retries,
billing and outbound notifications deliberate. When generating a form
cannot preserve a policy, stop and explain what is missing.

## Make the machinery inspectable

[Inspection](HOPE-306--Local-Tools.md) should explain how a field was
inferred and where an override came from. For explicitly loaded apps,
show selected routes, declared actions, dependency sources, public projection
and success connections where known. Link to the application declaration.
Never claim static analysis has discovered every side effect of arbitrary
Python. Mark unknowns and never execute a write to explain it. Hide sensitive
values. Review the policy code as well as the generated description.

## A review practice for humans and coding agents

Prefer ordinary Python and named decisions. When the same glue keeps
appearing, document the repeated steps, try a smaller interface against
two real applications and compare behavior before deleting the old code.
Keep specialized features in extensions until wider use makes their place
in core clear. Avoid generating wrappers merely to satisfy the framework.

For a feature or HOPE review, ask the following.

1. Where can I read what the user sees and what changes after an action?
2. Can a direct request bypass the visible policy? What if state changed?
3. Which inputs are trusted, what data leaves the application and what is saved?
4. What happens on failure, retry or cancellation? Which actions can repeat?
5. Can I change the rule once, then verify all affected interfaces?
6. What code did the framework eliminate and what new behavior must I learn?

For the framework itself, keep the enforcement path traceable from a public
rule to a plan, runtime check and test. Document invariants at Rust/Python
boundaries. Fast paths must pass the same denial, error and cleanup tests.

## Measure comprehension

For 3.0 use the [owner walkthrough](HOPE-300--Hug-3-Roadmap.md#how-we-decide-whether-30-is-easier-and-faster).
Record which solutions the owner already knew. Keep independent code
review and behavioral tests as separate checks of the framework.

Give the reviewer the application diff, tests and offline inspection. Ask
them to predict allowed actions, visible data and committed effects before
running anything. Include a seeded self-approval bug, a stale form and a
private field accidentally added to a public response. Record correct
predictions, missed defects, time, files opened and confidence. Compare
the same task with a conventional implementation, alternating order.
An undetected permission bypass fails the exercise regardless of speed.

Repeat on the [board](HOPE-316--The-Fifteen-Minute-Application.md) after
changes 2, 5 and 10. Track review effort separately from generation time,
token counts, line counts and runtime [performance](HOPE-315--Performance.md).
Use the results to change defaults that people repeatedly misunderstand.

Before introducing new vocabulary, try ordinary Python first. Apply [public data contracts](HOPE-317--Public-Data-Contracts.md) and review [interface changes](HOPE-319--Reviewable-Interface-Changes.md). Ask a reviewer to explain a default change and repair a stale reference unaided, then repeat with a new change the next day.

## Review a rule change

Use [Progressive Complexity](HOPE-331--Progressive-Complexity.md) to
ask what the last edit bought and whether reverting it restores the
previous behavior. Use [First-Class Invariants](HOPE-332--First-Class-Invariants.md)
to trace one business decision across its consumers. Change the approval
threshold once. Ask reviewers to predict the outcome at the old and new
boundaries, name who can still approve and identify the check that
prevents a forbidden write. Count any copies a reviewer must reconcile
by hand. A button disappearing provides no evidence of enforcement.
