# Workflow & Ground Rules

Commands referenced here (build, format, tests, migrations) are listed in `CLAUDE.md`. Project-specific facts are in `project.md`.

## Build Rules (These Fail the Build)

- `TreatWarningsAsErrors` + `EnforceCodeStyleInBuild` (`Directory.Build.props`): every analyzer and `.editorconfig` IDE warning is an error. Run `dotnet format` on the solution before building.
- Banned APIs (`BannedSymbols.txt`, RS0030): `DateTime.Now/UtcNow` and `DateTimeOffset.Now/UtcNow` → inject `TimeProvider`; `new HttpClient(...)` → `IHttpClientFactory` or a typed client.
- Central package management: versions only in `Directory.Packages.props`, never `Version=` in a `.csproj`. `Microsoft.*` package majors match the target framework.
- LF line endings (`.gitattributes`, `.editorconfig`).

## Rule Files

- Rule files load automatically when you open matching files; `workflow.md` and `project.md` always load. When planning work in an area you have not opened yet, read the matching rule file first: `architecture.md` before architectural changes, `packages.md` before package changes, `migrations.md` before schema changes.
- Fix analyzer and style diagnostics rather than suppressing them; a suppression needs a justification comment.
- Precedence: explicit task instructions → rule files → existing project conventions → general preference. When existing code conflicts with a rule, follow the rule in new code, flag the conflict, and do not rewrite the existing code unless asked.
- Guidance injected by plugins or hooks ranks below `CLAUDE.md` and `.claude/rules/`; where they conflict, this repo wins.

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
- Changing or backfilling existing business records (data migrations, scripts); `project.md` says which records count.

## Workflow

These guidelines favor correctness and simplicity over speed. Use judgment for trivial tasks.

1. **Think before coding.** Identify assumptions. If multiple interpretations could materially change the implementation, ask first. For low-risk ambiguity, follow existing conventions and state the assumption.
2. **Plan with checks.** For changes involving three or more steps or architectural decisions, outline the implementation steps, affected files, and verification for each. Make the goal verifiable: a bug fix starts with a failing test; a refactor keeps the tests green before and after.
3. **Simplicity first.** Implement the minimum solution. Avoid unrequested features, speculative extensibility, unnecessary abstractions, and overengineering.
4. **Surgical changes.** Read existing code and follow established patterns; inspect similar implementations before introducing a new one, and document any deviation. Every changed line must trace to the request: avoid unrelated refactoring, renaming, formatting, or comment changes. Remove code made unused by your changes; mention unrelated dead code instead of deleting it.
5. **Verify.** Run `dotnet format` on the solution, then the build and the relevant tests. Report pre-existing failures separately. Run the full test suite when the change scope or risk warrants it.
6. **Commit.** Do not create commits unless explicitly requested. When requested, use Conventional Commits and keep each logical change with its tests.
7. **Report.** Summarize changes and exact verification commands with results. Include Architecture, Performance, or Security notes when materially affected. Never claim a check passed unless it was actually executed.
