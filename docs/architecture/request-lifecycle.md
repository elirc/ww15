# Request Lifecycle

Request: Buyer loads a transaction detail page
1. `src/app/api/transactions/[id]/route.ts` — `GET` calls `requireAuthenticated(session)` and forwards the transaction ID to the transaction service.
2. `src/lib/http/with-route.ts` — `withRoute()` wraps the handler, builds route context, and catches mapped errors.
3. `src/lib/http/route-context.ts` — `buildRouteContext()` attaches the current session resolved from cookie or test header.
4. `src/services/transaction-service.ts` — `getTransactionDetail()` asks the repository for the visible aggregate and then applies `sanitizeAggregateForViewer()` to strip internal docs, commission data, and audit logs for non-operators.
5. `src/repositories/prisma/prisma-transaction-repository.ts` — `findVisibleAggregateById()` scopes the query with `buildTransactionVisibilityWhere(user)` before fetching the transaction aggregate.
6. Returns `200` with `{ user, transaction }`.

Request: Agent advances a transaction from `DUE_DILIGENCE` to `CLEAR_TO_CLOSE`
1. `src/app/api/transactions/[id]/status/route.ts` — `PATCH` parses the request body with `updateTransactionStatusSchema`.
2. `src/lib/http/with-route.ts` — `withRoute()` builds the auth-aware request context.
3. `src/lib/validation/transactionSchemas.ts` — `updateTransactionStatusSchema.parse()` rejects malformed or unknown status values.
4. `src/services/transaction-service.ts` — `updateStatus()` loads the aggregate, calls `requireWorkflowManager()`, and checks `assertValidTransactionTransition()`.
5. `src/lib/permissions/guards.ts` — `requireWorkflowManager()` ensures the caller is the assigned agent or a broker.
6. `src/lib/workflows/transactionWorkflow.ts` — `assertValidTransactionTransition()` rejects impossible state changes.
7. `src/repositories/prisma/prisma-transaction-repository.ts` — `updateTransactionStatus()` writes the new state and `createAuditEvent()` records the transition.
8. Returns `200` with `{ transaction }`.

Request: Broker adds a new internal commission document
1. `src/app/api/transactions/[id]/documents/route.ts` — `POST` parses the document payload with `createDocumentSchema`.
2. `src/lib/http/with-route.ts` — `withRoute()` standardizes context and error mapping.
3. `src/lib/validation/documentSchemas.ts` — `createDocumentSchema.parse()` validates title, kind, and visibility.
4. `src/services/document-service.ts` — `createDocument()` loads the transaction aggregate and applies `requireWorkflowManager()`.
5. `src/repositories/prisma/prisma-transaction-repository.ts` — `findVisibleAggregateById()` confirms the broker can access the transaction, and `createDocument()` persists the new record.
6. `src/repositories/prisma/prisma-transaction-repository.ts` — `createAuditEvent()` records `document.created`.
7. Returns `201` with `{ document }`.

Request: Buyer tries to create a listing and gets rejected
1. `src/app/api/listings/route.ts` — `POST` authenticates the request and parses the listing body with `createListingSchema`.
2. `src/lib/http/with-route.ts` — `withRoute()` ensures the handler runs inside the standard auth/error envelope.
3. `src/lib/validation/listingSchemas.ts` — `createListingSchema.parse()` accepts the payload shape because the input is well-formed.
4. `src/services/listing-service.ts` — `createListing()` calls `requireListingManager(session)`.
5. `src/lib/permissions/guards.ts` — `requireListingManager()` throws `ForbiddenError` because buyers are not allowed to create listings.
6. Returns `403` with `{ error: { code: "FORBIDDEN", message: ... } }`.

Request: Assigned buyer submits an offer
1. `src/app/api/transactions/[id]/offers/route.ts` — `POST` calls `requireAuthenticated(session)` (line 15), then `submitOfferSchema.parse()` (line 16).
2. `src/services/transaction-service.ts` — `submitOffer()` (68-82) runs `requireAggregate()` (viewer gate) and `requireOfferSubmitter()` (offer gate).
3. `src/repositories/prisma/prisma-transaction-repository.ts` — `createOffer()` inserts with `status: "SUBMITTED"` and the server-set `submittedById` (122-136).
4. Same repository — `updateTransactionStatus(id, "OFFER_SUBMITTED")` (138-147). No workflow validation runs here.
5. Same repository — `createAuditEvent(..., "offer.submitted", { amount })`.
6. Returns `201` with `{ offer }`.

Note: steps 3-5 are three independent statements. A failure in step 4 or 5 leaves the earlier writes in place.

## How failures become responses

`errorResponse()` (`src/lib/http/responses.ts:14-49`) is the single mapper behind `withRoute()`:

| Thrown | Status | Body `error.code` |
|---|---|---|
| `UnauthorizedError` | 401 | `UNAUTHORIZED` |
| `ForbiddenError` | 403 | `FORBIDDEN` |
| `NotFoundError` | 404 | `NOT_FOUND` |
| `ConflictError` (e.g. illegal transition) | 409 | `CONFLICT` |
| `ValidationError` | 400 | `VALIDATION_ERROR` |
| `ZodError` | 400 | `VALIDATION_ERROR`, with `details: error.flatten()` |
| anything else (Prisma errors, `SyntaxError` from `request.json()`) | 500 | `INTERNAL_SERVER_ERROR` |

Ordering matters. Every route above calls `requireAuthenticated` **before** parsing, so anonymous callers get 401 even with a malformed body. Authorization, however, happens inside the service, **after** parsing. An authenticated but unauthorized caller with a malformed body gets 400, not 403.
