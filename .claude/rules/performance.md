---
paths:
  - "src/JMS.Application/**/*.cs"
  - "src/JMS.Infrastructure/**/*.cs"
  - "src/JMS.Api/**/*.cs"
---

# Performance Standards

## Scope & Precedence
- Applies to production code in Application, Infrastructure, and Api. Tests and migrations are exempt.
- **MUST** = required; violations are bugs. **SHOULD** = default; deviate only with a stated reason. **ASK FIRST** = do not add on your own.
- JMS is a single shop with 2–5 users. When rules conflict, correctness wins, then simplicity. Do not add an optimization without a measured need.

## 1. Async
- MUST use async APIs for all I/O and `await` them; no `.Result`, `.Wait()`, `.GetAwaiter().GetResult()`.
- MUST accept and pass `CancellationToken` through every async call (controllers, handlers, EF).
- MUST NOT use `async void` or `Task.Run` in request code.
- MUST NOT run queries in parallel on one `DbContext`.

## 2. EF Core & Data Access
- MUST project to Dtos with `.Select()` for read paths; return only needed columns.
- MUST use `.AsNoTracking()` when loading entities that won't be modified.
- MUST filter, sort, and paginate in the query: never call `ToList()`/`AsEnumerable()` before `Where`/`OrderBy`/`Skip`/`Take`.
- MUST paginate list endpoints: default page size 20, max 100 (clamp, don't reject).
- MUST avoid N+1: no queries inside loops; load related data via projection or one batched query (e.g. load all `Item`s on a bill with one `Where(x => ids.Contains(x.Id))`).
- MUST NOT enable or rely on lazy loading.
- SHOULD use `AsSplitQuery()` when including multiple collections.
- MUST use `ExecuteUpdateAsync` / `ExecuteDeleteAsync` only for set-based changes no aggregate rule governs; changes to items, bills, payments, and rates go through the aggregate (see `architecture.md`).
- MUST keep transactions short: one `SaveChangesAsync` per use case, no external I/O inside it.
- MUST use the concurrency token for contended updates (item status, bill balance); see `architecture.md`.
- SHOULD note in the summary when a new query filters or sorts on columns that likely lack an index. Do not create performance indexes without asking (unique and constraint indexes follow `migrations.md`).

## 3. HTTP Clients
- There are no outbound HTTP calls. Adding one is ASK FIRST; it then uses `IHttpClientFactory` with an explicit timeout.

## 4. Memory & Allocations
- MUST NOT buffer unbounded result sets in memory; reports paginate or stream.
- MUST NOT enumerate an `IEnumerable`/`IQueryable` more than once; materialize once if reused.
- MUST reuse `JsonSerializerOptions`; never create one per call.
- `ArrayPool`, `Span<T>`, pooling, source-generated serializers: only with profiling evidence.

## 5. Caching
- ASK FIRST before adding any cache. When proposing one, state what is cached, key format, TTL, invalidation trigger, and size bound.

## 6. DI Lifetimes
- MUST register `DbContext` and handlers as Scoped.
- MUST NOT inject Scoped services into Singletons.
- MUST make Singletons thread-safe; prefer immutable state.
- MUST NOT hold locks across `await`.

## 7. API
- MUST return Dtos with only the fields the client needs; never return EF entities.
- ASK FIRST: rate limiting, background jobs, queues.

## 8. Logging
- MUST use message templates: `logger.LogInformation("Bill {BillId} created", billId)`, never string interpolation.
- MUST NOT log per item inside loops at Information level or above.

## Completion Checklist
When a change touches data access or request handling, end your summary with **Performance notes**:
1. Queries added or changed, and any likely missing indexes.
2. N+1 or unbounded-loading risks (or "none").
3. Any ASK FIRST items you recommend, with justification.
