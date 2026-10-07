# Testing Rationale

`tests/api/listings-auth.test.ts` — `rejects buyers trying to create a listing`

This is the right auth test because it exercises a real protected route, not just a helper function. The failure mode it guards against is subtle but common: a valid authenticated session from the wrong persona reaches a mutation endpoint and the server trusts the UI to have hidden the button. A more complete production suite would add anonymous access coverage, broker success coverage, and a route-level assertion on the exact response body shape.

`tests/validation/commission-schema.test.ts` — `rejects splits that do not sum to one hundred percent`

This is worth a dedicated test because commission math bugs are expensive, socially painful, and easy to introduce when someone later tweaks the input structure. The bug class is "financial mutation accepted despite inconsistent aggregate constraints." A fuller production suite would also cover duplicate recipients, rounding edge cases, negative values, and a service-level integration path through `PUT /api/transactions/[id]/commission-splits`.

`tests/services/transaction-status-transition.test.ts` — `rejects an invalid backwards transition`

This is the smallest high-signal workflow test in the project because transaction state chronology is where CRUD apps stop being mere forms. The bug class is "invalid state machine transition accepted by server-side business logic." A stronger production suite would cover every allowed transition, terminal-state behavior, and audit log creation after successful transitions.

`tests/services/transaction-data-isolation.test.ts` — `does not return another buyer's transaction`

This is the important isolation test because it proves same-role users are still isolated principals. The bug class is "cross-customer data leak despite matching role name." A fuller suite would test agent-to-agent isolation, seller isolation, repository-level Prisma integration against a real test database, and document-level visibility differences inside otherwise valid transaction access.

## `tests/transaction-offer-policy.test.mjs` — runtime lab for the offer boundary

This file belongs to the `astraupskill/` course and runs with `node --experimental-vm-modules --test`, not Vitest. It loads the real `src/services/transaction-service.ts` through `tests/helpers/load-typescript.mjs` (line 5), so the real guards, policies, workflow module, and error classes all execute. Only the repository port is a double, and it records an ordered call ledger.

What it protects:

- the exact create, status, and audit payloads for the assigned buyer, including the server-set `submittedById` (lines 14-17)
- that an unassigned buyer, a broker, and the assigned agent all stop after the lookup with 403 (18-20)
- that create, status, and audit failures propagate the same error object and stop later calls (21-23)
- the 404 for a missing aggregate (24-26)

What it cannot protect:

- The double ignores the user in `findVisibleAggregateById`, so the query-level visibility filter is untested.
- No case covers a `CLOSED` or `CANCELLED` transaction. `submitOffer` does not consult the workflow map (`transaction-service.ts:76`), and no test notices that.
- It never runs a route, so 401 and 400 responses are not covered.

## Highest-value missing tests

1. Checklist and milestone updates with an item id from another transaction. The repository updates by id only (`prisma-transaction-repository.ts:149-168`).
2. An offer on a terminal transaction (above).
3. A broker reading a transaction whose agent belongs to a different `brokerageName`. Today it succeeds by design (`policies.ts:11-13`). A test would pin that decision down.
