---
paths:
  - "src/**/*.cs"
  - "src/**/*.csproj"
  - "*.slnx"
---

# Architecture (Clean Architecture)

## Scope & Precedence
- Clean Architecture is mandatory. Follow the existing structure and conventions; do not bypass a boundary to simplify an implementation.
- JMS deliberately has no mediator, no repositories, no domain or integration events, no outbox, and no modules. Adding any of them is an Ask First item (§8).
- Related owners: `errors.md` (Result/Error, validation), `security.md` (authorization), `performance.md` (DI lifetimes, EF Core), `api-design.md` (controllers, contracts), `testing.md` (architecture tests).

## 1. Layers & Dependencies

| Project | May reference | Owns |
|---|---|---|
| `JMS.Domain` | nothing (no EF Core, ASP.NET Core, DI, configuration) | entities, value objects, aggregates, domain services, `Result`/`Error` and domain errors |
| `JMS.Application` | `JMS.Domain`, plus the `Microsoft.EntityFrameworkCore` package (never a provider such as Npgsql) | use cases (commands/queries + handlers), validators, Dtos, `IAppDbContext` (one `DbSet<T>` per aggregate root, plus `SaveChangesAsync`) and other infrastructure abstractions |
| `JMS.Infrastructure` | `JMS.Application`, `JMS.Domain` | EF Core `DbContext` (also the Identity store, see `security.md`), configurations, migrations |
| `JMS.Api` | `JMS.Application`; `JMS.Infrastructure` only in the composition root | controllers, request/response contracts, `ToProblem()` mapping, middleware, authentication and authorization setup, OpenAPI |

- No circular references, and no shared/common project used to bypass these rules.
- Enforced by `LayerDependencyTests` (see `testing.md`), including: no EF Core in Domain, no Npgsql in Domain or Application. A new project needs a defined layer and an entry in those tests.

## 2. Domain
- Use the shop's language for types, methods, API resources, and tests (`Item`, `Bill`, `MetalRate`, `Customer`, `Advance`, `Return`, `Purity`, making charges). Ask when a term is unclear or used inconsistently.
- Entities are created through static factory methods (`Item.Create(...)`, returning `Result<T>` when creation can fail); constructors are private. No public setters: state changes go through intention-revealing methods (`item.Sell(...)`, not `item.Status = ...`). Expected business failures return `Result` with a domain error (see `errors.md`); throw only for programming errors.
- If a handler checks an entity's state to decide whether an operation is allowed, that rule belongs in the entity.
- An aggregate is one consistency boundary with one root; keep it small. Children are reached and changed only through the root, and child collections are exposed as `IReadOnlyCollection<T>` over a private list. Reference other aggregates by ID only. Draw boundaries around invariants, not tables.
- Value objects are immutable `record`s that validate in a factory method. Add one only when the concept has rules (weight, purity, amount), not for every primitive.
- Domain services hold logic that spans aggregates or applies a domain policy (e.g. pricing a bill line from weight, rate, and purity); they are stateless and do no I/O.
- Money and weight arithmetic, including rounding, lives in Domain (see `csharp.md`).
- Domain has no user entity; it references users by `Guid` (e.g. `Bill.CreatedBy`).
- Adding or changing an entity property is a schema change: read `migrations.md` before finishing. Adding personal data (customer name, phone, address, PAN) also follows `security.md` §4.
- Persistence ignorance: no EF attributes, no persistence logic, and no navigation properties added only for EF in Domain; mapping lives in `IEntityTypeConfiguration<T>`. A private parameterless constructor for EF is the only allowed concession.
- No HTTP models, logging, configuration, or DI in Domain. Pass the current time in as a parameter instead of reading a clock.

## 3. Application
- Organize by feature and use case: `Features/Billing/CreateBill/` holds `CreateBillCommand`, `CreateBillHandler`, `CreateBillValidator`, and any Dtos it returns.
- Names: `{UseCase}Command` (changes state), `{UseCase}Query` (never changes state), `{UseCase}Handler`, `{UseCase}Validator`. Name outputs `{Name}Dto`, never `*Result` (clashes with `Result<T>`).
- Handlers are plain `sealed` classes registered in DI and called directly by controllers. No mediator, no handler interface. A feature never calls another feature's handler.
- A handler implements one use case and returns `Result`/`Result<T>`. It first validates its input explicitly (see `errors.md`). No HTTP types (`IResult`, `IActionResult`, `HttpContext`, `ClaimsPrincipal`, status codes) and no authorization logic (see §5).
- Validators check input shape (required fields, formats, lengths). Business invariants always live in the Domain model as well; a validator never replaces an invariant.
- Commands load aggregates through `IAppDbContext` (with children included) and change them only through root methods. Never modify child entities directly through `IAppDbContext`.
- Queries project straight to Dtos from `IAppDbContext`. Never depend on the concrete `DbContext`.
- Define an abstraction in `Application/Common/Abstractions` only when a use case needs infrastructure (`IAppDbContext`, `ICurrentUser`). Do not wrap `TimeProvider`, `ILogger<T>`, or `IOptions<T>`.
- Business logic shared between features goes into Domain; application plumbing goes into `Application/Common`.

## 4. Infrastructure
- Implementations are `internal sealed`; the project exposes only `AddInfrastructure(...)`. Test projects get access through `InternalsVisibleTo`.
- The `DbContext` implements `IAppDbContext`. Use one `IEntityTypeConfiguration<T>` per entity; migrations live here and follow `migrations.md`.
- There are no external systems. Adding one (rate feed, SMS, hallmark lookup) is an Ask First item; it then sits behind an Application abstraction, and its SDK types never leave Infrastructure.

## 5. Api
- Controllers follow `api-design.md`: bind the request, map it to a command/query, call the handler, and map the Dto to a response or `ToProblem()`.
- Authorization is decided on the controller with the named policies in `security.md`; Application does not re-check roles.
- Controllers never use `DbContext` or Infrastructure types. `Program.cs` composes `AddApplication()`, `AddInfrastructure(...)`, and the Api's own registrations, and is the only place `Infrastructure` is referenced.
- `ICurrentUser` is implemented in Api from the authenticated `ClaimsPrincipal` (see `security.md`).
- Request/response contracts never contain Domain types (entities, value objects, enums); define contract types and map them, so internal changes never break the API.

## 6. Transactions & Consistency
- One use case owns one transaction: the handler calls `SaveChangesAsync` once at the end. No hidden saves elsewhere.
- A use case may change several aggregates in that one transaction (creating a `Bill` marks its `Item`s sold; a `Return` updates the `Bill` and restocks the `Item`). Each aggregate still enforces its own invariants through its methods.
- `Item` and `Bill` carry a concurrency token (PostgreSQL `xmin`; mapping in `migrations.md`), so two counters cannot sell the same piece or overpay the same bill. A conflict surfaces as 409 (see `errors.md`). This section owns the list: add an aggregate here before giving it a token.
- `xmin` changes only when the root's own row changes. An operation the token guards must update a column on the root: a payment updates the stored `Bill.AmountPaid`, it does not only insert a `Payment` row.

## 7. Dependency Injection & Configuration
- Each project exposes `Add{Layer}()` from a `DependencyInjection.cs`; register services there, not across features.
- Use constructor injection. Never use `IServiceProvider` as a service locator.
- Bind options with `AddOptions<T>().BindConfiguration(...).ValidateDataAnnotations().ValidateOnStart()`. Domain never reads configuration or environment variables.
- HTTP concerns go in middleware. No business logic in middleware.
- No fire-and-forget work in requests (`Task.Run`, unawaited tasks). There is no background job infrastructure; adding one is an Ask First item.

## 8. Ask First
These are the architectural items of the Ask First list in `CLAUDE.md`. Propose them with a short ADR draft in `docs/adr/NNNN-title.md` (problem, decision, alternatives, consequences) and wait for approval:
- a new project, layer, or module, or a change to the dependency rules
- a new architectural pattern (mediator, repositories, specifications, domain or integration events, outbox, CQRS read models, background jobs)
- an external integration
- moving code between layers beyond the task at hand

## Completion Checklist
For changes that add types, projects, or references, end your summary with **Architecture notes**:
1. The layer chosen for each new type, and why.
2. Any new abstraction and the concrete need for it.
3. The transaction boundary of each new or changed use case, and the aggregates it changes.
4. Architecture tests run and passing; new projects added to them.
5. Deviations from these rules, or decisions that need an ADR.
