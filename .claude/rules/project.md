# Project Specifics (JMS)

The other rule files are generic and reusable across projects; this file holds the facts and decisions specific to this project. When a generic rule says "listed in `project.md`", the list is here.

## 1. Context & Scale
- A single jewellery shop in India: 2–5 users, one instance. Every user sees all of the shop's data; there are no tenants and no per-user ownership.
- Shop tables stay small; no online-index techniques are needed.
- Deploys take a short planned downtime (after shop hours): stop the API, back up, migrate, start the new version (`migrations.md` §3, §6).
- List endpoints: default page size 20, maximum 100.
- The API serves a separately deployed frontend that is not decided yet. Do not add CORS, antiforgery, or `SameSite` configuration until it is; ask first.
- There are no external systems and no outbound HTTP calls yet. Candidates (rate feed, SMS, hallmark lookup) are Ask First.

## 2. Ubiquitous Language
- Use the shop's terms: `Item`, `Bill`, `MetalRate`, `Customer`, `Advance`, `Return`, `Purity`, making charges, shop day. Ask when a term is unclear or used inconsistently.
- A bill has a human-facing bill number, separate from its GUID ID.
- The generic rule files use examples such as `Order`, `Product`, and `Refund`. Read them as `Bill`, `Item`, and `Return`; never create those example types.

## 3. Time
- Business time zone: `Asia/Kolkata` (IST). A business day is a *shop day*, computed by `ShopCalendar.Today(DateTimeOffset utcNow)` in Domain.
- Filtering by a shop day converts it to the UTC range 00:00–24:00 IST.
- Example of a date-only value: the date a metal rate applies to.

## 4. Money, Weights & Rounding
- Amounts are always INR, with no currency field in contracts. Weights are grams, rates are INR per gram, purity is fineness (`0.916`).
- Precision (`csharp.md` points here; `migrations.md` maps it, `api-design.md` exposes it):

  | Value | Precision |
  |---|---|
  | Amount (INR) | (18, 2) |
  | Weight (grams) | (10, 3) |
  | Metal rate (INR per gram) | (18, 2) |
  | Purity (fineness, e.g. 0.916) | (4, 3) |

- Rounding (mode and placement in `csharp.md`):
  - INR amounts round to 2 decimals. Weights and purity are never rounded beyond their 3 stored decimals.
  - Each bill line rounds once, after computing its amount; the sum of the rounded lines is the taxable value.
  - CGST and SGST are computed and rounded separately; IGST is one line. GST rates are not hard-coded; where they come from, whether a bill stores the rate it used, and when IGST applies are decided when billing is designed (ask first).
  - The total payable rounds to the nearest rupee; the difference is stored and shown as a "Round off" line so the bill adds up exactly.
  - These GST conventions await confirmation by the shop's CA before billing goes live; flag any change to them.
- The server computes bill amounts from weight, rate, and purity; they are never bound from a request.

## 5. Roles & Policies
- Identity roles `Owner` and `Staff`. `ICurrentUser` exposes `UserId` and `IsOwner`.
- Named policies: `Policies.Staff` (any authenticated shop user) and `Policies.OwnerOnly`.
- **Owner-only:** setting daily metal rates, voiding or cancelling bills, approving returns, reports, and user management. Everything else (billing, payments and advances, stock lookups) is open to Staff. A new action that touches money or stock outside these lists is a business rule: ask which policy applies.
- Open: how `AuthController` reaches `SignInManager` without referencing Infrastructure (an Application abstraction, or a documented exception) is decided when auth is designed; ask first.

## 6. Concurrency & Idempotency
- Aggregates with a concurrency token (`architecture.md` §6): `Item` and `Bill`, so two counters cannot sell the same piece or overpay the same bill. A payment updates the stored `Bill.AmountPaid` so the token changes.
- Idempotent `POST`s (`api-design.md` §8): payments and advances. A retry is the same key with the same bill, amount, and payment mode. Error codes: `Payment.IdempotencyKeyReused`, `Payment.DuplicateRequest`.
- Open: the Payment and Advance model (child of `Bill` or its own aggregate, and idempotency for an advance with no bill yet) is decided when billing is designed; ask first.

## 7. Personal Data & Audit
- Personal data (`security.md` §4): customer name, phone, address, PAN.
- Auditable business actions (`security.md` §8): rate change, bill void or cancellation, return approval.

## 8. Business Records
- Business records for the Ask First list in `workflow.md` are the financial and inventory records: bills, payments, advances, returns, items, and metal rates.

## 9. Tests
- Money and weight arithmetic with midpoint cases: bill line pricing, rounding, GST, balances. Boundaries include zero or negative weight.
- Concurrency: two concurrent sales of the same `Item`, and two concurrent payments on the same `Bill`.
- Critical workflow: set rate → create bill → take payment → return item.

## 10. Not Built Yet
The rules reference these as if they exist; they don't yet. The first use case that needs one creates it as the owning rule describes. Delete the entry when it lands.

| Name | Owner rule |
|---|---|
| `Result`/`Result<T>`, `Error`, `ErrorType`, `ValidationError`, `ToError()`, `ToProblem()` | `errors.md` §1, §5, §6 |
| `Common.ValidationFailed`, `Common.ConcurrencyConflict`, `ConcurrencyConflictException`, `DuplicateException`, global `IExceptionHandler`s | `errors.md` §3, §4 |
| `ShopCalendar` | §3 |
| `ICurrentUser`, `Policies.Staff`/`OwnerOnly`, `AppUser`, `AuthController` | `security.md` §1, §2; §5 |
| `IAppDbContext`, `AddApplication()`/`AddInfrastructure()` | `architecture.md` §3, §7 |
| `LayerDependencyTests`, `PostgresFixture` | `testing.md` §1, §3 |
| `docs/adr/` | `architecture.md` §8 (created with the first ADR) |

## 11. Known Plugin Conflicts
Plugins (e.g. dotnet-agent-kit) inject guidance that contradicts this repo. The repo wins (`workflow.md`):

| Plugin says | This repo |
|---|---|
| Modular slices, `IModule`, Contracts projects | Clean Architecture, no modules (`architecture.md`) |
| Minimal API, one `IEndpoint` per feature | Controllers only (`api-design.md`) |
| Error codes `module.kebab-reason` | `Feature.Reason`, e.g. `Payment.DuplicateRequest` (`errors.md` §5) |
| Handlers behind an `IHandler` marker | Plain `sealed` handlers, no handler interface (`architecture.md` §3) |
| `Result<T>` only outside HTTP handlers | Application handlers return `Result`; controllers map with `ToProblem()` (`errors.md` §5) |
