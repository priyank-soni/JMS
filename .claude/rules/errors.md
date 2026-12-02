---
paths:
  - "src/**/*.cs"
---

# Error Handling

## Scope
- This file is the single source for error handling, exceptions, and API error responses. Other rule files defer to it.
- Use the project's error mechanisms: `Result`/`Result<T>` and `Error` (in `Domain/Common/Results/`, so Domain can return them), per-feature `XxxErrors` classes, `IExceptionHandler`s, and FluentValidation. Do not introduce alternatives (ErrorOr, FluentResults, OneOf, custom result types) without asking.

## 1. Expected vs. Unexpected Failures
- **Expected** failures (not found, conflict, business rule violation, forbidden) are return values, not exceptions: return `Result`/`Result<T>` carrying an `Error`. Simple internal lookups may return `null` instead.
- Each `Error` has a `Code`, a client-safe `Message`, and an `ErrorType` (`Validation`, `NotFound`, `Conflict`, `BusinessRule`, `Forbidden`). Domain and application code never reference HTTP status codes.
- Define errors as `static readonly` fields in a per-feature class: domain errors next to the aggregate in Domain (e.g. `Domain/Orders/OrderErrors.cs` → `OrderErrors.AlreadyShipped`), application-only errors next to the use case in Application. Reuse an existing error before adding a new one; never create inline `new Error(...)` in handlers.
- **Unexpected** failures (bugs, infrastructure outages, broken invariants) are exceptions and propagate to the global handler.
- Throw only for broken invariants and programmer errors: guard helpers (`ArgumentNullException.ThrowIfNull`, etc.) and `InvalidOperationException` for invalid state.
- Domain-specific exceptions are allowed only where the project already uses them; inherit from a shared base type so the global handler can map them.

## 2. Catching Exceptions
- Do not add `try`/`catch` unless you can do something useful: retry, translate, add context, or clean up. Otherwise let it propagate.
- Catch specific types. Catch `Exception` only at boundaries: the global handler, background job loops, and message consumers.
- No empty `catch` blocks. A deliberate catch-and-continue MUST log and have a comment explaining why.
- Rethrow with `throw;`. When wrapping, pass the original as `innerException` and add context (IDs, operation name), not a restated message.
- Use exception filters (`catch (X ex) when (...)`) instead of catch-check-rethrow.
- Either log or rethrow, never both. The layer that handles the exception logs it.

## 3. Translating Infrastructure Failures
- Translate infrastructure exceptions inside Infrastructure (the `DbContext` implementation, HTTP clients) into application outcomes. `DbUpdateException`, `SqlException`, and `HttpRequestException` never reach Domain, Application handlers, or API code as-is.
  - `DbUpdateConcurrencyException` and unique-constraint violations on save → Application-defined `ConcurrencyConflictException` / `DuplicateException`, mapped to 409 by a global `IExceptionHandler`. Where possible, check for duplicates in the handler first so the common case returns a `Result`.
  - Downstream non-success HTTP response → dependency failure; never forward the downstream body or status to the client.
- Domain code MUST NOT reference infrastructure exception types.

## 4. Global Exception Handling (ASP.NET Core)
- Register `AddProblemDetails()`, one or more `IExceptionHandler` implementations via `AddExceptionHandler<T>()`, and `app.UseExceptionHandler()`. Do not add per-controller or per-endpoint try/catch for the same purpose.
- Each handler handles only the exception types it knows and returns `false` for the rest; a final handler maps everything else to a generic 500.
- The developer exception page is for the Development environment only.

## 5. API Error Responses
- All error responses use RFC 9457 `ProblemDetails` (`application/problem+json`). Never return 200 for a failed operation.
- Status codes:

  | Situation | Status |
  |---|---|
  | Malformed or invalid request data | 400 (`ValidationProblemDetails`) |
  | Not authenticated / not permitted | 401 / 403 |
  | Resource not found (or not visible to the caller) | 404 |
  | State conflict, duplicate, concurrency conflict without `If-Match` | 409 |
  | `If-Match` / `ETag` mismatch | 412 |
  | Valid request that violates a business rule | 422 |
  | Rate limit exceeded (with `Retry-After`) | 429 |
  | Downstream dependency failed / timed out | 502 / 503 / 504 |
  | Unexpected exception | 500 |

- `title` and `detail` are client-safe text written for the caller. Never put `ex.Message`, stack traces, SQL, file paths, type names, or downstream responses in a response.
- Convert failed results to responses only through `result.ToProblem()` (returning `ProblemHttpResult` for Minimal APIs so it fits `Results<...>` return types, or an `ActionResult` variant for controllers), which maps `ErrorType` → status (`Validation` 400, `Forbidden` 403, `NotFound` 404, `Conflict` 409, `BusinessRule` 422). Endpoints never build `ProblemDetails` by hand.
- Business errors include the `Error.Code` as a machine-readable `errorCode` extension, formatted `Feature.Reason` (e.g. `Order.AlreadyShipped`). Codes are a public contract: never rename, remove, or reuse one; only add new codes.
- Every problem response includes a `traceId` extension (from `Activity.Current?.Id ?? HttpContext.TraceIdentifier`), set once in `CustomizeProblemDetails`.

## 6. Validation
- Validate commands and queries with FluentValidation before the handler runs (mediator pipeline, endpoint filter, or action filter, as the project does it) and before any database or external call, so API requests, background jobs, and consumers are all validated. Add a validator for every new command or query that takes input.
- Input validation (shape, required fields, ranges, formats) → 400 with field-level `errors`. Business rule checks (state, limits) belong in the application layer → 422 or 409. Ownership and tenant checks follow `security.md` (404).
- Validation failures are never exceptions.

## 7. Logging
- Log unexpected exceptions once, at the handling boundary, at `Error` level, passing the exception object: `_logger.LogError(ex, "Failed to process order {OrderId}", orderId)`.
- Expected failures (validation, not found, conflicts) log at `Information` or `Debug`, or not at all; never `Error`.
- Include identifiers needed to diagnose (entity IDs, operation); rely on the logging scope for trace/correlation IDs instead of adding them manually.
- Sensitive data in logs follows `security.md`; this includes exception messages you construct.

## 8. Cancellation & Timeouts
- Let `OperationCanceledException` propagate when the caller's token was cancelled; do not catch-and-wrap it, and do not log it as an error.
- Distinguish client cancellation from timeouts: `catch (OperationCanceledException) when (!cancellationToken.IsCancellationRequested)` is a timeout or dependency failure → log as a warning and map to 503/504.
- Never convert a client-aborted request into a 500.

## 9. Background Work
- Each iteration of a `BackgroundService` loop or message consumer catches `Exception`, logs it, and continues (or dead-letters the message). An unhandled exception stops the host.
- Exit the loop cleanly on `OperationCanceledException` when `stoppingToken` is cancelled.

## Completion Checklist
For changes that add or alter error paths, confirm in your summary:
1. Each new failure path: expected (result) or unexpected (exception), and its HTTP status.
2. No new `catch` without a stated purpose; no exception logged and rethrown.
3. No internal details reachable in any response.
4. Failure-path tests as `testing.md` requires (status code and `errorCode`).
