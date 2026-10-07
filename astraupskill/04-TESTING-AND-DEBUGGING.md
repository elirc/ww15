# Debugging

## How the harness loads production code

`tests/helpers/load-typescript.mjs` reads each `.ts` file, strips type annotations with `stripTypeScriptTypes` (line 38), and evaluates the module in a `node:vm` context (line 39). `@/` specifiers resolve against `aliasRoot`, which defaults to `<root>/src` (lines 8 and 47). Any bare package import throws `Unstubbed external dependency` (line 49), unless it is one of three allowed `node:` builtins (line 12).

This test passes **no stubs** (test line 5). That works only because the files it reaches import nothing outside `src/`:

- `transaction-service.ts` imports types, errors, guards, and the workflow module.
- `guards.ts` imports errors and policies.
- `policies.ts` imports only types.
- `transactionWorkflow.ts` imports only errors.

The type-only imports (`import type ...`) disappear during stripping. If someone adds a plain `import { something } from "zod"` to one of these files, the lab breaks with a clear message rather than silently passing.

Also note `root: path.resolve('.')` on line 5. Run the command from the repository root, or the loader cannot find `src/`.

## The ledger

Each `fixture()` call creates a fresh `calls` array (line 9). Every repository double pushes a tuple: `['get', id, user]`, `['create', id, data]`, `['status', id, status]`, `['audit', ...args]`. Assertions compare `calls.map(x => x[0])` for order, then deep-equal individual tuples for arguments. `JSON.parse(JSON.stringify(...))` (line 16) strips prototype differences between objects created inside the VM context and objects created by the test.

## Debugging playbook

- **`status` appears after a rejected `create`:** an `await` was removed or a `try/catch` swallowed the error. Check `transaction-service.ts:72-76`.
- **A broker or agent succeeds:** the offer gate was bypassed or `canSubmitOffer` was loosened. Check `transaction-service.ts:70` and `policies.ts:33`.
- **`['get']` is missing entirely:** the service started trusting a cached aggregate or skipped `requireAggregate`.
- **The returned value is not `f.offer`:** the service began re-reading or reshaping the offer. Decide whether that is intended, then update line 15.
- **`TypeError: e.statusCode` is undefined:** the thrown error is no longer an `AppError`. Check whether `errors.ts` changed its field name (it uses `statusCode`, line 11, not `status`).

## What the four cases do not cover

- Route-level behavior: the 401 for a missing session, the 400 for a Zod failure, and the `created` 201 status.
- Status legality. No case uses a `CLOSED` or `CANCELLED` fixture.
- A real repository. The double ignores `user` in `findVisibleAggregateById`, so the query-level visibility filter (`prisma-transaction-repository.ts:57-71`) is never exercised.
- Rollback. The double has no storage.

## The Vitest suite

`npm test` runs `vitest run` (`package.json:10`) over:

- `tests/api/listings-auth.test.ts`
- `tests/services/transaction-data-isolation.test.ts`
- `tests/services/transaction-status-transition.test.ts`
- `tests/validation/commission-schema.test.ts`

They use the in-memory `tests/fixtures/fake-transaction-repository.ts`. The `.mjs` lab is a separate `node:test` file, and the original evidence records only the lab command.

## Exercise

**Goal:** Prove that the lab cannot see the query-level visibility filter.
**Check:** Change the double's `findVisibleAggregateById` to return `null` when `user.id !== aggregate.transaction.buyerId && user.role !== 'BROKER' && user.id !== aggregate.transaction.agentId`. The unassigned-buyer case then fails with 404 instead of 403, because `requireAggregate` throws before the guard. That mirrors what the Prisma repository does in production.
