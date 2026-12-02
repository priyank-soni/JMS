---
paths:
  - "src/**/*.cs"
  - "src/**/*.csproj"
  - "*.sln"
  - "*.slnx"
---

# Architecture (Clean Architecture)

## Scope & Precedence
- Clean Architecture is mandatory. DDD tactical patterns, CQRS, mediators, repositories, specifications, and events are optional tools: use them where the project already does or a concrete problem requires them.
- Follow the existing structure and conventions. Do not bypass a boundary to simplify an implementation.
- Related owners: `errors.md` (Result/Error, exceptions), `security.md` (identity, tenancy), `performance.md` (DI lifetimes, transactions, caching), `api-design.md` (endpoints, contracts), `testing.md` (architecture tests).

## 1. Layers & Dependencies

| Project | May reference | Owns |
|---|---|---|
| `Domain` | nothing (no EF Core, ASP.NET Core, MediatR, DI, configuration) | entities, value objects, aggregates, domain services, domain events, `Result`/`Error` and domain errors |
| `Application` | `Domain` | use cases (commands/queries + handlers), validators, Dtos, abstractions for infrastructure, authorization requirements, transaction boundaries |
| `Infrastructure` | `Application`, `Domain` | EF Core `DbContext`, configurations, migrations, repositories, external clients, messaging, caching, hosted services |
| `Api` | `Application`; `Infrastructure` only in the composition root | endpoints, request/response contracts, `ToProblem()` mapping, middleware, authentication setup, OpenAPI |

- No circular references, and no shared/common project used to bypass these rules.
- If the solution is split into modules (bounded contexts), each module owns its data (own schema, no cross-module joins or foreign keys) and talks to other modules only through public contracts or integration events.
- Enforced by `LayerDependencyTests` (see `testing.md`). A new project needs a defined layer and an entry in those tests.

## 2. Domain (DDD)
- Use the business's language (ubiquitous language) for types, methods, events, API resources, and tests. Ask when a term is unclear or used inconsistently.
- Entities are created through static factory methods (`Order.Create(...)`, returning `Result<T>` when creation can fail); constructors are private. No public setters: state changes go through intention-revealing methods (`order.Ship(...)`, not `order.Status = ...`). Expected business failures return `Result` with a domain error (see `errors.md`); throw only for programming errors.
- If a handler checks an entity's state to decide whether an operation is allowed, that rule belongs in the entity.
- An aggregate is one consistency boundary with one root; keep it small. Children are reached and changed only through the root, and child collections are exposed as `IReadOnlyCollection<T>` over a private list. Reference other aggregates by ID only. Draw boundaries around invariants, not tables.
- A use case changes one aggregate where possible; changes spanning aggregates use domain events (see §6).
- The aggregate root carries the concurrency token for the whole aggregate (see `performance.md`).
- Value objects are immutable `record`s that validate in a factory method. Add one only when the concept has rules (money, email, date range), not for every primitive.
- Domain services hold logic that spans aggregates or applies a domain policy; they are stateless and do no I/O.
- Domain events are immutable records with past-tense names (`OrderShipped`) carrying IDs and values, not entity references. They implement the project's own `IDomainEvent` marker (not a mediator interface) and are raised by aggregates. Infrastructure dispatches them as part of saving: written to the outbox in the same transaction, or, where the project handles them in-process, before the transaction commits. Never publish them after the commit without an outbox, or they can be lost.
- Persistence ignorance: no EF attributes, no persistence logic, and no navigation properties added only for EF in Domain; mapping lives in `IEntityTypeConfiguration<T>`. A private parameterless constructor for EF is the only allowed concession.
- No HTTP models, logging, configuration, or DI in Domain. Pass the current time in as a parameter instead of reading a clock.

## 3. Application
- Organize by feature and use case: `Features/Orders/CreateOrder/` holds `CreateOrderCommand`, `CreateOrderHandler`, `CreateOrderValidator`, and any Dtos it returns.
- Names: `{UseCase}Command` (changes state), `{UseCase}Query` (never changes state), `{UseCase}Handler`, `{UseCase}Validator`. Name outputs `{Name}Dto`, never `*Result` (clashes with `Result<T>`).
- Validators check input shape (required fields, formats, lengths). Business invariants always live in the Domain model as well; a validator never replaces an invariant.
- A handler implements one use case, orchestrates the domain model, and returns `Result`/`Result<T>`. No HTTP types (`IResult`, `IActionResult`, `HttpContext`, `ClaimsPrincipal`, status codes).
- Commands load the aggregate root (through its repository, or `IAppDbContext` with its children included) and change it only through root methods. Never modify child entities or another aggregate's rows directly through `IAppDbContext`.
- Queries project straight to Dtos through the project's read abstraction (the `DbContext` abstraction, or a Dapper `ISqlConnectionFactory` where the project uses one); no repository is needed for reads. Never depend on the concrete `DbContext`.
- Define an abstraction in `Application/Common/Abstractions` only when a use case needs infrastructure (`IAppDbContext`, `ICurrentUser`, `IEmailSender`). Do not wrap `TimeProvider`, `ILogger<T>`, or `IOptions<T>`.
- Business logic shared between features goes into Domain; application plumbing goes into `Application/Common`. A feature never calls another feature's handler.
- Call handlers directly unless the project already uses a mediator. MediatR v13+ is commercially licensed: never add or upgrade it without license approval.

## 4. Infrastructure
- Implementations are `internal sealed`; the project exposes only `AddInfrastructure(...)`. Test projects get access through `InternalsVisibleTo`.
- The `DbContext` implements the Application abstraction. Use one `IEntityTypeConfiguration<T>` per entity; migrations live here and follow `migrations.md`.
- Add repositories only for aggregate roots where consistency matters. Their interfaces live next to the aggregate in Domain (or in Application, following the project's existing choice). They load and save whole aggregates. No generic repositories, no `DbSet` pass-through methods, and repositories never call `SaveChangesAsync`.
- Each external system sits behind an anti-corruption layer: Infrastructure translates its models into Application/Domain types, and SDK and provider types never leave Infrastructure. Translate failures as `errors.md` describes.
- Hosted services and message consumers live here and call Application handlers instead of duplicating business logic.

## 5. Api
- Endpoints follow `api-design.md`: bind the request, map it to a command/query, call the handler, and map the Dto to a response or `ToProblem()`.
- Endpoints never use `DbContext`, repositories, or Infrastructure types. `Program.cs` composes `AddApplication()`, `AddInfrastructure(...)`, and the Api's own registrations, and is the only place `Infrastructure` is referenced.
- `ICurrentUser` is implemented in Api from the authenticated `ClaimsPrincipal` (see `security.md`).
- Request/response contracts never contain Domain types (entities, value objects, enums); define contract types and map them, so internal changes never break the API.

## 6. Transactions & Consistency
- One use case owns one transaction: the handler calls `SaveChangesAsync` once at the end. No hidden transactions in repositories or services.
- Changes spanning aggregates use domain events with eventual consistency. Never use distributed transactions.
- Integration events are separate, versioned public contracts; never publish a domain event as-is to other systems.
- Publishing integration events after a database change uses the project's outbox. If there is none, flag it rather than publishing directly. Consumers must tolerate duplicate delivery.

## 7. Dependency Injection & Configuration
- Each project exposes `Add{Layer}()` from a `DependencyInjection.cs`; register services there, not across features.
- Use constructor injection. Never use `IServiceProvider` as a service locator; the only exception is `IServiceScopeFactory` in singletons and hosted services (see `performance.md`).
- Bind options with `AddOptions<T>().BindConfiguration(...).ValidateDataAnnotations().ValidateOnStart()`. Domain never reads configuration or environment variables.

## 8. Cross-Cutting & Background Work
- HTTP concerns go in middleware. Application concerns (validation, logging, transactions) are implemented once in a pipeline or decorator, not per feature. No business logic in middleware.
- No fire-and-forget work in requests (`Task.Run`, unawaited tasks); use the project's background job infrastructure.
- Background jobs and consumers run use cases through Application handlers, with the same validation, authorization, and tenant rules as API requests. They set an explicit identity (a system user or the tenant from the message) through a non-HTTP `ICurrentUser` implementation; never read `HttpContext` outside a request.

## 9. Ask First
Propose these and wait for approval, with a short ADR draft in `docs/adr/NNNN-title.md` (problem, decision, alternatives, consequences):
- a new project, layer, or module, or a change to the dependency rules
- a new architectural pattern (mediator, repository layer, specifications, CQRS read models, event sourcing, outbox, message bus)
- splitting the modular monolith into services
- moving code between layers beyond the task at hand

## Completion Checklist
For changes that add types, projects, or references, end your summary with **Architecture notes**:
1. The layer chosen for each new type, and why.
2. Any new abstraction and the concrete need for it.
3. The transaction boundary of each new or changed use case.
4. Architecture tests run and passing; new projects added to them.
5. Deviations from these rules, or decisions that need an ADR.
