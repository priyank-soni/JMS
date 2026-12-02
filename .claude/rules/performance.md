---
paths:
  - "src/**/*.cs"
---

# Performance Engineering Standards

## Scope & Precedence
- Applies to production code under `src/`: API endpoints, services, data access, background workers.
- Tests, migrations, seed data and one-off tools are exempt unless they run in production.
- **MUST** = required; violations are bugs. **SHOULD** = default; deviate only with a stated reason.
- **ASK FIRST** = do not add on your own. Flag the need and confirm before implementing.
- When rules conflict, correctness wins, then simplicity. Do not add an optimization without a measured or clearly demonstrable need.
- Follow existing project patterns (resilience library, caching abstraction, job framework) over introducing new ones.

## 1. Async
- MUST use async APIs for all I/O and `await` them; no `.Result`, `.Wait()`, `.GetAwaiter().GetResult()`.
- MUST accept and pass `CancellationToken` through every async call in the request path (controllers, handlers, services, EF, HttpClient).
- MUST NOT use `async void` (except event handlers) or `Task.Run` to wrap I/O in request code.
- SHOULD use `Task.WhenAll` for independent I/O, **only** when no two tasks share a `DbContext` (use `IDbContextFactory` for parallel queries).

## 2. EF Core & Data Access
- MUST project to DTOs with `.Select()` for read paths (Dapper: list the needed columns, never `SELECT *`); return only needed columns.
- MUST use `.AsNoTracking()` when returning entities that won't be modified.
- MUST filter, sort and paginate in the query — never call `ToList()`/`AsEnumerable()` before `Where`/`OrderBy`/`Skip`/`Take`.
- MUST paginate list endpoints: default page size 20, max 100 (clamp, don't reject).
- SHOULD use keyset (cursor) pagination instead of `Skip`/`Take` for large tables or infinite-scroll feeds.
- MUST avoid N+1: no queries inside loops; load related data via projection or a single batched query.
- MUST NOT enable or rely on lazy loading; load related data explicitly.
- SHOULD use `AsSplitQuery()` when including multiple collections.
- MUST use `ExecuteUpdateAsync` / `ExecuteDeleteAsync` for set-based updates that no aggregate rule governs (cleanup, maintenance, bulk flags) instead of load-modify-save. Changes governed by invariants or domain events go through the aggregate (see `architecture.md`).
- MUST keep transactions short; no HTTP calls or other external I/O inside a transaction.
- MUST keep a bounded EF command timeout (default 30 s); raise it only per operation, with a stated reason.
- MUST use optimistic concurrency (row version / concurrency token) or atomic SQL for contended updates (balances, counters, inventory).
- SHOULD note in the summary when a new query filters/sorts on columns that likely lack an index. Do not create performance indexes without asking (unique and constraint indexes that back invariants follow `migrations.md`).

## 3. HTTP & External Services
- MUST use `IHttpClientFactory` (named or typed clients); never `new HttpClient()` per call.
- MUST NOT inject typed `HttpClient`s into Singletons; inject `IHttpClientFactory` and create clients per use.
- MUST set an explicit timeout on every outbound client (default 10–30 s) and pass `CancellationToken`.
- SHOULD retry only idempotent requests on transient failures (5xx, 408, 429, network): max 3 attempts, exponential backoff with jitter, honoring `Retry-After`. Use the project's existing resilience setup.
- ASK FIRST: circuit breakers, bulkheads/concurrency limiters, new resilience libraries.

## 4. Memory & Allocations
- MUST stream large payloads and files (`Stream`, `IAsyncEnumerable<T>`); never buffer whole files or unbounded result sets in memory.
- MUST NOT enumerate an `IEnumerable`/`IQueryable` more than once; materialize once if reused.
- MUST NOT serialize/deserialize the same data repeatedly or round-trip through strings unnecessarily.
- MUST reuse `JsonSerializerOptions` (static or singleton); never create one per call.
- SHOULD use `StringBuilder` for string building in loops.
- `ArrayPool`, `Span<T>`, object pooling, source-generated serializers: only with profiling evidence.

## 5. Caching
- ASK FIRST before adding any cache. When proposing one, state: what is cached, key format, TTL, invalidation trigger, and size bound.
- When caching is approved:
  - MUST set expiration on every entry and bound cache size.
  - MUST include user/tenant ID in keys for user-specific data.
  - MUST use a distributed cache when data must be consistent across instances.
  - SHOULD prevent stampedes (`HybridCache` or a single-flight lock per key).

## 6. Concurrency & DI
- MUST register services with correct lifetimes; DbContext and request-specific services are Scoped.
- MUST NOT inject Scoped services into Singletons; use `IServiceScopeFactory` inside the Singleton.
- MUST make Singletons thread-safe; prefer immutable state or `Concurrent*` collections over locks.
- MUST NOT hold locks across `await`; use `SemaphoreSlim` if async exclusion is required.
- MUST create a new DI scope per unit of work in `BackgroundService`/hosted services, and honor `stoppingToken` for clean shutdown.

## 7. API & Resource Protection
- MUST return DTOs with only the fields the client needs; never return EF entities directly.
- MUST NOT perform work exceeding ~a few seconds inside a request; return 202 and hand off to a background worker.
- SHOULD apply request timeouts (`AddRequestTimeouts`) to endpoints, using the project's default policy where one exists.
- ASK FIRST: rate limiting policies, new queues or durable job infrastructure (use the existing one if present).

## 8. Logging
- MUST use message templates: `_logger.LogInformation("Order {OrderId} created", id)` — never string interpolation.
- MUST NOT log per-item inside hot loops at Information level or above.
- SHOULD add `Activity`/OpenTelemetry spans only where the project already uses tracing.

## Completion Checklist
When a change touches data access, I/O, DI, or request handling, end your summary with a **Performance notes** section listing:
1. Queries added or changed, and any likely missing indexes.
2. N+1, unbounded loading, or buffering risks (or "none").
3. Async/cancellation coverage confirmed for new paths.
4. Any ASK FIRST items you recommend, with justification.
5. Trade-offs made (e.g., simplicity over a possible optimization).
