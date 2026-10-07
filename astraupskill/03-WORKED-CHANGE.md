# Worked flow

## What changed, and what did not

The service is unchanged. `snapshots/transaction-service.ts.original.txt` is the pre-lab copy, kept for reading. The delivered change is `tests/transaction-offer-policy.test.mjs`, a four-case `node:test` file. The earlier VERIFICATION notes record the history: a first draft substituted hand-written stand-ins for the viewer guard and the offer guard, and a later review replaced them with the real modules. The final test loads `src/services/transaction-service.ts` once (test line 5), and the loader pulls the real `guards.ts`, `policies.ts`, and `errors.ts` through the `@/` alias. Only the repository is a double.

## The success path, line by line

Fixture (test lines 8-13): the aggregate has `buyerId: 'buyer-1'`, `agentId: 'agent-1'`, `sellerId: 'seller-1'`, `status: 'INTAKE'`, and empty arrays for documents, splits, and checklist. The actor is `{ user: { id: 'buyer-1', role: 'BUYER' } }` (line 6).

1. `submitOffer(buyer, 't1', input)` calls `requireAggregate('t1', buyer)` (`transaction-service.ts:69`).
2. The double records `['get', 't1', buyer.user]` and returns the aggregate. Test line 15 asserts the **same user object** was passed (`f.calls[0][2] === buyer.user`), so the service did not substitute an id string.
3. `requireTransactionViewer`: `canViewTransaction` takes the BUYER branch, and `buyerId === 'buyer-1'` is true.
4. `requireOfferSubmitter`: `canSubmitOffer` is true.
5. `createOffer('t1', { amount: 100, financingType: 'CASH', expirationDate: '2030-01-01T00:00:00.000Z', submittedById: 'buyer-1' })`. Test line 16 deep-equals this payload.
6. `updateTransactionStatus('t1', 'OFFER_SUBMITTED')` (line 16 again).
7. `createAuditEvent('t1', 'buyer-1', 'offer.submitted', { amount: 100 })` (line 16).
8. The returned value is identical to the double's `offer` object (`assert.equal(await f.submit(), f.offer)`, line 15).

## The refusal paths

| Actor | Gate that throws | Error | Calls recorded |
|---|---|---|---|
| `{ id: 'other', role: 'BUYER' }` | viewer (`guards.ts:41-44`) | 403 FORBIDDEN | `['get']` |
| `{ id: 'broker', role: 'BROKER' }` | offer (`guards.ts:48-50`) | 403 FORBIDDEN | `['get']` |
| `{ id: 'agent-1', role: 'AGENT' }` | offer | 403 FORBIDDEN | `['get']` |
| missing aggregate | `requireAggregate` (`transaction-service.ts:149-151`) | 404 NOT_FOUND | `['get']` |

Test line 19 checks only `statusCode === 403 && code === 'FORBIDDEN'`. It does **not** check the message, so it cannot tell which gate fired. If you need that distinction, add a message regex per actor.

## The fault matrix

Test lines 21-23 inject the same `Error('repository unavailable')` at each write in turn:

| Fault at | Calls recorded | Already attempted before the throw |
|---|---|---|
| create | get, create | nothing |
| status | get, create, status | the offer insert |
| audit | get, create, status, audit | the offer insert and the status change |

The assertion `e === f.error` proves the service does not wrap or replace repository errors. Through HTTP, such an error is not an `AppError` or a `ZodError`, so `errorResponse` would answer 500 (`responses.ts:40-48`).

## Exercise: add the missing lifecycle check

**Goal:** Make `submitOffer` respect the workflow map.
**Check:** (1) Insert `assertValidTransactionTransition(aggregate.transaction.status, "OFFER_SUBMITTED")` between lines 70 and 72. (2) Add a runtime case whose fixture status is `'CLOSED'`. It expects a rejection with `statusCode === 409` and `code === 'CONFLICT'` (`transactionWorkflow.ts:30`, `errors.ts:43-46`), and calls equal to `['get']`. (3) Note a side effect: an `OFFER_SUBMITTED → OFFER_SUBMITTED` resubmission still passes, because `assertValidTransactionTransition` returns early when `current === next` (line 22). Decide whether a second offer on an already-offered transaction should be allowed.
