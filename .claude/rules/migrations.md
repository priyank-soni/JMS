---
paths:
  - "src/**/Migrations/**/*.cs"
  - "src/**/*Configuration.cs"
  - "src/**/*DbContext.cs"
---

# Database Migrations (EF Core)

## Scope
- Applies to schema changes: entity configurations, the `DbContext` model, and migrations. Schema changes beyond the task need approval (`CLAUDE.md`).
- Code First: the entity model and its Fluent API configurations are the source of truth for the schema. Every schema change goes through a migration; never change a database with manual DDL or ad-hoc scripts.
- Map entities with the Fluent API in `IEntityTypeConfiguration<T>` in Infrastructure, never data annotations (see `architecture.md`); Domain stays persistence-ignorant.
- Do not scaffold from an existing database (`dotnet ef dbcontext scaffold`) during normal development.

## 1. Creating Migrations
- Generate migrations with `dotnet ef migrations add <Name>` (commands in `CLAUDE.md`). Never write migration, designer, or model snapshot files by hand.
- Name migrations in PascalCase after the change: `AddItemHuid`, `CreateBillsTable`. Never `Update1`, `Fix`, or dates.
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

## 3. Backward-Compatible Changes (Expand/Contract)
- The old application version keeps running while a migration is applied, so every migration must work with the currently deployed code.
- New columns are nullable or have a default. Never add a required column without a default to a table that has data.
- Rename or change a column's type in steps across releases: add the new column → backfill → switch the code → drop the old column in a later release.
- Destructive operations (`DropTable`, `DropColumn`, narrowing a type, deleting data) need explicit approval and belong in a later release than the code change that stopped using them. List them in the summary.

## 4. Large Tables & Data Migrations
- Flag schema changes on large tables (new indexes, type changes, backfills); they can lock the table. Use PostgreSQL `CREATE INDEX CONCURRENTLY` via `migrationBuilder.Sql(..., suppressTransaction: true)` where needed.
- Keep data changes in their own migration, separate from schema changes. Data migrations are SQL only, deterministic, and safe to re-run; never call application or domain code from a migration, and never silently overwrite existing values.
- Backfill large tables in batches or with a separate job, not one `UPDATE` inside the migration.
- `HasData` seeds reference data only (lookup values that every environment needs). Never seed test, demo, or environment-specific data.

## 5. Model Configuration
- Set explicit string max lengths and required/optional on every property, and this decimal precision:

  | Value | Precision |
  |---|---|
  | Amount (INR) | `HasPrecision(18, 2)` |
  | Weight (grams) | `HasPrecision(10, 3)` |
  | Metal rate (INR per gram) | `HasPrecision(18, 2)` |
  | Purity (fineness, e.g. 0.916) | `HasPrecision(4, 3)` |
- Map value objects as owned or complex types.
- Store enums as strings (`HasConversion<string>()` with a max length) unless the project already stores integers.
- Configure delete behavior explicitly for every relationship (`OnDelete(...)`); EF's default cascade on required relationships can delete more than intended.
- Back critical invariants with database constraints in the same change: unique indexes for business uniqueness, check constraints (`ToTable(t => t.HasCheckConstraint(...))`) for value rules.
- EF creates foreign-key indexes by convention, and constraint indexes are part of the change. Add other (performance) indexes only with approval (see `performance.md`).
- Contended aggregates (at minimum `Item`) use PostgreSQL `xmin` as the concurrency token (`builder.Property<uint>("xmin").IsRowVersion()`; see `architecture.md`).
- Payments and advances have a unique index on their `IdempotencyKey` column (see `api-design.md`).

## 6. Applying Migrations
- Apply locally with `dotnet ef database update` (it asks for approval). Never point it at a shared, staging, or production database.
- Production: back up the database, apply the migration bundle (`dotnet ef migrations bundle`), then start the new API. Never call `Database.Migrate()` at startup.

## Completion Checklist
For changes that add or modify a migration, end your summary with **Schema notes**:
1. Migration name and what it changes.
2. Destructive or non-backward-compatible operations, and what a rollback would lose (or "none").
3. How the generated SQL was reviewed.
4. Large-table impact, deployment risks, and manual steps, if any.
5. Result of `dotnet ef migrations has-pending-model-changes`.
6. Tests per `testing.md` (migrations applied to an empty database; backfills tested with data).
