---
paths:
  - "src/*.Domain/**/*.cs"
  - "src/*.Application/**/*.cs"
  - "src/*.Infrastructure/**/*.cs"
  - "src/*.Api/**/*.cs"
---

# Error Handling

## Scope
- This file is the single source for error handling, exceptions, validation, and API error responses. Other rule files defer to it.
- Use the project's error mechanisms: `Result`/`Result<T>` and `Error` (in `Domain/Common/Results/`, so Domain can return them), per-feature `XxxErrors` classes, `IExceptionHandler`s, and FluentValidation. Do not introduce alternatives (ErrorOr, FluentResults, OneOf, custom result types) without asking.

## 1. Expected vs. Unexpected Failures
- **Expected** failures (not found, conflict, business rule violation) are return values, not exceptions: return `Result`/`Result<T>` carrying an `Error`. Private helpers may return `null` for "not found"; handlers and public Domain methods return `Result`.
- Each `Error` has a `Code`, a client-safe `Message`, and an `ErrorType` (`Validation`, `NotFound`, `Conflict`, `BusinessRule`). Domain and application code never reference HTTP status codes.
- Validation failures use `ValidationError : Error`, which adds `IReadOnlyDictionary<string, string[]> Errors` (field → messages) and has the code `Common.ValidationFailed`.
- Define errors as `static readonly` fields in a per-feature class: domain errors next to the aggregate in Domain (e.g. `Domain/Orders/OrderErrors.cs` → `OrderErrors.AlreadyCancelled`), application-only errors next to the use case in Application. Reuse an existing error before adding a new one; never create inline `new Error(...)` in handlers.
- **Unexpected** failures (bugs, database outages, broken invariants) are exceptions and propagate to the global handler.
- Throw only for broken invariants and programmer errors: guard helpers (`ArgumentNullException.ThrowIfNull`, etc.) and `InvalidOperationException` for invalid state.

## 2. Catching Exceptions
- Do not add `try`/`catch` unless you can do something useful: translate, add context, or clean up. Otherwise let it propagate.
- Catch specific types. Catch `Exception` only in the global handler.
- No empty `catch` blocks. A deliberate catch-and-continue MUST log and have a comment explaining why.
- Rethrow with `throw;`. When wrapping, pass the original as `innerException` and add context (IDs, operation name), not a restated message.
- Use exception filters (`catch (X ex) when (...)`) instead of catch-check-rethrow.
- Either log or rethrow, never both. The layer that handles the exception logs it.

## 3. Translating Database Failures
- Translate EF Core exceptions inside Infrastructure (the `DbContext` implementation). `DbUpdateException` and `NpgsqlException` never reach Domain, Application handlers, or controllers as-is.
  - The `DbContext` overrides `SaveChangesAsync` and translates:
    - `DbUpdateConcurrencyException` → Application-defined `ConcurrencyConflictException` (`errorCode` `Common.ConcurrencyConflict`).
    - `DbUpdateException` whose inner exception is `PostgresException { SqlState: PostgresErrorCodes.UniqueViolation }` → `DuplicateException`, carrying the business `errorCode` for the violated index (e.g. `Payment.DuplicateRequest`; see `api-design.md` §8).
  - A global `IExceptionHandler` maps both to 409 `ProblemDetails` with their `errorCode`. Check for duplicates in the handler first where possible, so the common case returns a `Result`.
- Domain code MUST NOT reference infrastructure exception types.

## 4. Global Exception Handling
- Register `AddProblemDetails()`, one or more `IExceptionHandler` implementations via `AddExceptionHandler<T>()`, and `app.UseExceptionHandler()`. Do not add per-controller or per-action try/catch for the same purpose.
- Each handler handles only the exception types it knows and returns `false` for the rest; a final handler maps everything else to a generic 500.
- The developer exception page is for the Development environment only.

## 5. API Error Responses
- All error responses use RFC 9457 `ProblemDetails` (`application/problem+json`). Never return 200 for a failed operation.
- Status codes:

  | Situation | Status |
  |---|---|
  | Malformed or invalid request data | 400 (`ValidationProblemDetails`) |
  | Not authenticated / not permitted (a user the action's policy rejects) | 401 / 403 |
  | Resource not found | 404 |
  | State conflict, duplicate, concurrency conflict | 409 |
  | Valid request that violates a business rule | 422 |
  | Unexpected exception | 500 |

- `title` and `detail` are client-safe text written for the caller. Never put `ex.Message`, stack traces, SQL, file paths, or type names in a response.
- Convert failed results to responses only through `result.ToProblem()` (an `ActionResult` extension), which maps `ErrorType` → status (`Validation` 400, `NotFound` 404, `Conflict` 409, `BusinessRule` 422). Controllers never build `ProblemDetails` by hand.
- Business errors include the `Error.Code` as a machine-readable `errorCode` extension, formatted `Feature.Reason` (e.g. `Order.AlreadyCancelled`). Codes are a public contract: never rename, remove, or reuse one; only add new codes.
- Every problem response includes a `traceId` extension (from `Activity.Current?.Id ?? HttpContext.TraceIdentifier`), set once in `CustomizeProblemDetails`.

## 6. Validation
- Every command or query that takes input has a FluentValidation validator, and its handler validates explicitly as its first step, before any database call:
  ```csharp
  var validation = await validator.ValidateAsync(command, cancellationToken);
  if (!validation.IsValid)
  {
      return validation.ToError();
  }
  ```
  `ToError()` is the one shared helper (in `Application/Common`) that turns a `ValidationResult` into an `Error` of type `Validation` carrying the field errors; `ToProblem()` renders it as `ValidationProblemDetails`. There is no validation pipeline, decorator, or action filter.
- Which component produces a 400:
  - Any binding failure (invalid JSON, a wrong value type, an unparseable route or query value) gets the automatic `[ApiController]` 400. `Program.cs` configures `InvalidModelStateResponseFactory` once so it also carries `errorCode` `Common.ValidationFailed`. Route IDs use constraints (`{orderId:guid}`).
  - Every other 400 comes from the validator. Request contracts follow `api-design.md` §4 so missing fields reach it.
- Input validation (shape, required fields, ranges, formats, max lengths) → 400 with field-level `errors`. Business rule checks (state, limits) belong in Domain → 422 or 409.
- Validation failures are never exceptions.

## 7. Logging
- Log unexpected exceptions once, at the handling boundary, at `Error` level, passing the exception object: `logger.LogError(ex, "Failed to create order {OrderId}", orderId)`.
- Expected failures (validation, not found, conflicts) log at `Information` or `Debug`, or not at all; never `Error`.
- Include identifiers needed to diagnose (entity IDs, operation); rely on the logging scope for trace IDs instead of adding them manually.
- Sensitive data in logs follows `security.md`; this includes exception messages you construct.

## 8. Cancellation
- Let `OperationCanceledException` propagate when the caller's token was cancelled; do not catch-and-wrap it, and do not log it as an error.
- Never convert a client-aborted request into a 500.

## Completion Checklist
For changes that add or alter error paths, confirm in your summary:
1. Each new failure path: expected (result) or unexpected (exception), and its HTTP status.
2. No new `catch` without a stated purpose; no exception logged and rethrown.
3. No internal details reachable in any response.
4. Failure-path tests as `testing.md` requires (status code and `errorCode`).
