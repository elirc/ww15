# Practice

Every exercise has a **Goal** and a **Check** you can observe in source or in a test run. Write your answer down before you open 06.

## 1. Call prediction

**Goal:** For the assigned buyer, an unassigned buyer, a broker, and a create-time repository failure, list which repository calls happen.
**Check:** In order: `get, create, status, audit`; then `get`; then `get`; then `get, create`. Compare with `tests/transaction-offer-policy.test.mjs:15,19,22`.

## 2. Why not a role-only guard?

**Goal:** Name the exact helper that would be wrong to use here, and the attack it allows.
**Check:** `requireRole(session, ["BUYER"])` (`src/lib/permissions/guards.ts:28-32`). It lets `buyer-2` submit offers on `buyer-1`'s transaction whenever the aggregate is visible to them.

## 3. Missing aggregate

**Goal:** Classify a `null` from `findVisibleAggregateById` as a not-found boundary or an authorization boundary.
**Check:** Not-found. `transaction-service.ts:149-151` throws `NotFoundError` before any guard runs. Test lines 24-26 assert 404 with only `['get']` recorded.

## 4. Status-time failure

**Goal:** Inject a failure into `updateTransactionStatus` and list what already ran.
**Check:** `createOffer` already ran (`['get','create','status']`, test line 22). With Prisma, that offer row stays committed because nothing wraps the writes (`transaction-service.ts:72-79`).

## 5. Offer on a closed deal

**Goal:** Show that `submitOffer` can move a `CLOSED` transaction back to `OFFER_SUBMITTED`.
**Check:** Set the fixture's `status: 'CLOSED'` (test line 10) and run the success case. It still passes, and the status call is `['status','t1','OFFER_SUBMITTED']`. Contrast with `updateStatus`, which calls `assertValidTransactionTransition` (`transaction-service.ts:87`) and would throw 409, because `CLOSED: []` (`src/lib/workflows/transactionWorkflow.ts:17`).

## 6. Checklist item from another transaction

**Goal:** Determine whether `PATCH /api/transactions/A/checklists/X` can modify an item that belongs to transaction B.
**Check:** Yes. `updateChecklistStatus` authorizes against transaction A (`transaction-service.ts:105-106`), then calls `transactionRepository.updateChecklistStatus(itemId, status)`. The Prisma implementation updates `where: { id: itemId }` with no `transactionId` (`src/repositories/prisma/prisma-transaction-repository.ts:149-156`). Nothing checks that `X` is in `aggregate.checklistItems`. The same pattern applies to milestones (`transaction-service.ts:114-127`, repository 158-168). Write a guard that rejects with 404 when `!aggregate.checklistItems.some(i => i.id === itemId)`.

## 7. Audit before effect

**Goal:** Find the methods that write the audit row **before** the change they describe.
**Check:** `updateChecklistStatus` (audit at line 107, update at 111) and `updateMilestoneStatus` (audit at 122, update at 126). If the update then fails, for example because the item id does not exist and Prisma `update` throws, the audit claims a change that never happened.

## 8. Design: unit of work

**Goal:** Sketch a `submitOffer` that commits offer, status, and audit together.
**Check:** Your design (a) adds a port method such as `submitOfferAtomically(transactionId, offer, actorId)` implemented with `prisma.$transaction` (the pattern already exists at `prisma-transaction-repository.ts:196-219`), (b) keeps the guards **outside** the transaction, before it starts, and (c) names a real-database test that proves rollback: force the audit insert to fail, then assert that no `Offer` row exists.
