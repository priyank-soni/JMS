---
paths:
  - "tests/**/*.cs"
  - "tests/**/*.csproj"
---

# Testing

## Scope
- Applies to all test code under `tests/`. Reuse the fixtures and helpers the test projects already have.
- Approved test stack (may be added to test projects without further approval; versions still go through `packages.md`): **xUnit** (framework), **NSubstitute** (mocking), **Testcontainers** and its modules (database, cache, broker, identity provider), **NetArchTest.eNhancedEdition** (type-level architecture rules; not the unmaintained `NetArchTest.Rules`), **Microsoft.Testing.Extensions.CodeCoverage** (coverage on Microsoft.Testing.Platform; `coverlet.collector` works only with VSTest). Any other test package needs approval.
- Assertions: use xUnit `Assert`. Use FluentAssertions only once its license is approved and it is already referenced; never add it or upgrade it to v8+ (commercial license) yourself.
- Before writing tests, read an existing test in the same project and match its structure and helpers.
- Expected test outcomes come from the other rule files: status codes and `errorCode` (`errors.md`), auth results (`security.md`), contracts and pagination (`api-design.md`).

## 1. What to Test
- New or changed business rules → unit tests (domain, handlers, validators).
- New or changed queries, persistence, or transactions → handler integration tests. New or changed endpoints, middleware, or exception handling → API integration tests.
- Bug fixes → a regression test that fails without the fix.
- New or changed `BackgroundService`/consumer loops → tests that a failing iteration is logged and the loop continues, and that cancellation stops it cleanly (see `errors.md`).
- Architecture tests (`tests/{Solution}.ArchitectureTests`) must pass. `LayerDependencyTests` (no package) enforces layer direction; use NetArchTest for type-level rules (naming, sealing, inheritance) only. Dependency direction follows `architecture.md`: Domain → nothing (no EF Core, ASP.NET Core, or MediatR); Application → Domain (no ASP.NET Core or EF Core provider packages); Infrastructure → Application, Domain; Api → Application, plus Infrastructure in the composition root only. When adding a project, add it to the layer rules. Never add a reference that breaks this, or loosen the rules, without asking.
- Cover the success path, each expected failure, and meaningful boundaries (empty, max page size, limits). Do not write tests only to raise coverage.

## 2. Unit Tests
- No database, HTTP, filesystem, clock, or network. Use `FakeTimeProvider` for time and in-memory fakes for I/O boundaries.
- Do not mock domain entities, value objects, or the code under test. Mock or fake only external boundaries (repositories, HTTP clients, message buses). Never mock `DbSet`s or database connections: handlers that query the database (`IAppDbContext`, Dapper) are covered by integration tests.
- Use NSubstitute for mocks, but prefer simple hand-written fakes when they're clearer. Verify interactions only for meaningful side effects (email sent, message published), never every internal call.
- For expected failures, assert on the `Result` and its `Error` (e.g. the error is `OrderErrors.AlreadyShipped`), not on exceptions. Assert exceptions only for guard clauses and broken invariants.
- Domain tests call aggregate methods and assert the returned `Result`, the new state, and the domain events raised.

## 3. Integration Tests
### Setup (shared by all integration tests)
- Use a real database engine via Testcontainers, same provider as production. EF Core InMemory and SQLite do not count as database coverage.
- Start one container per test collection (`ICollectionFixture` + `IAsyncLifetime`) and reuse it; never one per test class.
- Build the schema by applying migrations at fixture start, never `EnsureCreated()` (it skips migrations).
- Isolate data per test (unique IDs, transaction rollback, or a reset tool such as Respawn). Tests must pass in any order and in parallel.
- Override services only in the test host via `ConfigureTestServices`: connection strings, `FakeTimeProvider`, fake external clients. Never add test-only branches (`if (IsTesting)`) to production code.
- Replace external HTTP services with controlled fakes (e.g. a stub `HttpMessageHandler`); never call real external services. Use a Testcontainers module for a cache, broker, or identity provider only when the test depends on its real behavior.
- Disable scheduled jobs and outbox processors in the test host; tests that need them trigger the processor directly instead of waiting or polling.
- Integration tests live in their own projects (`*.IntegrationTests`), so they can run separately. Also tag them with the category trait (`[Trait("Category", "Integration")]`) for filtering (MTP: `--filter-trait "Category=Integration"`).

### Handler Tests (`{Solution}.Application.IntegrationTests`)
- For use cases with non-trivial data access (Dapper or EF queries, transactions, concurrency, constraints), resolve the handler from a DI scope of the test host and run it against the database container, without HTTP.
- Assert on the returned `Result` and the resulting database state.
- Concurrency-sensitive operations: test concurrent updates (expect `ConcurrencyConflictException`, see `errors.md`) and idempotent retries.

### API Tests (`{Solution}.Api.IntegrationTests`)
- Host the API with `WebApplicationFactory<Program>`; send real HTTP requests through the full pipeline. Never call endpoint methods directly.
- Authenticate with the project's test authentication handler, creating users with specific permissions per test. Never disable authorization, the fallback policy, or antiforgery in the test host (see `security.md`).
- For each new or changed endpoint, cover:
  - success: status code, response body shape, `Location` header for 201
  - validation failure: 400 with field-level `errors`
  - auth: 401 unauthenticated, 403 missing permission, 404 for another user's or tenant's resource
  - business errors: status code and `errorCode` in `ProblemDetails`
  - pagination/filtering/sorting where the endpoint supports them, including max page size clamping
  - concurrency where relevant: 409, or 412 with `If-Match`
- Every error-response assertion also checks that no stack trace, exception message, or SQL appears in the body.
- For new or changed external calls, test the timeout and error-response paths: expect 502/503/504 and no downstream body in the response.
- Schema changes: a test applies all migrations to an empty database container and succeeds; backfills are tested against existing data, and a test asserts `Database.HasPendingModelChanges()` is false so a forgotten migration fails the build (see `migrations.md`).
- API contract: a snapshot test fetches the OpenAPI document (`/openapi/v1.json`) and compares it to the committed approved copy. When it fails, update the approved copy only if the change is intended, and state whether it is breaking (see `api-design.md`).

### Functional (Workflow) Tests
- API integration tests are also called functional tests; `{Solution}.Api.FunctionalTests` is an accepted project name, tagged `Category=Integration` like the rest.
- For each critical business flow, one test chains the endpoints a client would call (e.g. create → reserve → confirm → cancel) and checks the state after each step. Keep these to a handful of critical flows.
- Arrange and assert through the public API (`POST` to set up, `GET` to verify), not by writing to or reading from the `DbContext`. Reference data seeded by migrations is fine.
- If the identity provider runs in a container, at least one test obtains a real token from it and calls a protected endpoint, to cover the JWT validation settings in `security.md`. All other tests use the test authentication handler.
- When a flow triggers background work (outbox, domain events, emails), run the processor directly, then assert the outcome through the API or the fake sender.

## 4. Naming & Structure
- Test names: `Method_Scenario_ExpectedBehavior`, e.g. `CreateOrder_WithValidRequest_ReturnsCreated`, `GetOrder_ForAnotherUsersOrder_ReturnsNotFound`, `ShipOrder_WhenAlreadyShipped_ReturnsAlreadyShippedError`.
- Test projects: `{Project}.UnitTests`, `{Solution}.Application.IntegrationTests` (handlers + database), `{Solution}.Api.IntegrationTests` or `.Api.FunctionalTests` (HTTP), `{Solution}.ArchitectureTests`, mirroring the folder structure of the code under test.
- Arrange-Act-Assert, separated by blank lines. One behavior per test; multiple assertions are fine when they describe that one behavior.
- Use test data builders for complex objects. Keep shared fixtures for expensive setup (containers, `WebApplicationFactory`) only.

## 5. Determinism
- No `Thread.Sleep`, `Task.Delay`, or polling loops for synchronization; await the operation or use explicit signals.
- No dependency on the current time, culture, time zone, or machine; use `FakeTimeProvider` and invariant culture.
- Random data (e.g. Bogus) uses a fixed seed.
- No shared mutable static state between tests.
- No real secrets, production IDs, or production data in test code.

## 6. Running Tests
- CI runs unit, integration, and architecture tests on every pull request. Before finishing, run the unit and architecture tests, plus integration tests for the affected area (commands in `CLAUDE.md`); run the full suite when the change touches shared code, middleware, DI registration, or the database schema.
- Coverage target: 80% line coverage overall, higher for domain rules, authorization, money calculations, and concurrency-sensitive code. Never lower thresholds or add coverage exclusions without approval. Measure with `dotnet test --coverage --coverage-output-format cobertura` (Microsoft.Testing.Platform) when adding critical logic.
- If integration tests cannot run (e.g. Docker unavailable), say so explicitly; never report them as passed.
- Never delete, skip, or weaken an existing test (loosened assertions, `Skip`, broadened exception types) to make a build pass. If an existing test is wrong, explain why and ask before changing it.
- When behavior changes on purpose, update the affected tests in the same change and list them in the summary.
- Any skipped test needs a reason and a ticket reference in the `Skip` message.

## Completion Checklist
For any change that adds or modifies tests, report in your summary:
1. Tests added or changed, by type (unit / integration / architecture).
2. The exact test commands run and their results (passed / failed / not run, with reason).
3. Any scenarios deliberately left untested, and why.
