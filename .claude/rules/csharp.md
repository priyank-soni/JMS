---
paths:
  - "**/*.cs"
---

# C# Coding Standards

## Scope & Precedence
- Applies to all new and modified C# code, including tests (tests may use longer descriptive method names).
- `.editorconfig` and configured analyzers are the source of truth for formatting and style. When this file and them disagree, they win.
- Match the conventions of the surrounding code where they don't conflict with these rules (precedence and surgical-change rules are in `CLAUDE.md`).
- Related rules: `performance.md`, `errors.md`, `security.md`, `packages.md`, `api-design.md`, `testing.md`, `architecture.md`, `migrations.md`. Each topic has one owner file; follow it there.
- Do not add NuGet packages without asking (except the pre-approved stack in `packages.md` and the test stack in `testing.md`); prefer the BCL and packages already referenced. Before any package change (including `dotnet add package`), read and follow `.claude/rules/packages.md`.
- Do not change public API signatures, DTO shapes, or database schema beyond what the task requires; flag any breaking change in your summary (see `api-design.md` for what counts as breaking).

## 1. Naming
- PascalCase: types, methods, properties, events, constants, public members. camelCase: locals and parameters.
- Private fields: `_camelCase`; `static readonly` fields: PascalCase. Interfaces: `I` prefix. Type parameters: `T` prefix. Async methods: `Async` suffix (except test methods).
- Always write accessibility modifiers (except on interface members).
- Use domain names over technical ones (`OverdueInvoice`, not `InvoiceData2`). No abbreviations except well-known ones (`Id`, `Dto`, `Http`).

## 2. Language Features (C# 14 / .NET 10)
- Nullable reference types are enabled; new code MUST compile with no nullable warnings.
- `!` (null-forgiving) only with a comment explaining why the value cannot be null.
- Use `record` for DTOs and value objects; `required` / `init` for mandatory properties of Dtos and response contracts (request contracts follow `api-design.md` §4). Entities use factory methods and private setters instead (see `architecture.md`).
- Use primary constructors for DI services; use the parameters directly, do not copy them into `_fields`.
- Prefer switch expressions and pattern matching over `if`/`else` chains on type or value.
- Use collection expressions (`[]`, `[..items]`) for initialization.
- `var` only when the type is apparent from `new` or a cast; built-in types (`int`, `string`, `bool`, …) and everything else use explicit types.
- Mark fields assigned only in the constructor as `readonly`.
- Return `Task`/`Task<T>`; use `ValueTask` only on profiled hot paths that usually complete synchronously.
- No `dynamic`, no `#region`. Prefer plain, readable syntax over terse or clever constructs.

## 3. Types & Design
- Classes are `sealed` unless designed for inheritance. Types are `internal` unless used outside the assembly.
- One top-level type per file; file name matches type name; namespace matches folder path.
- No nested types except private helpers; no `partial` classes except for source generators.
- Prefer composition over inheritance. No base classes for shared helpers.
- Do not create an interface with a single implementation unless it is a DI/test boundary for infrastructure or external I/O (see `architecture.md`). Use `TimeProvider` for time; never add an `IClock`.
- No new abstraction layers, generic repositories, or patterns the project does not already use.
- Keep Domain and Application free of concrete infrastructure types (concrete `DbContext`, `HttpContext`, `HttpClient`); use the abstractions in `architecture.md`.

## 4. Values & Validation
- No magic strings or numbers: use constants, enums, or `IOptions<T>` for configuration.
- Use strongly typed IDs or value objects only where the project already does.
- Guard public method arguments with `ArgumentNullException.ThrowIfNull`, `ArgumentException.ThrowIfNullOrWhiteSpace`, `ArgumentOutOfRangeException.ThrowIfNegative`. API request validation follows `errors.md`.
- Time comes from an injected `TimeProvider` (the banned-API analyzer enforces it):
  - Stored instants are UTC `DateTimeOffset` from `timeProvider.GetUtcNow()`. Never `GetLocalNow()`: Npgsql rejects non-zero offsets for `timestamptz`.
  - A shop day is a `DateOnly` in `Asia/Kolkata`, computed by one Domain helper (e.g. `ShopCalendar.Today(DateTimeOffset utcNow)` using `TimeZoneInfo.FindSystemTimeZoneById("Asia/Kolkata")`). Handlers pass `timeProvider.GetUtcNow()` in; Domain never reads a clock.
  - Filtering by a shop day converts it to a UTC range (00:00–24:00 IST); never call `.Date` on a stored timestamp.
  - The runtime image needs time-zone data (`tzdata`); chiseled and Alpine images lack it, so check before changing the base image.
- Numeric values are `decimal`, never `double`/`float`. This table owns their precision (`migrations.md` maps it, `api-design.md` exposes it):

  | Value | Precision |
  |---|---|
  | Amount (INR) | (18, 2) |
  | Weight (grams) | (10, 3) |
  | Metal rate (INR per gram) | (18, 2) |
  | Purity (fineness, e.g. 0.916) | (4, 3) |

- Rounding happens only in Domain, never in handlers, controllers, or contracts, and always with `MidpointRounding.AwayFromZero` (never the default banker's rounding):
  - INR amounts round to 2 decimals. Weights and purity are never rounded beyond their 3 stored decimals.
  - Each bill line rounds once, after computing its amount; the sum of the rounded lines is the taxable value.
  - CGST and SGST are computed and rounded separately; IGST is one line. GST rates are not hard-coded; where they come from, whether a bill stores the rate it used, and when IGST applies are decided when billing is designed (ask first).
  - The total payable rounds to the nearest rupee; the difference is stored and shown as a "Round off" line so the bill adds up exactly.
  - These GST conventions await confirmation by the shop's CA before billing goes live; flag any change to them.
- Use explicit `StringComparison` for string comparisons; use invariant culture for machine-readable formatting.

## 5. Control Flow & Methods
- Use guard clauses and early returns; maximum two levels of nesting.
- Keep methods doing one thing; extract a method when a block needs a comment to explain what it does.
- Prefer readable loops over multi-stage LINQ chains when the LINQ needs mental unpacking.

## 6. Error Handling
- Follow `errors.md` for all exception handling, validation, and API error responses.

## 7. Collections
- Return and accept `IReadOnlyList<T>` / `IReadOnlyCollection<T>` for read-only contracts; never expose mutable internal collections.
- Use `HashSet<T>` for membership checks and `Dictionary<TKey, TValue>` for lookups instead of repeated `List` scans.
- Use `TryGetValue` instead of `ContainsKey` followed by the indexer.
- For existence checks use the `Count`/`Length` property on materialized collections, and `Any()` (never `Count() > 0`) on `IEnumerable<T>`/`IQueryable<T>`.
- Use `SingleOrDefault` when at most one match is valid, `FirstOrDefault` when any match will do.
- Call `ToList()`/`ToArray()` only when the result is reused, mutated, or must be materialized before a scope ends.
- Return empty collections, never `null`.

## 8. Resource Management
- Dispose every `IDisposable`/`IAsyncDisposable` you create (including `DbContext` from `IDbContextFactory` and manually created scopes), with `using` or `await using` declarations.
- Never dispose objects injected by the DI container; the container owns them.
- Implement `IDisposable`/`IAsyncDisposable` only on types that own disposable resources; no finalizers unless wrapping unmanaged handles directly.

## 9. Comments
- Comments explain WHY (constraints, workarounds, business rules), never WHAT.
- No commented-out code, no TODOs without a ticket reference.
- XML doc comments only on public APIs of shared libraries.

## Before Finishing
- Build, test, and run the format check as in the `CLAUDE.md` workflow. Before adding or changing tests, open an existing test in the target test project so `testing.md` loads.
- Never suppress a warning (`#pragma`, `[SuppressMessage]`, `.editorconfig` severity changes) without a justification comment and mentioning it in your summary.
