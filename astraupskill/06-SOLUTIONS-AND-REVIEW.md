# Solutions and review

## Solutions

1. The assigned buyer reaches all four repository operations. The unassigned buyer and the broker stop after `get`. A create-time failure records `get, create`.
2. A role-only guard ignores `buyerId`. The relationship check at `policies.ts:33` is what makes the rule safe.
3. Not-found (404) is raised before authorization. Against the real Prisma repository, an unrelated buyer also lands here, because the `where` clause excludes the row.
4. The offer insert already ran. Without a transaction it stays.
5. The success case passes with a `CLOSED` fixture. Add `assertValidTransactionTransition(aggregate.transaction.status, "OFFER_SUBMITTED")` before line 72.
6. Cross-transaction checklist and milestone writes are possible for anyone who is workflow manager of **some** transaction. Brokers pass `canManageWorkflow` for everything (`policies.ts:37-39`), so for them the scoping gap matters less. For an agent it means editing items on deals they do not manage.
7. `updateChecklistStatus` and `updateMilestoneStatus` audit first. Move the audit after the update, or wrap both in one transaction.
8. Full credit requires guards outside the transaction, one atomic write, and a provider-level rollback test.

## Review rubric for the lab

Score 0-2 each:

- the real policy and guard sources are executed (no hand-copied predicates)
- the exact repository port method names are used
- zero later calls are asserted after each failure
- success arguments are asserted exactly, including server-assigned `submittedById`
- limits are stated: no atomicity, no HTTP mapping, no status legality

## Senior review: findings across the repo

Found by reading this clone. None was reproduced by running the app.

| # | Severity | Location | Finding |
|---|---|---|---|
| 1 | High | `src/services/transaction-service.ts:99-127`, `prisma-transaction-repository.ts:149-168` | Checklist and milestone updates authorize against the URL's transaction but update the child row by its id alone. Nothing verifies the item belongs to that transaction (IDOR). |
| 2 | High | `transaction-service.ts:68-82` | `submitOffer` sets `OFFER_SUBMITTED` without the workflow check that `updateStatus` uses (line 87). Terminal `CLOSED`/`CANCELLED` deals can be reopened by an offer. |
| 3 | High (demo) | `src/app/api/session/impersonate/route.ts:19-46`, `src/lib/auth/session.ts:18-23` | Anyone can become any demo user: the impersonation route takes an arbitrary `userId`, and the `x-demo-user-id` header overrides the cookie. This is acceptable only for a demo. The route's own header comment warns about it. |
| 4 | Medium | `transaction-service.ts:72-79` | The offer, status, and audit writes are not atomic. |
| 5 | Medium | `transaction-service.ts:105-111, 120-126` | The audit row is written before the change it describes. |
| 6 | Medium | `transaction-service.ts:58-66` | `createTransaction` checks that the caller is the agent or a broker, but never verifies that `buyerId`, `sellerId`, and `brokerId` refer to users with those roles. The transaction create and its audit are also not atomic. |
| 7 | Medium | `prisma-transaction-repository.ts:58-60`, `policies.ts:11-13` | A `BROKER` sees every transaction in the database. Users carry a `brokerageName` (`demoUsers.ts:11-12`), but no policy compares it, so a broker at one brokerage can read another brokerage's deals. |
| 8 | Low | `policies.ts:23`, `prisma-transaction-repository.ts:70` | Unknown roles fall through to seller semantics. Prefer an explicit `SELLER` branch plus a `false` default. |
| 9 | Low | `src/lib/validation/transactionSchemas.ts:29` | `expirationDate` is not required to be in the future. |
| 10 | Low | `src/lib/http/responses.ts:40-48` | Prisma errors, such as a missing id in an `update`, become an opaque 500. |

## Test blind spots

- No case for a `CLOSED` or `CANCELLED` transaction receiving an offer (finding 2).
- No test for the child-id scoping (finding 1).
- The lab's repository double ignores visibility, so 404-for-strangers is never asserted.
