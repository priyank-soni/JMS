---
paths:
  - "**/*.cs"
---

# C# Coding Standards

`.editorconfig` and the analyzers own formatting and style (namespaces, accessibility modifiers, `var`, `readonly`, primary constructors, nullable warnings); the build fails on them. This file holds only what they don't enforce. Each other topic has one owner file (`errors.md`, `performance.md`, `security.md`, `api-design.md`, `architecture.md`, `migrations.md`, `packages.md`, `testing.md`).

## Types
- Classes are `sealed` unless designed for inheritance; types are `internal` unless used outside the assembly. One top-level type per file.
- `record` for Dtos and value objects; `required`/`init` for mandatory properties of Dtos and response contracts. Request contracts follow `api-design.md` §4. Entities use factory methods and private setters (`architecture.md` §2).
- Primary-constructor parameters are used directly, never copied into `_fields`.
- No interface with a single implementation unless it is a boundary for infrastructure or external I/O. Never add an `IClock`; use `TimeProvider`.
- `!` (null-forgiving) only with a comment explaining why the value cannot be null.
- `ValueTask` only on profiled hot paths; otherwise `Task`.

## Time
- Stored instants are UTC `DateTimeOffset` from `timeProvider.GetUtcNow()`. Never `GetLocalNow()`: Npgsql rejects non-zero offsets for `timestamptz`.
- A business day is a `DateOnly` from the Domain calendar helper named in `project.md` §3. Handlers pass `timeProvider.GetUtcNow()` in; Domain never reads a clock.
- Filter by a business day through its UTC range; never call `.Date` on a stored timestamp.
- The runtime image needs time-zone data (`tzdata`); chiseled and Alpine images lack it, so check before changing the base image.

## Money & Rounding
- Money, weights, rates, and quantities are `decimal`, never `double`/`float`. Precision is in `project.md` §4.
- Rounding happens only in Domain, always with `MidpointRounding.AwayFromZero` (never the default banker's rounding). What rounds, to how many places, and in what order is in `project.md` §4. Tax rates are never hard-coded.

## Values
- No magic strings or numbers: constants, enums, or `IOptions<T>`.
- Explicit `StringComparison` on string comparisons; invariant culture for machine-readable formatting.
- Return empty collections, never `null`. Expose read-only contracts as `IReadOnlyList<T>`/`IReadOnlyCollection<T>`, never mutable internal collections.

## Suppressions
- Never suppress a warning (`#pragma`, `[SuppressMessage]`, `.editorconfig` severity) without a justification comment and a mention in your summary.
