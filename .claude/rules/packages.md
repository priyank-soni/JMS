---
paths:
  - "**/*.csproj"
  - "**/*.props"
  - "**/*.targets"
  - "**/packages.lock.json"
  - "**/nuget.config"
  - "**/NuGet.Config"
  - "**/global.json"
---

# NuGet Package Management

## Scope & Approval
- Adding, upgrading, or replacing a package requires user approval, except the pre-approved stack below and the test stack in `testing.md`. This file defines how to propose and apply the change once approved.
- Removing an unused package and fixing a reported vulnerability are allowed without approval, but MUST be listed in your summary.
- Change only the packages the task requires. Never bump, consolidate, or "tidy" unrelated packages.
- Do not change `global.json`, `TargetFramework`, or `LangVersion` without approval, including to fix a build error.

## Pre-approved Stack
These may be added to the named project without asking. Still verify the package ID and latest stable version as §1 and §3 require.

| Package | Project |
|---|---|
| `Npgsql.EntityFrameworkCore.PostgreSQL` | Infrastructure |
| `Microsoft.EntityFrameworkCore` | Application (never a provider package there) |
| `Microsoft.EntityFrameworkCore.Design` (`PrivateAssets="all"`) | Api (startup project for migrations) |
| `FluentValidation`, `FluentValidation.DependencyInjectionExtensions` | Application |
| `Microsoft.AspNetCore.Identity.EntityFrameworkCore` | Infrastructure |

- `dotnet-ef` is a local tool in `.config/dotnet-tools.json` (`dotnet tool install dotnet-ef --local`), never global.

## 1. Before Proposing a Package
- First check the BCL, ASP.NET Core, and packages already referenced. Search `Directory.Packages.props` for anything that already covers the need.
- Verify the package ID, owner, and latest stable version on nuget.org or with `dotnet package search <name> --exact-match`. Never add a package or version from memory.
- Licensing watchlist (commercial from these versions; ask before adding or upgrading): MediatR v13+, AutoMapper commercial editions (July 2025 onward), FluentAssertions v8+.
- When proposing a package, state: what it solves, why built-in options don't, the version, its license, any notable transitive dependencies, and whether the version has known vulnerabilities.
- Prefer Microsoft-owned or widely adopted packages with a release in the last 12 months. Do not propose deprecated packages.
- Flag non-permissive licenses (GPL, AGPL, LGPL, SSPL, or "non-commercial") as a blocker for the user to decide.
- Do not propose a package that duplicates one already in use (e.g. a second mapping, validation, or HTTP resilience library).

## 2. Central Package Management (CPM)
- Versions live only in `Directory.Packages.props` as `<PackageVersion Include="X" Version="1.2.3" />`.
- `.csproj` files use `<PackageReference Include="X" />` with no `Version` attribute.
- `VersionOverride` and nested `Directory.Packages.props` files require user approval and a comment explaining why.
- Keep `PackageVersion` entries sorted alphabetically; remove the entry when no project references it anymore.
- To fix a vulnerable transitive dependency, add a `PackageVersion` pin (with `CentralPackageTransitivePinningEnabled`) rather than adding a direct reference to every project.
- If the repo does not use CPM yet, follow its existing convention and ask before migrating.
- Reference test packages (xUnit, NUnit, Moq, NSubstitute, etc.) only from test projects.
- Mark build-only packages (analyzers, source generators, SourceLink) with `PrivateAssets="all"`.

## 3. Versions
- Use exact stable versions. No floating (`*`, `1.*`) or version ranges.
- No preview, alpha, beta, or RC versions unless the user approves.
- `Microsoft.Extensions.*`, `Microsoft.AspNetCore.*`, and `Microsoft.EntityFrameworkCore.*` packages MUST share the same major version as the target framework (10.x) and stay aligned with each other.
- Major-version upgrades require approval: summarize breaking changes from the release notes and list the code you changed for them.

## 4. Sources & Security
- MUST NOT add, change, or remove package sources in `nuget.config`, or disable package source mapping. When the user approves a new feed, add a source mapping entry for it in the same change.
- MUST NOT disable or lower NuGet audit (`NuGetAudit`, `NuGetAuditLevel`, `NuGetAuditMode`) or suppress `NU1901`–`NU1904` warnings without approval.
- Never commit credentials or API keys in `nuget.config`.

## 5. Lock Files
- If the repo has `packages.lock.json`, regenerate it through restore after any dependency change (`dotnet restore --force-evaluate`). Never edit it by hand.
- Commit lock-file changes together with the `.props`/`.csproj` change that caused them.
- Do not introduce lock files to a repo that does not use them without asking.

## 6. Removing Packages
- Remove the `PackageReference`, the `PackageVersion` entry if now unused, and related DI registrations, configuration sections, and `using` directives.
- Confirm the package is not used by another project before removing its central version.

## Completion Checklist
After any package change, run and report results:
1. `dotnet restore`: no errors, no new `NU1xxx` warnings.
2. Build and tests as in the `workflow.md` workflow.
3. `dotnet list package --vulnerable --include-transitive`: no new vulnerabilities.

In your summary, list each package added, upgraded, or removed with old → new version and the reason.
