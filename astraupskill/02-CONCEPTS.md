# Concepts

## 1. Role is not enough. Relationship decides.

A role tells you what kind of actor someone is. A relationship tells you whether they are party to **this** record. `canSubmitOffer` needs both: `role === "BUYER"` and `transaction.buyerId === user.id` (`src/lib/permissions/policies.ts:32-34`). A role-only guard such as `requireRole(session, ["BUYER"])` (`guards.ts:28-32`) would let any buyer bid on any visible deal. That helper exists in the codebase, and nothing in the offer path uses it.

## 2. Viewing and mutating are separate permissions

`canViewTransaction` (`policies.ts:10-24`) allows:

- every `BROKER`
- the assigned `AGENT`
- the assigned `BUYER`
- and, for any other role, the user whose id equals `sellerId`

The default branch at line 23 means **any role not listed** is treated as a seller. If a new role such as `ESCROW_OFFICER` were added to the model, it would silently get seller-style visibility until someone edited this function.

The offer rule is stricter than viewing. A broker can view every transaction but cannot submit an offer. The service composes the two checks in order: viewing first (inside `requireAggregate`, `transaction-service.ts:153`), then offering (line 70).

## 3. Not-found and forbidden are different boundaries

`requireAggregate` throws 404 when the repository returns `null` (`transaction-service.ts:149-151`), and 403 when a returned aggregate fails the viewer policy. Because the real repository already filters by relationship, a stranger normally sees 404. That hides whether the transaction exists at all. The 403 path is reachable only when the query filter and the policy disagree, for example if someone loosened the query.

## 4. Server-assigned fields

`submittedById` is never read from the request. The service spreads the validated input and then sets `submittedById: session.user.id` (lines 72-75). Because the spread comes first, even a future schema change that let `submittedById` through would be overwritten.

## 5. Sequencing is not atomicity

The three writes (offer, status, audit) are sequential awaits. If `updateTransactionStatus` rejects, the offer row already exists. If the audit rejects, both the offer and the status change are already applied. The runtime lab's fault matrix (test lines 21-23) shows exactly which calls were **attempted**. It cannot show what was durably committed, because the double stores nothing. A real unit of work would wrap all three in `prisma.$transaction`, as `replaceCommissionSplits` does (`prisma-transaction-repository.ts:196-219`).

## 6. A state change that skips the state machine

`updateStatus` calls `assertValidTransactionTransition(aggregate.transaction.status, nextStatus)` before writing (`transaction-service.ts:87`). The allowed map (`src/lib/workflows/transactionWorkflow.ts:11-19`) permits `INTAKE → OFFER_SUBMITTED` and makes `CLOSED` and `CANCELLED` terminal. `submitOffer` writes `OFFER_SUBMITTED` directly (line 76) **without** that check. An assigned buyer can post an offer on a `CLOSED` or `CANCELLED` transaction, and the status flips back to `OFFER_SUBMITTED`. The workflow file's own comment (line 29) warns that invalid transitions "become silent audit nightmares".

## Self-check

**Goal:** Classify five actors for a transaction with `buyerId: buyer-1` and `agentId: agent-1`: `buyer-1`, `buyer-2`, `agent-1`, `broker-1`, and `seller-1`, all against the lab double.
**Check:** `buyer-1` succeeds. `buyer-2` fails at the viewer gate (403, "You cannot access this transaction"). `agent-1` and `broker-1` pass viewing and fail the offer gate (403, "Only the assigned buyer can submit an offer"). `seller-1` passes viewing, because the fixture's `sellerId` is `seller-1` (test line 10) and the default branch at `policies.ts:23` matches it. It then fails the offer gate. Confirm the broker and agent rows against test line 19.
