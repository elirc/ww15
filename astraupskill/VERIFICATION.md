# Verification

## 1. Recorded by the original Astra run (not re-run for this revision)

[evidence/results.json](evidence/results.json) records one check:

- command `node --experimental-vm-modules --test tests/transaction-offer-policy.test.mjs`
- `exitCode: 0`, `passed: true`, `executedTests: 4`, elapsed 3.78 s, started 2026-09-22T03:14:22Z
- `cwd` was a staging directory on the author's machine (`...\stage\678b11ff9b03`), not this clone

The log it names, `crud-b05-astra-runtime.log`, is **not committed**. Only `results.json` exists under `astraupskill/evidence/`, so an earlier link to "captured output" does not resolve here.

The recorded limits, which still apply:

1. Four cases load the real viewer and offer guards, the policy, and the error classes. Only the repository port is a double.
2. No Next.js, native persistence, external provider, or rollback was executed.
3. Status or audit failures can follow earlier attempted writes. There is no service-level transaction.
4. `submitOffer` does not call the workflow-transition validator that `updateStatus` uses.

## 2. Confirmed by reading this clone

- [`snapshots/transaction-service.ts.original.txt`](snapshots/transaction-service.ts.original.txt) is the reading copy. No production source change was part of this delivery.
- [`tests/transaction-offer-policy.test.mjs`](../tests/transaction-offer-policy.test.mjs) has four `test(...)` calls, at lines 14, 18, 21, and 24. The second loops over three actors, and the third over three fault points.
- The test passes no loader stubs (line 5). Every module it reaches imports only from `src/` or type-only modules.
- `transaction-service.ts:68-82` performs create, status, and audit without a transaction. Line 87 is the only call site of `assertValidTransactionTransition` in this service.
- `prisma-transaction-repository.ts:149-168` updates checklist items and milestones by id alone (finding 1 in chapter 06).

## 3. Never executed, as far as the repo records

- `npm test` (four Vitest files under `tests/api`, `tests/services`, `tests/validation`)
- `next build`, `tsc`, `prisma migrate`, `prisma db seed`
- any HTTP request. The status codes in chapter 07 come from reading `withRoute`, the guards, and `errorResponse`
- concurrent offers, or rollback behavior against PostgreSQL

## Closing the gaps

1. Re-run the lab and commit the log next to `results.json`.
2. Add the `CLOSED`-transaction case from chapter 05 exercise 5. It is expected to expose the missing lifecycle check, and it will keep exposing it until the service is fixed.
3. Add a route test for the checklist IDOR (chapter 05 exercise 6) against the Vitest fake repository.
4. Add a provider-backed test for atomic offer submission once a unit-of-work port exists.
