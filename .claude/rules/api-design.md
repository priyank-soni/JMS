---
paths:
  - "**/Endpoints/**/*.cs"
  - "**/*Endpoints.cs"
  - "**/Controllers/**/*.cs"
  - "**/*Controller.cs"
  - "**/*Request.cs"
  - "**/*Response.cs"
  - "**/Program.cs"
---

# API Design

## Scope
- Applies to HTTP endpoints and their request/response contracts, whether built with Minimal APIs or controllers.
- Use the endpoint style the project (or the specific API project) already uses. Never mix Minimal APIs and controllers within one API project, and do not migrate between them without asking.
- Where a rule differs by style, it is written as **Minimal APIs** / **Controllers**; apply only the one that matches.
- Error responses follow `errors.md`; auth and input safety follow `security.md`; pagination limits and timeouts follow `performance.md`.
- The API is a public contract. Consistency with existing endpoints beats local preference.

## 1. Endpoint Structure
- One endpoint class per feature/resource. Apply route prefix, tags, auth, and shared filters once at that level:
  - **Minimal APIs:** `Orders/OrderEndpoints.cs` with `MapGroup("/api/v1/orders")`.
  - **Controllers:** `OrdersController` with `[ApiController]`, `[Route("api/v1/orders")]`, and class-level `[Authorize]`/`[Tags]`.
- Design endpoints around business resources and use cases, not database tables. Do not generate CRUD endpoints per entity.
- Endpoints stay thin: bind the request → map it to a command/query → call the handler (validation runs before it) → map the Dto to a response, or `ToProblem()`. No business logic, EF queries, or `HttpClient` calls in endpoint code (see `architecture.md`).
- Every endpoint has a unique name (e.g. `GetOrderById`) and a summary:
  - **Minimal APIs:** `.WithName(...)` and `.WithSummary(...)`.
  - **Controllers:** `[EndpointName(...)]` and `[EndpointSummary(...)]` on the action.

## 2. Routes & Naming
- Routes use plural, lowercase, kebab-case nouns: `/api/v1/orders/{orderId}/line-items`. No verbs, no trailing slashes, no file extensions.
- Nest at most one level (`/orders/{orderId}/line-items`); deeper relationships get their own top-level resource.
- State transitions that aren't simple field updates use action sub-resources: `POST /orders/{orderId}/cancel`, not `PATCH` with a status field.
- JSON properties are camelCase. Query parameters are camelCase (`?pageSize=20&sortBy=createdAt`).

## 3. HTTP Methods & Status Codes
| Operation | Method | Success |
|---|---|---|
| Get one / list | `GET` | 200 |
| Create | `POST` | 201 + `Location` header + created resource (`TypedResults.CreatedAtRoute` / `CreatedAtAction`) |
| Action / command | `POST` | 200 with body, or 204 |
| Long-running job | `POST` | 202 + `Location` of a status endpoint |
| Full replace | `PUT` | 200 with body, or 204 |
| Partial update | `PATCH` | 200 with body, or 204 |
| Delete | `DELETE` | 204 (404 if it doesn't exist or isn't visible) |

- `GET` is safe (never changes state). `PUT` and `DELETE` are idempotent: repeating the same request has the same effect.
- Error statuses come from `errors.md`.

## 4. Contracts (DTOs)
- Request and response types are `sealed record`s named `{Action}{Resource}Request` and `{Resource}Response` (e.g. `CreateOrderRequest`, `OrderResponse`, `OrderSummaryResponse`), defined next to the feature's endpoints.
- Never reuse a request type as a response type, and never share one DTO across unrelated endpoints.
- Map requests to commands/queries and application Dtos to responses explicitly (static `ToCommand()`/`ToResponse()` or extension methods next to the contract). No reflection-based mappers (AutoMapper, Mapster) unless the project already uses one.
- Mark mandatory request properties `required`; optional properties are nullable.
- Collections in responses are empty arrays, never `null`.
- Formats:
  - Dates and times: `DateTimeOffset`, serialized as ISO 8601 UTC. Date-only values: `DateOnly`.
  - Enums: serialized as strings, never integers.
  - Money: `decimal` with an explicit currency code; never `double`/`float`.
  - IDs: opaque strings or GUIDs; never expose sequential database IDs where enumeration matters (see `security.md`).
- Do not change global JSON options; use the project's configured `JsonOptions`.

## 5. Lists, Filtering & Sorting
- List endpoints never return a bare array. Return a page object: `{ "items": [...], "page": 1, "pageSize": 20, "totalCount": 135 }`, or `{ "items": [...], "nextCursor": "..." }` for cursor pagination.
- Include `totalCount` only when it's cheap; it costs an extra query.
- Filters are named query parameters (`?status=shipped&customerId=...`). Sorting uses `sortBy` and `sortDirection` (`asc`/`desc`) against an allow-list (see `security.md`).
- Sorting MUST be deterministic: always end with a unique tie-breaker (e.g. `.OrderByDescending(x => x.CreatedAt).ThenByDescending(x => x.Id)`). Every paginated query has a default sort.
- Bind more than three query parameters into a record: `[AsParameters]` (**Minimal APIs**) or `[FromQuery]` on a record parameter (**Controllers**).

## 6. Versioning & Compatibility
- Version in the URL path (`/api/v1/...`) via the route group or controller route prefix. A new major version is a new group or controller; do not add a versioning library without asking.
- Breaking changes require a new version and user approval:
  - removing or renaming a field, endpoint, or query parameter
  - changing a field's type, format, or meaning
  - making an optional request field required, or adding a required one
  - changing a success status code or an `errorCode`
  - tightening validation on existing fields
- Non-breaking (allowed): adding optional request fields, new response fields, new endpoints, new `errorCode` values.
- Deprecate before removing: mark the endpoint deprecated in the OpenAPI document (using the project's existing operation transformer or convention), and note the replacement in the summary.

## 7. OpenAPI
- Use the built-in OpenAPI support (`AddOpenApi()`/`MapOpenApi()`). Do not add Swashbuckle or NSwag without asking.
- Document every success and error status the endpoint can return:
  - **Minimal APIs:** return `TypedResults` with an explicit `Results<...>` type (e.g. `Task<Results<Ok<OrderResponse>, ProblemHttpResult>>`), plus `.ProducesProblem(...)` / `.ProducesValidationProblem()` for error statuses.
  - **Controllers:** return `ActionResult<T>` and declare each status with `[ProducesResponseType<T>(StatusCodes.Status200OK)]` and `[ProducesResponseType<ProblemDetails>(...)]`.
- The OpenAPI document declares the security scheme, and each endpoint's required permission or policy appears in its description or metadata.

## 8. Concurrency & Idempotency
- Where the entity has a row version, return it as an `ETag` and require `If-Match` on `PUT`/`PATCH`/`DELETE`; a mismatch returns 412.
- `POST` endpoints that clients may retry (payments, orders, external side effects) accept an `Idempotency-Key` header using the project's idempotency mechanism. If none exists, flag it rather than building one.

## 9. Caching Headers
- Responses with user-specific or sensitive data send `Cache-Control: no-store` unless explicitly designed for caching.
- Do not add output caching or response caching without asking (see `performance.md`).

## Completion Checklist
For new or changed endpoints, add to your summary:
1. Method, route, success status, and every error status.
2. Request/response contract changes, and whether any are breaking.
3. API tests added as `testing.md` requires.
