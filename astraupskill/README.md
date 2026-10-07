# ww15 transaction authorization lab

ww15 is "ClosingHub" (`package.json:2`), a real-estate transaction tracker built on Next.js 15 route handlers, Prisma 5 on PostgreSQL, Zod, and React Query. Brokers, agents, buyers, and sellers share transaction records. Each persona sees and changes a different slice of a transaction, according to relationship-based policies.

This lab follows one existing authorization boundary: **only the buyer assigned to a transaction may submit an offer on it.** The change it delivers is a test, not a code change. A runnable `node:test` file executes the real service, guards, policies, and error classes against an in-memory repository double, and records every repository call in order. The production service was not modified. [The snapshot](snapshots/transaction-service.ts.original.txt) is the same file, kept as a reading reference.

## Files to open first

1. [`src/services/transaction-service.ts`](../src/services/transaction-service.ts): `submitOffer` (lines 68-82) and the private `requireAggregate` (146-155).
2. [`src/lib/permissions/guards.ts`](../src/lib/permissions/guards.ts): `requireTransactionViewer` (40-45) and `requireOfferSubmitter` (47-51).
3. [`src/lib/permissions/policies.ts`](../src/lib/permissions/policies.ts): `canViewTransaction` (10-24) and `canSubmitOffer` (32-34).
4. [`src/app/api/transactions/[id]/offers/route.ts`](../src/app/api/transactions/[id]/offers/route.ts): the HTTP entry point.
5. [`tests/transaction-offer-policy.test.mjs`](../tests/transaction-offer-policy.test.mjs): four runtime cases.

## The policy in one sentence

`canSubmitOffer` returns `user.role === "BUYER" && aggregate.transaction.buyerId === user.id` (`policies.ts:33`). Two different gates guard the offer:

- an earlier **viewing** gate, `requireTransactionViewer`, applied inside `requireAggregate`
- a later **offer** gate, `requireOfferSubmitter`

An unrelated buyer fails the first gate. A broker or the assigned agent passes the first gate and fails the second. Both responses are 403, but the messages differ: "You cannot access this transaction" versus "Only the assigned buyer can submit an offer".

## Running the lab

```text
node --experimental-vm-modules --test tests/transaction-offer-policy.test.mjs
```

Run it from the repository root. The test resolves its source with `path.resolve('.')` (test line 5), so it depends on the working directory. The loader needs a Node release that exports `stripTypeScriptTypes` from `node:module` (`tests/helpers/load-typescript.mjs:6`). The rest of the suite uses Vitest (`npm test`, `package.json:10`).

## What this course does not claim

- `submitOffer` runs three separate repository writes with no transaction around them (lines 72-79). The lab shows ordering, not rollback.
- `submitOffer` does **not** call the workflow validator `assertValidTransactionTransition`, which `updateStatus` uses (line 87). Chapter 06 shows why this matters.
- The HTTP status mapping (`src/lib/http/responses.ts:14-49`) is read from source. The lab never runs a route.

## Chapters

01 is the map, 02 the concepts, 03 the worked flow, 04 testing and debugging, 05 exercises with Goal and Check, 06 solutions plus repo-wide review findings, 07 the trace lab, and VERIFICATION.md the evidence and its limits.
