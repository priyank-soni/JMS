---
paths:
  - "tests/**/*.cs"
  - "tests/**/*.csproj"
---

# Testing

## Scope
- Applies to all test code under `tests/`. Reuse the fixtures and helpers the test projects already have.
- Approved test stack: may be added to test projects without further approval (versions still go through `packages.md`). Any other test package needs approval.
  - `xunit.v3.mtp-v2` (framework)
  - `NSubstitute` (mocking)
  - `Testcontainers.PostgreSql`
  - `Microsoft.AspNetCore.Mvc.Testing` (`WebApplicationFactory`)
  - `Microsoft.Extensions.TimeProvider.Testing` (`FakeTimeProvider`)
  - `NetArchTest.eNhancedEdition` (type-level architecture rules; not the unmaintained `NetArchTest.Rules`)
  - `Microsoft.Testing.Extensions.CodeCoverage` (coverage on Microsoft.Testing.Platform; `coverlet.collector` works only with VSTest)
- Assertions: use xUnit `Assert`. Never add FluentAssertions (v8+ is commercially licensed).
- Before writing tests, read an existing test in the same project and match its structure and helpers.
- Expected outcomes come from the other rule files: status codes and `errorCode` (`errors.md`), policies (`security.md`), contracts and pagination (`api-design.md`).

## 1. What to Test
- New or changed business rules → domain unit tests. Money and quantity arithmetic (pricing, rounding, taxes, balances; specifics in `project.md`) gets explicit cases at the rounding midpoints.
- New or changed validators → unit tests.
- New or changed handlers, queries, persistence, or transactions → handler integration tests. New or changed controllers, middleware, or exception handling → API integration tests.
- Bug fixes → a regression test that fails without the fix.
- Architecture tests (`tests/*.ArchitectureTests`) must pass. `LayerDependencyTests` enforces the layer direction in `architecture.md`; use NetArchTest for type-level rules (naming, sealing) only. When adding a project, add it to the layer rules. Never add a reference that breaks them, or loosen them, without asking.
- Cover the success path, each expected failure, and meaningful boundaries (zero or negative quantities, max page size). Do not write tests only to raise coverage.

## 2. Unit Tests
- No database, HTTP, filesystem, clock, or network. Use `FakeTimeProvider` for time.
- Do not mock domain entities, value objects, or the code under test. Never mock `IAppDbContext`, `DbSet`s, or database connections: handlers are covered by integration tests.
- For expected failures, assert on the `Result` and its `Error` (e.g. the error is `OrderErrors.AlreadyCancelled`), not on exceptions. Assert exceptions only for guard clauses and broken invariants.
- Domain tests call aggregate methods and assert the returned `Result` and the new state.

## 3. Integration Tests
### Setup (shared by all integration tests)
- Use a real PostgreSQL via Testcontainers. EF Core InMemory and SQLite do not count as database coverage.
- Start one container per test assembly with an xUnit v3 assembly fixture (`[assembly: AssemblyFixture(typeof(PostgresFixture))]`, the fixture implementing `IAsyncLifetime`), so test classes run in parallel against it. Never one container per test class.
- Build the schema by applying migrations at fixture start, never `EnsureCreated()`.
- Isolate data per test with unique IDs (new GUIDs, unique business numbers); never depend on an empty table. Tests must pass in any order and in parallel.
- Override services only in the test host via `ConfigureTestServices` (connection string, `FakeTimeProvider`). Never add test-only branches (`if (IsTesting)`) to production code.
- Tag integration tests with `[Trait("Category", "Integration")]` (MTP: `--filter-trait "Category=Integration"`).

### Handler Tests (`*.Application.IntegrationTests`)
- Resolve the handler from a DI scope of the test host and run it against the database container, without HTTP.
- Assert on the returned `Result` and the resulting database state.
- Concurrency: for each contended aggregate in `project.md`, two concurrent conflicting changes → one succeeds, one gets `ConcurrencyConflictException` (see `errors.md`).
- Idempotency: every row of the table in `api-design.md` §8. For simultaneous requests, assert 409 (not a specific `errorCode`) and then 200 on retry.

### API Tests (`*.Api.IntegrationTests`)
- Host the API with `WebApplicationFactory<Program>` and send real HTTP requests. Never call controller methods directly.
- Authenticate with a test authentication handler that signs in as a user with the role each test needs. Never disable authorization or the fallback policy in the test host.
- Per action:

  | Concern | Required test |
  |---|---|
  | Success | status, body shape, `Location` for 201 |
  | Validation | one 400 case with field-level `errors` from the validator |
  | Business errors | each one: status and `errorCode` |
  | Restricted actions | 403 when called by a user the policy rejects |
  | List actions | page size clamped at 100 |
  | Contended aggregates, idempotent `POST`s | 409 on concurrency; idempotent `POST`s also every row of `api-design.md` §8 |

- Covered once, centrally, not per action:
  - **Authorization coverage:** one test enumerates every controller action through `EndpointDataSource` and asserts each requires authorization, except the allow-listed login action. Unauthenticated access then needs no per-action 401 tests.
  - **No leaks:** one test of the global exception handler asserts a 500 body contains no stack trace, exception message, or SQL.
- Schema: a test applies all migrations to an empty database, and a test asserts `Database.HasPendingModelChanges()` is false so a forgotten migration fails the build (see `migrations.md`).

### Workflow Tests
- For each critical business flow, one test chains the endpoints a client would call (e.g. create order → take payment → cancel; the critical flows are in `project.md`) and checks the state after each step through the API. Keep these to a handful.

## 4. Naming & Structure
- Test names: `Method_Scenario_ExpectedBehavior`, e.g. `CreateOrder_WithValidRequest_ReturnsCreated`, `CancelOrder_WithoutPermission_ReturnsForbidden`, `CancelOrder_WhenAlreadyCancelled_ReturnsAlreadyCancelledError`.
- Test projects mirror the folder structure of the code under test.
- Arrange-Act-Assert, separated by blank lines. One behavior per test; multiple assertions are fine when they describe that one behavior.
- Use test data builders for complex objects. Keep shared fixtures for expensive setup (containers, `WebApplicationFactory`) only.

## 5. Determinism
- No `Thread.Sleep`, `Task.Delay`, or polling loops for synchronization.
- No dependency on the current time, culture, time zone, or machine; use `FakeTimeProvider` and invariant culture.
- Random data uses a fixed seed. No shared mutable static state between tests.
- No real secrets or real customer data in test code.

## 6. Running Tests
- Before finishing, run the unit and architecture tests, plus integration tests for the affected area (commands in `CLAUDE.md`); run the full suite when the change touches shared code, middleware, DI registration, or the database schema.
- Coverage target: 80% line coverage overall, measured with `dotnet test --coverage --coverage-output-format cobertura` when adding critical logic. The build does not enforce it; never add coverage exclusions, or lower a threshold once one is configured, without approval.
- If integration tests cannot run (e.g. Docker unavailable), say so explicitly; never report them as passed.
- Never delete, skip, or weaken an existing test to make a build pass. If an existing test is wrong, explain why and ask before changing it.
- When behavior changes on purpose, update the affected tests in the same change and list them in the summary.

## Completion Checklist
For any change that adds or modifies tests, report in your summary:
1. Tests added or changed, by type (unit / integration / architecture).
2. The exact test commands run and their results (passed / failed / not run, with reason).
3. Any scenarios deliberately left untested, and why.
