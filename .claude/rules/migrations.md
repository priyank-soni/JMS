---
paths:
  - "src/**/Migrations/**/*.cs"
  - "src/**/*Configuration.cs"
  - "src/**/*DbContext.cs"
---

# Database Migrations (EF Core)

## Scope
- Applies to schema changes: entity configurations, the `DbContext` model, and migrations. Schema changes beyond the task need approval (`workflow.md`).
- Code First: the entity model and its Fluent API configurations are the source of truth for the schema. Every schema change goes through a migration; never change a database with manual DDL or ad-hoc scripts.
- Map entities with the Fluent API in `IEntityTypeConfiguration<T>` in Infrastructure, never data annotations (see `architecture.md`); Domain stays persistence-ignorant.
- Do not scaffold from an existing database (`dotnet ef dbcontext scaffold`) during normal development.

## 1. Creating Migrations
- Generate migrations with `dotnet ef migrations add <Name>` (commands in `CLAUDE.md`). Never write migration, designer, or model snapshot files by hand.
- Name migrations in PascalCase after the change: `AddCustomerEmail`, `CreateOrdersTable`. Never `Update1`, `Fix`, or dates.
- One migration per logical change, committed together with the model change, its designer file, and the updated snapshot.
- Review every generated migration before finishing:
  - no unintended drops; EF reads a renamed property as drop + add, which loses data
  - column types, string lengths, decimal precision, nullability, and defaults match the intent
  - index and constraint names are sensible
- Review `Down()` as well: it must reverse the schema change, but it cannot bring back dropped data. Rolling back a destructive migration means restoring from backup; say so in the summary.
- Confirm the model and snapshot match with `dotnet ef migrations has-pending-model-changes`.
- Fix problems in the model or configuration and regenerate. Edit the generated migration only for what EF can't express (raw SQL, data backfill), and say so in the summary.
- Review the SQL with `dotnet ef migrations script <From> <To> --idempotent`.

## 2. Applied Migrations Are Immutable
- Never edit, delete, rename, or reorder a migration that is merged or applied to any shared database. Fix forward with a new migration.
- `dotnet ef migrations remove` is only for the latest migration that exists only on your machine.

## 3. Data-Preserving Changes
- Deploys take a planned downtime (`project.md` §1): the old version is stopped before the migration runs, so a migration only has to work with the new code.
- Never add a required column without a default to a table that has data; give it a default, or add it nullable, backfill it in a data migration (§4), then make it required.
- A rename or type change may ship in one migration if the generated SQL keeps the data: `RenameColumn`/`AlterColumn`, never drop + add. Check the SQL (§1).
- Destructive operations (`DropTable`, `DropColumn`, narrowing a type, deleting data) need explicit approval. List them in the summary.

## 4. Data Migrations
- If a migration rewrites or backfills a table that already holds data, say so in the summary. Online-index techniques are not used by default; `project.md` states table scale, and adding them is Ask First.
- Keep data changes in their own migration, separate from schema changes. Data migrations are SQL only, deterministic, and safe to re-run; never call application or domain code from a migration, and never silently overwrite existing values.
- `HasData` seeds reference data only (lookup values that every environment needs). Never seed test, demo, or environment-specific data.

## 5. Model Configuration
- Set explicit string max lengths and required/optional on every property, and `HasPrecision(...)` on every `decimal` per the precision table in `project.md`.
- Map value objects as owned or complex types.
- Store enums as strings (`HasConversion<string>()` with a max length) unless the project already stores integers.
- Configure delete behavior explicitly for every relationship (`OnDelete(...)`); EF's default cascade on required relationships can delete more than intended.
- Back critical invariants with database constraints in the same change: unique indexes for business uniqueness, check constraints (`ToTable(t => t.HasCheckConstraint(...))`) for value rules.
- EF creates foreign-key indexes by convention, and constraint indexes are part of the change. Add other (performance) indexes only with approval (see `performance.md`).
- Aggregates listed in `project.md` use PostgreSQL `xmin` as the concurrency token: `builder.Property<uint>("xmin").IsRowVersion()`.
- Idempotency keys get a unique index (see `api-design.md` §8).

## 6. Applying Migrations
- Apply locally with `dotnet ef database update`, after asking the user. Never point it at a shared, staging, or production database.
- Production: stop the API, back up the database, apply the migration bundle (`dotnet ef migrations bundle`), then start the new API. Never call `Database.Migrate()` at startup.

## Completion Checklist
For changes that add or modify a migration, end your summary with **Schema notes**:
1. Migration name and what it changes.
2. Destructive or non-backward-compatible operations, and what a rollback would lose (or "none").
3. How the generated SQL was reviewed.
4. Deployment risks and manual steps, if any.
5. Result of `dotnet ef migrations has-pending-model-changes`.
6. Tests per `testing.md` (migrations applied to an empty database; backfills tested with data).
