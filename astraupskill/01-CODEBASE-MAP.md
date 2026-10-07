# Map

## The request path

`POST /api/transactions/{id}/offers` enters [`src/app/api/transactions/[id]/offers/route.ts`](../src/app/api/transactions/[id]/offers/route.ts):

1. `withRoute` (`src/lib/http/with-route.ts:13-24`) builds a context. `buildRouteContext` calls `getOptionalSession(request)` (`src/lib/auth/session.ts:17-34`), which reads the `x-demo-user-id` header first and falls back to the `closinghub-demo-user` cookie. An unknown id yields `null`, not an error.
2. `requireAuthenticated(session)` (route line 15, `guards.ts:20-26`) throws `UnauthorizedError` (401) if the session is `null`.
3. `submitOfferSchema.parse(...)` (route line 16) requires a positive integer `amount`, a `financingType` of at least 2 characters, and an ISO `expirationDate` (`src/lib/validation/transactionSchemas.ts:26-30`). The client cannot send `submittedById`: it is not in the schema, and the service sets it.
4. `createServices().transactionService.submitOffer(authenticated, params.id, body)` (lines 17-18).
5. The result is returned as `201 { offer }` via `created` (`src/lib/http/responses.ts:10-12`).

## Inside the service: `src/services/transaction-service.ts`

| Line(s) | Call | Can throw |
|---|---|---|
| 69 → 146-155 | `requireAggregate`: `findVisibleAggregateById(id, session.user)` | `NotFoundError` (404) when the repository returns `null` |
| 153 | `requireTransactionViewer` | `ForbiddenError` (403) "You cannot access this transaction" |
| 70 | `requireOfferSubmitter` | `ForbiddenError` (403) "Only the assigned buyer can submit an offer" |
| 72-75 | `createOffer(transactionId, { ...input, submittedById: session.user.id })` | repository error |
| 76 | `updateTransactionStatus(transactionId, "OFFER_SUBMITTED")` | repository error |
| 77-79 | `createAuditEvent(transactionId, actor, "offer.submitted", { amount })` | repository error |
| 81 | `return offer` (the created offer, not a re-read) | — |

There is no `prisma.$transaction` around lines 72-79. In the Prisma implementation each call is its own statement (`src/repositories/prisma/prisma-transaction-repository.ts:122-147`). Only `replaceCommissionSplits` uses a database transaction in that file (lines 195-219).

## Two layers of visibility

The repository filters before the guard ever runs. `findVisibleAggregateById` adds `buildTransactionVisibilityWhere(user)` to the `where` clause (`prisma-transaction-repository.ts:57-71, 86-101`): brokers see everything, agents see `agentId`, buyers see `buyerId`, and everyone else sees `sellerId`. With the real repository, an unrelated buyer therefore gets **404** (no row matched), not 403. The lab's double returns the aggregate regardless of user, so the guard is what rejects there, with 403. Keep both behaviors in mind: the guard is defense in depth behind the query filter.

## Ownership summary

- **Route:** auth presence and input shape.
- **Service:** ordering, guard composition, server-assigned fields.
- **Policies:** pure relationship rules (`policies.ts`).
- **Guards:** convert a policy `false` into a typed `ForbiddenError` (`guards.ts`).
- **Repository port:** `src/services/ports/transaction-repository.ts` declares the methods the lab doubles: `findVisibleAggregateById`, `createOffer`, `updateTransactionStatus`, `createAuditEvent`.
- **Error mapping:** `errorResponse` maps `AppError` to its `statusCode`, `ZodError` to 400, and anything else to 500.

## Exercise

**Goal:** Predict the HTTP response when `buyer-2` (a seeded demo user, `src/lib/auth/demoUsers.ts:15`) posts an offer to a transaction whose `buyerId` is `buyer-1`, against the real Prisma repository.
**Check:** 404 `{ error: { code: "NOT_FOUND", message: "Transaction not found" } }`. The visibility `where` excludes the row (`prisma-transaction-repository.ts:66-68`), so `requireAggregate` throws at line 150 and neither guard runs. In the runtime lab, the same actor gets 403 instead, because the double ignores the user (`tests/transaction-offer-policy.test.mjs:11`).
