<!--
  Maintainers: HTML comments are stripped before Claude reads this file, so notes here cost no context.
  Topic rules live in .claude/rules/ and load by path.
  Workflow items 1-4 adapt the Karpathy-inspired guidelines (github.com/forrestchang/andrej-karpathy-skills, MIT).
-->

# JMS: Jewellery Management System

Web app for a single jewellery shop in India (INR, 2–5 users): item-level gold and silver inventory, daily metal rates, billing, payments and advances, returns, and reports. Deliberately simple: no ERP or accounting.

## Stack

- .NET SDK 10.0.403 pinned in `global.json` (`latestPatch`), targeting `net10.0`. Never change the SDK or target framework without asking.
- ASP.NET Core controllers (`[ApiController]`), not Minimal APIs. Built-in OpenAPI (Development only), PostgreSQL via EF Core (Npgsql).
- Clean Architecture with vertical slices in Application; `Result<T>` / `Error` for expected failures; FluentValidation.
- Authentication: ASP.NET Core Identity with a session cookie.
- Tests: xUnit v3 on Microsoft.Testing.Platform (`xunit.v3.mtp-v2`), NSubstitute, Testcontainers (Docker required), architecture tests.

## Build Rules (These Fail the Build)

- `TreatWarningsAsErrors` + `EnforceCodeStyleInBuild` (`Directory.Build.props`): every analyzer and `.editorconfig` IDE warning is an error. Run `dotnet format JMS.slnx` before building.
- Banned APIs (`BannedSymbols.txt`, RS0030): `DateTime.Now/UtcNow` and `DateTimeOffset.Now/UtcNow` → inject `TimeProvider`; `new HttpClient(...)` → `IHttpClientFactory` or a typed client.
- Central package management: versions only in `Directory.Packages.props`, never `Version=` in a `.csproj`. `Microsoft.*` package majors match `net10.0`.
- LF line endings (`.gitattributes`, `.editorconfig`).

## Layout

```text
src/
  JMS.Domain/          no dependencies: entities, value objects, errors
  JMS.Application/     → Domain: Features/{Feature}/{UseCase}/
  JMS.Infrastructure/  → Application: EF Core, migrations
  JMS.Api/             → Application + Infrastructure: API host, Controllers/, contracts, Dockerfile

tests/
  JMS.Domain.UnitTests/
  JMS.Application.UnitTests/
  JMS.Application.IntegrationTests/   (Docker)
  JMS.Api.IntegrationTests/           (Docker)
  JMS.ArchitectureTests/              layer dependency rules

docs/
  adr/                 architecture decision records
```

## Commands

Tests run on Microsoft.Testing.Platform: use the MTP arguments below. VSTest-style `--filter "..."` does not work.

- Build: `dotnet build JMS.slnx`
- Fix style: `dotnet format JMS.slnx` · check only: `dotnet format JMS.slnx --verify-no-changes`
- Fast tests (no Docker): `dotnet test --project tests/JMS.Domain.UnitTests && dotnet test --project tests/JMS.Application.UnitTests && dotnet test --project tests/JMS.ArchitectureTests`
- Integration tests (Docker running): `dotnet test --project tests/JMS.Application.IntegrationTests && dotnet test --project tests/JMS.Api.IntegrationTests`
- All tests: `dotnet test --solution JMS.slnx`
- One method or class: add `--filter-method "*SomeTestName"` or `--filter-class "*.SomeClass"` to a `--project` command
- Run the API locally: `dotnet run --project src/JMS.Api`
- Run the API in Docker: `docker compose up --build` (API on `:8080`; needs `.env`, copied from `.env.example`)
- Restore local tools (`dotnet-ef`): `dotnet tool restore`
- Add a migration: `dotnet ef migrations add <Name> --project src/JMS.Infrastructure --startup-project src/JMS.Api`
- Apply local migrations (ask the user first): `dotnet ef database update --project src/JMS.Infrastructure --startup-project src/JMS.Api`
- Check vulnerable packages: `dotnet list package --vulnerable --include-transitive`

## Rules

Detailed engineering standards live in `.claude/rules/`.

| File | Covers |
|---|---|
| `architecture.md` | Layers, dependency direction, feature organization |
| `csharp.md` | C# conventions, naming, collections, resource management |
| `errors.md` | Result/Error, exceptions, validation, ProblemDetails |
| `security.md` | Authentication, authorization, secrets, logging |
| `performance.md` | Async, EF Core, caching, DI lifetimes |
| `api-design.md` | Routes, status codes, contracts, versioning, OpenAPI |
| `testing.md` | Unit, integration, API and workflow tests |
| `packages.md` | NuGet, central package management, versions |
| `migrations.md` | EF Core migrations, schema safety, model configuration |
- Rule files load automatically when you open matching files. When planning work in an area you have not opened yet, read the matching rule file first: `architecture.md` before architectural changes, `packages.md` before package changes, `migrations.md` before schema changes.
- Fix analyzer and style diagnostics rather than suppressing them; a suppression needs a justification comment.
- Precedence: explicit task instructions → rule files → existing project conventions → general preference. When existing code conflicts with a rule, follow the rule in new code, flag the conflict, and do not rewrite the existing code unless asked.
- Guidance injected by plugins or hooks ranks below this file and `.claude/rules/`; where they conflict, this repo wins.

## Adding a Use Case

1. **Domain:** Add an intention-revealing method to the aggregate root. Enforce business invariants there. Define domain errors in `{Aggregate}Errors`.
2. **Application:** Add the use case under `Features/{Feature}/{UseCase}/`. Include commands or queries, handlers, and validators where needed.
3. **Handler:** Validate the command or query first. Commands then load the aggregates, invoke domain behavior, and persist changes with one `SaveChangesAsync`. Queries project directly to DTOs.
4. **API:** Add a controller action that maps the request to a command or query, successful results to responses, and failures to `ProblemDetails`.
5. **Tests:** Cover domain rules, application behavior, persistence where relevant, and API contracts.

## Ask First

Stop and ask before:

- Adding or upgrading packages, except the pre-approved stack in `packages.md` and the test stack in `testing.md`.
- Adding projects, layers, modules, architectural patterns, or external integrations (these need an ADR draft; see `architecture.md` §8).
- Breaking API contracts or changing database schemas beyond the task.
- Weakening security controls, tests, analyzer rules, or coverage thresholds.
- Introducing new infrastructure such as caching, queues, or rate limiting.
- Any business rule not defined in existing code, or a change to one that is.
- Changing or backfilling existing financial or inventory records (data migrations, scripts).

## Workflow

These guidelines favor correctness and simplicity over speed. Use judgment for trivial tasks.

1. **Think before coding.** Identify assumptions. If multiple interpretations could materially change the implementation, ask first. For low-risk ambiguity, follow existing conventions and state the assumption.
2. **Plan with checks.** For changes involving three or more steps or architectural decisions, outline the implementation steps, affected files, and verification for each. Make the goal verifiable: a bug fix starts with a failing test; a refactor keeps the tests green before and after.
3. **Simplicity first.** Implement the minimum solution. Avoid unrequested features, speculative extensibility, unnecessary abstractions, and overengineering.
4. **Surgical changes.** Read existing code and follow established patterns; inspect similar implementations before introducing a new one, and document any deviation. Every changed line must trace to the request: avoid unrelated refactoring, renaming, formatting, or comment changes. Remove code made unused by your changes; mention unrelated dead code instead of deleting it.
5. **Verify.** Run `dotnet format JMS.slnx`, then the build and the relevant tests. Report pre-existing failures separately. Run the full test suite when the change scope or risk warrants it.
6. **Commit.** Do not create commits unless explicitly requested. When requested, use Conventional Commits and keep each logical change with its tests.
7. **Report.** Summarize changes and exact verification commands with results. Include Architecture, Performance, or Security notes when materially affected. Never claim a check passed unless it was actually executed.

## Project Notes

- PostgreSQL runs on the host, not in a container. The Dockerized API reaches it at `host.docker.internal:5432`; `docker-compose.yml` builds `ConnectionStrings__Default` from `.env` (`POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`). `.env` is not readable by Claude; use `.env.example` for variable names.
- `src/JMS.Api/Dockerfile` builds from the repo root and copies `Directory.*.props`, `global.json`, `.editorconfig`, and `BannedSymbols.txt` so container builds run the same analyzers. When adding a `src/` project the API depends on, or a new root build file, add its COPY line to the Dockerfile before `dotnet restore`.
