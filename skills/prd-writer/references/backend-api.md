# Backend API PRD Template

Use when the product is a headless backend service exposing REST, GraphQL, RPC, or event-based interfaces — with no end-user UI. Internal platform services, third-party APIs, and microservices fit here.

This file shows what concrete, specific content looks like for a backend API — it is not a structural rewrite of SKILL.md.

---

## Common features to consider

Surface these in the Phase 2 interview:

- **Interface style** — REST, GraphQL, gRPC, WebSocket, async/event (Kafka, SQS, RabbitMQ); often a mix
- **Authentication** — API keys, OAuth 2.0 (client credentials, authorization code), JWT, mTLS, signed requests
- **Authorization** — scopes/permissions per endpoint, resource-level access checks, organization isolation
- **Rate limiting** — per-key, per-IP, per-endpoint; token bucket vs fixed window; 429 response format
- **Versioning strategy** — URL path (`/v1/`), header (`Accept-Version`), or content negotiation; deprecation policy
- **Idempotency** — idempotency keys for writes; how duplicate keys behave
- **Pagination** — cursor vs offset; default and max page size
- **Filtering & sorting** — supported fields, allowed operators, syntax
- **Bulk operations** — single-call multi-resource ops; partial-success semantics
- **Webhooks** — event types, delivery guarantees (at-least-once), retry policy, signature verification
- **Observability** — structured logs, metrics, traces, request IDs propagated end-to-end
- **OpenAPI / schema publication** — auto-generated docs, client SDK generation
- **SLA / SLO targets** — availability (e.g., 99.9% monthly), latency (e.g., p95 < 200ms reads)

---

## What "specific" looks like — backend API capabilities

> Bad: "Endpoint to create an order."

> Good: "`POST /v1/orders` accepts a JSON body with `customer_id` (UUID, required), `line_items` (array, 1-100 items, each with `sku` and `quantity` 1-999), `shipping_address` (object, required), and `idempotency_key` (header, UUID, optional). Returns 201 with the created order body and `Location: /v1/orders/{id}` header on success. Returns 400 with `errors: [{field, message}]` on validation failure, 409 if the idempotency_key was previously used with a different body, 422 if any SKU is out of stock. p95 latency target: 300ms. Rate limit: 60 requests per minute per API key."

> Bad: "List endpoint with pagination."

> Good: "`GET /v1/orders?cursor=...&limit=...&status=...&created_after=...` returns up to 100 orders per page (default 25). Filtering: `status` accepts one of `pending|paid|shipped|cancelled`; `created_after` accepts ISO 8601 timestamps. Response includes `data` array and `next_cursor` (null when no more pages). Cursors are opaque and stable across new inserts. Sorting is fixed by `created_at` descending. p95 < 200ms."

Always specify:
- Exact request/response shape and content types
- All status codes that can be returned and what each means
- Required vs optional fields, with concrete validation rules
- Rate limits per endpoint or endpoint group
- Latency targets per endpoint type (read, write, expensive query)
- Authentication/authorization requirements per endpoint
- Idempotency semantics for non-idempotent operations
- Pagination contract (cursor format, max page size, sort order)

---

## Common Foundation features for backend APIs

Almost always Foundation in Section 8 Part 2:

- **Service scaffolding & framework setup** — HTTP framework (Express, FastAPI, Gin, Spring Boot), routing conventions, request/response middleware, error handler, base directory layout
- **Database & schema management** — connection pool, migration tool, base ORM/query layer, transaction conventions
- **Authentication middleware** — token verification, identity propagation, audit context, multi-tenant scoping if applicable
- **Logging, metrics & tracing baseline** — structured logger, request ID generation, metric registry, trace propagation headers

Sometimes Foundation:
- **Background job runner** — if many features dispatch async work
- **Event publisher/consumer setup** — for event-driven architectures
- **API gateway / rate limiter** — when implemented in-service vs in front of it

---

## Error Handling — common backend API scenarios

- **Validation failure** — return 400 with structured `errors: [{field, code, message}]`, never just a string
- **Authentication failure** — 401 with generic message (do not reveal whether the user exists)
- **Authorization failure** — 403 with generic message for security-sensitive resources; informative message ("missing scope `orders:write`") for self-service contexts
- **Resource not found** — 404; do not leak existence information when authorization would otherwise hide it (use 404 instead of 403)
- **Conflict** — 409 for idempotency violations or version mismatches; include the conflicting field
- **Rate limit exceeded** — 429 with `Retry-After` header and remaining-quota headers
- **Downstream dependency failure** — 502/503/504 with retry guidance; circuit breaker behavior
- **Idempotency replay** — return the original response; do not re-execute the operation
- **Partial bulk failure** — 207 multi-status or 200 with per-item status array, depending on the convention

Document the exact error envelope shape once in a "Conventions" section and reference it from each feature.

---

## Cross-Feature Integration — backend API examples

- "Creating an order via F02 publishes an `order.created` event consumed by F05 (inventory reservation) and F07 (notification dispatch)"
- "Authentication tokens issued by F01 are validated by every authenticated endpoint (F02-FNN) using shared JWT middleware"
- "Updating a customer via F03 increments their `version` field, causing F06 (subscription billing) to refresh its cached customer state on next access"
- "Webhook delivery in F08 includes a signature verifiable by the recipient against the secret rotated in F09"
- "Bulk import in F10 enqueues N items into the async processor F11, with per-item results retrievable via F12"
