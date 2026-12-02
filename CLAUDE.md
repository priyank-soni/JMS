<!--
  Maintainers: HTML comments are stripped before Claude reads this file, so notes here cost no context.
  Topic rules live in .claude/rules/ and load by path.
  Workflow items 1-4 in .claude/rules/workflow.md adapt the Karpathy-inspired guidelines (github.com/forrestchang/andrej-karpathy-skills, MIT).
-->

# JMS: Jewellery Management System

Web app for a single jewellery shop in India (INR, 2–5 users): item-level gold and silver inventory, daily metal rates, billing, payments and advances, returns, and reports. Deliberately simple: no ERP or accounting.

## Stack

- .NET SDK 10.0.403 pinned in `global.json` (`latestPatch`), targeting `net10.0`. Never change the SDK or target framework without asking.
- ASP.NET Core controllers (`[ApiController]`), not Minimal APIs. Built-in OpenAPI (Development only), PostgreSQL via EF Core (Npgsql).
- Clean Architecture with vertical slices in Application; `Result<T>` / `Error` for expected failures; FluentValidation.
- Authentication: ASP.NET Core Identity with a session cookie.
- Tests: xUnit v3 on Microsoft.Testing.Platform (`xunit.v3.mtp-v2`), NSubstitute, Testcontainers (Docker required), architecture tests.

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
  adr/                 architecture decision records (created with the first ADR)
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
| `workflow.md` | Build rules, adding a use case, Ask First, workflow |
| `project.md` | Scale, domain terms, money and time, roles, concurrency, personal data |
| `architecture.md` | Layers, dependency direction, feature organization |
| `csharp.md` | C# conventions, naming, collections, resource management |
| `errors.md` | Result/Error, exceptions, validation, ProblemDetails |
| `security.md` | Authentication, authorization, secrets, logging |
| `performance.md` | Async, EF Core, caching, DI lifetimes |
| `api-design.md` | Routes, status codes, contracts, versioning, OpenAPI |
| `testing.md` | Unit, integration, API and workflow tests |
| `packages.md` | NuGet, central package management, versions |
| `migrations.md` | EF Core migrations, schema safety, model configuration |

- `workflow.md` (build rules, Ask First, workflow) and `project.md` (this project's facts and decisions) always load; the other files are generic and load by path.

## Project Notes

- PostgreSQL runs on the host, not in a container. The Dockerized API reaches it at `host.docker.internal:5432`; `docker-compose.yml` builds `ConnectionStrings__Default` from `.env` (`POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`). `.env` is not readable by Claude; use `.env.example` for variable names.
- `src/JMS.Api/Dockerfile` builds from the repo root and copies `Directory.*.props`, `global.json`, `.editorconfig`, and `BannedSymbols.txt` so container builds run the same analyzers. When adding a `src/` project the API depends on, or a new root build file, add its COPY line to the Dockerfile before `dotnet restore`.
