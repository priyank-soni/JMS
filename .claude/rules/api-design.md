---
paths:
  - "src/JMS.Api/**/*.cs"
---

# API Design

## Scope
- Applies to controllers and their request/response contracts. JMS uses ASP.NET Core controllers only; never add Minimal API endpoints.
- Error responses follow `errors.md`; authorization and input safety follow `security.md`; pagination limits follow `performance.md`.
- The API is a public contract for a separately deployed frontend. Consistency with existing endpoints beats local preference.

## 1. Controller Structure
- One controller per resource, with `[ApiController]`, `[Route("api/v1/bills")]`, and class-level `[Authorize(Policy = ...)]` and `[Tags]`.
- Design endpoints around shop use cases, not database tables. Do not generate CRUD endpoints per entity.
- Actions stay thin: bind the request → map it to a command/query → call the handler → map the Dto to a response, or `ToProblem()`. No business logic or EF queries in controllers (see `architecture.md`).
- Every action has a unique `[EndpointName(...)]` (e.g. `GetBillById`) and an `[EndpointSummary(...)]`.

## 2. Routes & Naming
- Routes use plural, lowercase, kebab-case nouns: `/api/v1/bills/{billId}/payments`. No verbs, no trailing slashes, no file extensions.
- Nest at most one level (`/bills/{billId}/payments`); deeper relationships get their own top-level resource.
- State transitions that aren't simple field updates use action sub-resources: `POST /bills/{billId}/cancel`, `POST /returns/{returnId}/approve`, not `PATCH` with a status field.
- JSON properties and query parameters are camelCase (`?pageSize=20&sortBy=createdAt`).

## 3. HTTP Methods & Status Codes
| Operation | Method | Success |
|---|---|---|
| Get one / list | `GET` | 200 |
| Create | `POST` | 201 + `Location` header + created resource (`CreatedAtAction`) |
| Action / command | `POST` | 200 with body, or 204 |
| Full replace | `PUT` | 200 with body, or 204 |
| Partial update | `PATCH` | 200 with body, or 204 |
| Delete | `DELETE` | 204 (404 if it doesn't exist) |

- `GET` is safe (never changes state). `PUT` and `DELETE` are idempotent.
- Nothing runs long enough for 202 + a status endpoint; if something would, ask first.
- Error statuses come from `errors.md`.

## 4. Contracts (DTOs)
- Request and response types are `sealed record`s named `{Action}{Resource}Request` and `{Resource}Response` (e.g. `CreateBillRequest`, `BillResponse`, `BillSummaryResponse`), defined next to the controller.
- Never reuse a request type as a response type, and never share one DTO across unrelated actions.
- Map requests to commands/queries and Dtos to responses explicitly (static `ToCommand()`/`ToResponse()` or extension methods next to the contract). No reflection-based mappers (AutoMapper, Mapster).
- Request properties are nullable (`string?`, `decimal?`, `Guid?`) and never use the `required` modifier; the validator decides what is mandatory (see `errors.md` §6). Otherwise a missing field fails during model binding with a different 400 that can expose type names.
- Commands and queries mirror their request: same property names, same nullability, so the validator sees missing fields and its error keys match the JSON. Handlers read non-null values only after validation passes.
- Collections in responses are empty arrays, never `null`.
- Formats:
  - Amounts: `decimal`, always INR, no currency field. Weights: `decimal` grams. Rates: `decimal` INR per gram. Purity: `decimal` fineness (`0.916`). Precision follows `migrations.md`; never `double`/`float`.
  - Dates and times: `DateTimeOffset`, serialized as ISO 8601 UTC. Date-only values are shop days (`DateOnly`, India time; see `csharp.md`), e.g. the date a metal rate applies to.
  - Enums: camelCase strings (`inStock`), never integers.
  - IDs: GUIDs; never expose sequential database IDs. Human-facing bill numbers are a separate field.
- `Program.cs` configures `JsonOptions` once: `JsonStringEnumConverter(JsonNamingPolicy.CamelCase)` and `AllowInputFormatterExceptionMessages = false`. Do not change global JSON options otherwise.

## 5. Lists, Filtering & Sorting
- List endpoints never return a bare array. Return a page object: `{ "items": [...], "page": 1, "pageSize": 20, "totalCount": 135 }`.
- Filters are named query parameters (`?metal=gold&status=inStock`). Sorting uses `sortBy` and `sortDirection` (`asc`/`desc`) against an allow-list (see `security.md`).
- Sorting MUST be deterministic: always end with a unique tie-breaker (e.g. `.OrderByDescending(x => x.CreatedAt).ThenByDescending(x => x.Id)`). Every paginated query has a default sort.
- Bind more than three query parameters into a record with `[FromQuery]`.

## 6. Versioning & Compatibility
- Version in the URL path (`/api/v1/...`) via the controller route. A new major version is a new controller; do not add a versioning library without asking.
- Breaking changes require a new version and user approval:
  - removing or renaming a field, endpoint, or query parameter
  - changing a field's type, format, or meaning
  - making an optional request field required, or adding a required one
  - changing a success status code or an `errorCode`
  - tightening validation on existing fields
- Non-breaking (allowed): adding optional request fields, new response fields, new endpoints, new `errorCode` values.
- Deprecate before removing: mark the action `[Obsolete]` so the OpenAPI document shows it deprecated, and name the replacement in the summary.

## 7. OpenAPI
- Use the built-in OpenAPI support (`AddOpenApi()`/`MapOpenApi()`). Do not add Swashbuckle or NSwag without asking.
- Return `ActionResult<T>` and declare every status with `[ProducesResponseType<T>(StatusCodes.Status200OK)]` and `[ProducesResponseType<ProblemDetails>(...)]`.
- Each action's policy (`Staff` or `OwnerOnly`) appears in its summary or description.

## 8. Concurrency & Idempotency
- Concurrency conflicts on contended aggregates (e.g. selling an `Item`) return 409 through the concurrency token (see `architecture.md` §6). No ETag or `If-Match` headers.
- Payment and advance `POST`s require an `Idempotency-Key` header, stored in a unique column on the payment row (no middleware). This section owns the behavior; other files point here. Open: the Payment and Advance model (child of `Bill` or its own aggregate, and idempotency for an advance with no bill yet) is decided when billing is designed; ask first.

  | Request | Response |
  |---|---|
  | New key | 201, payment created |
  | Same key, same bill, amount, and payment mode (a retry) | 200 with the original payment; the handler finds it by key before saving |
  | Same key, different bill, amount, or payment mode | 409, `errorCode` `Payment.IdempotencyKeyReused` |
  | Two identical requests at the same moment | 409 with `Common.ConcurrencyConflict` or `Payment.DuplicateRequest` (whichever constraint PostgreSQL reports first); a client retry then gets 200 |

## 9. Caching Headers
- Responses send `Cache-Control: no-store`; all shop data is user-specific or sensitive.
- Do not add output or response caching without asking (see `performance.md`).

## Completion Checklist
For new or changed actions, add to your summary:
1. Method, route, policy, success status, and every error status.
2. Request/response contract changes, and whether any are breaking.
3. API tests added as `testing.md` requires.
