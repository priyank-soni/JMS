---
paths:
  - "src/*.Application/**/*.cs"
  - "src/*.Infrastructure/**/*.cs"
  - "src/*.Api/**/*.cs"
---

# Performance Standards

Production code only; tests and migrations are exempt. Scale is in `project.md` §1: correctness, then simplicity, then speed. No optimization without a measured need.

## EF Core
- Read paths project to Dtos with `.Select()`; entities loaded but not modified use `.AsNoTracking()`.
- Filter, sort, and paginate in the query, never after `ToList()`/`AsEnumerable()`. List endpoints paginate with the page sizes in `project.md` §1 (clamp, don't reject).
- No queries inside loops: load related data via projection or one `Where(x => ids.Contains(x.Id))`. No lazy loading. Never run parallel queries on one `DbContext`.
- `ExecuteUpdateAsync`/`ExecuteDeleteAsync` only for set-based changes no aggregate rule governs; aggregate changes go through the root (`architecture.md`).
- One `SaveChangesAsync` per use case, no external I/O inside it. Contended updates use the concurrency tokens in `architecture.md` §6.
- Note in your summary when a new query filters or sorts on a column that likely lacks an index. Performance indexes are Ask First (constraint indexes follow `migrations.md`).

## Request Code
- Pass `CancellationToken` through every async call. No `Task.Run`, `async void`, or fire-and-forget.
- Never buffer unbounded result sets; reports paginate or stream.
- `DbContext` and handlers are Scoped; never inject Scoped services into Singletons.
- Reuse `JsonSerializerOptions`; never create one per call.
- Logging uses message templates, never interpolation, and never logs per item in a loop at Information or above.

## Ask First
- Any cache (state what is cached, key, TTL, invalidation, size bound), outbound HTTP calls (then `IHttpClientFactory` with an explicit timeout), rate limiting, background jobs, queues.
