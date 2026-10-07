# Trace lab

## Traces to draw

**Assigned buyer:** session `buyer-1` → `findVisibleAggregateById('t1', user)` → `canViewTransaction` (BUYER branch, `policies.ts:19-21`) → `canSubmitOffer` (`policies.ts:33`) → `createOffer` with `submittedById: 'buyer-1'` → `updateTransactionStatus('t1','OFFER_SUBMITTED')` → `createAuditEvent(..., 'offer.submitted', { amount: 100 })` → returns the original offer object.

**Unassigned buyer:** lookup → viewer gate throws `ForbiddenError("You cannot access this transaction")` (`guards.ts:43`) → no mutation.

**Broker or assigned agent:** lookup → viewer gate passes → offer gate throws `"Only the assigned buyer can submit an offer"` (`guards.ts:49`) → no mutation.

**Repository failure at create:** both gates pass → `createOffer` rejects → the trace ends before status and audit.

Draw the two guards as boxes **between** lookup and create. Everything to the right of them is a side effect.

## Worksheet

Predict the right-hand columns first, then compare with `tests/transaction-offer-policy.test.mjs`.

| Actor or fault | Last call | Result | Test line |
|---|---|---|---|
| Assigned buyer | audit | original offer returned | 15-16 |
| Unassigned buyer | get | 403 viewer refusal | 19 |
| Broker | get | 403 offer refusal | 19 |
| Assigned agent | get | 403 offer refusal | 19 |
| Missing aggregate | get | 404 NOT_FOUND | 25 |
| Create rejects | create | same error object | 22 |
| Status rejects | status | same error, no audit | 22 |
| Audit rejects | audit | same error | 22 |
| Buyer, transaction `CLOSED` | audit | **succeeds**; status rewritten to `OFFER_SUBMITTED` | not covered |

The last row is the bug from chapter 02 §6. Nothing in the lab exercises it.

## HTTP view (read from source, not executed)

| Request | Outcome | Why |
|---|---|---|
| no `x-demo-user-id` header and no cookie | 401 UNAUTHORIZED | `requireAuthenticated` (`guards.ts:21-23`) |
| `x-demo-user-id: nobody` | 401 | `findDemoUser` returns null, so the session is null (`session.ts:20-23`) |
| valid buyer, body `{ "amount": -5, ... }` | 400 VALIDATION_ERROR with `details` | `ZodError` branch in `responses.ts:27-38` |
| valid buyer, body `not json` | 500 | `request.json()` throws `SyntaxError`, which is not an `AppError` or `ZodError` |
| assigned buyer, valid body | 201 `{ offer }` | `created` (`responses.ts:10-12`) |

## Exercise

**Goal:** Extend the worksheet with a `seller-1` row and confirm it in code.
**Check:** `seller-1` passes viewing through the default branch (`policies.ts:23`), because the fixture's `sellerId` is `seller-1` (test line 10). It then fails the offer gate with 403. Add `{ id: 'seller-1', role: 'SELLER' }` to the actor list on test line 19, and the existing assertion should still hold.
