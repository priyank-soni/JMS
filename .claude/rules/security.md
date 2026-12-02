---
paths:
  - "src/JMS.Api/**/*.cs"
  - "src/JMS.Application/**/*Validator.cs"
  - "src/JMS.Application/**/*Command.cs"
  - "src/JMS.Infrastructure/**/*.cs"
  - "**/appsettings*.json"
---

# Security Standards

## Scope & Precedence
- Applies to all new and modified code and configuration.
- **Never weaken an existing security control without explicit approval.** This includes: removing authorization from an existing endpoint or making it anonymous, relaxing a policy from Owner to any user, relaxing cookie settings, disabling HTTPS/HSTS, lowering size limits, or disabling certificate validation. This applies even to fix a failing test or local error.
- Error responses and exception logging follow `errors.md`; dependencies follow `packages.md`.
- The frontend is not decided yet. Do not add CORS, antiforgery, or `SameSite` configuration until it is; ask first.
- Infrastructure controls (TLS, DB account privileges, backups) are outside code changes. If a change depends on one, state the assumption in your summary.

## 1. Authentication
- ASP.NET Core Identity with a session cookie. Do not add new schemes or identity libraries without asking.
- `AppUser : IdentityUser<Guid>` and the Identity tables live in Infrastructure, in the app's `DbContext`. Roles are Identity roles `Owner` and `Staff`. `ICurrentUser` exposes `UserId` and `IsOwner`.
- Login and logout are actions on an `AuthController`. Do not use `MapIdentityApi` (it maps Minimal API endpoints). Open: how the controller reaches `SignInManager` without referencing Infrastructure (an Application abstraction, or a documented exception) is decided when auth is designed; ask first.
- Never implement custom token formats, session handling, or password storage; Identity's `PasswordHasher<T>` handles passwords.
- The authentication cookie is `HttpOnly` and `Secure`.
- Brute force: login MUST call `PasswordSignInAsync(..., lockoutOnFailure: true)`, with lockout after 5 failures for 15 minutes. A rate limiter on login is Ask First (add it when the app is exposed to the internet).

## 2. Authorization
- Two roles: **Owner** and **Staff**. Every user sees all of the shop's data; there are no tenants and no per-user ownership.
- Two named policies, defined once in Api: `Policies.Staff` (any authenticated shop user) and `Policies.OwnerOnly`.
- **Owner-only:** setting daily metal rates, voiding or cancelling bills, approving returns, reports, and user management. Everything else (billing, payments and advances, stock lookups) is open to Staff. A new action that touches money or stock outside these lists is a business rule: ask which policy applies.
- Every controller action states its access explicitly with `[Authorize(Policy = ...)]` at class or action level, or `[AllowAnonymous]` with a comment explaining why (only login should need it; flag any other in the summary). Never rely on the global default alone.
- The fallback policy (authenticated user required) stays in place as a safety net.
- Authorization lives on controllers only; Application handlers do not check roles (see `architecture.md`).
- Take the current user's identity only from the authenticated `ClaimsPrincipal` (exposed to Application through `ICurrentUser`). Never from request bodies, route values, query strings, or headers.

## 3. Input Handling
- Bind requests to dedicated request DTOs, never to EF entities. Never bind server-controlled fields (`Id`, `CreatedBy`, `Role`, timestamps, computed amounts) from the request; the server computes bill amounts from weight, rate, and purity.
- Enforce length and range limits on every string and collection that comes from a request, in the command/query validator (see `errors.md`).
- Dynamic sorting or filtering by field name MUST use an allow-list of permitted fields.
- Deserialize only with `System.Text.Json` into concrete types. Never enable polymorphic type-name handling.

## 4. Data Access
- Use EF Core LINQ or `FromSql`/`ExecuteSql` (interpolation is parameterized). Never `FromSqlRaw`/`ExecuteSqlRaw` with concatenated or interpolated user input.
- Responses return only fields the caller needs (see `performance.md`). Never return password hashes, security stamps, or internal flags.
- Customer data (name, phone, address, PAN) is personal data. Do not add it to responses, logs, or new columns without flagging it in your summary.

## 5. Secrets & Configuration
- No secrets in code or committed config: passwords, connection strings with credentials, keys, certificates.
- Development uses user-secrets; Docker uses `.env` (never committed; see `.env.example`). Reference secrets by configuration key only.
- Do not add realistic-looking placeholder secrets to `appsettings*.json`; use an empty value.

## 6. Cryptography
- Use `RandomNumberGenerator` for tokens and codes. Never `Random` or `Guid.NewGuid()` for security values.
- Compare secrets and tokens with `CryptographicOperations.FixedTimeEquals`.
- Encrypt application data with the ASP.NET Core Data Protection API. No MD5/SHA1 for security purposes, no custom algorithms.
- Never disable TLS certificate validation in committed code.

## 7. Transport
- Do not remove `UseHttpsRedirection`, `UseHsts`, or existing security headers.
- Do not make outbound requests to user-supplied URLs.

## 8. Logging & Audit
- Never log passwords, cookies, `Authorization` headers, connection strings, personal data, or full request/response bodies, at any level.
- Identify people in logs by ID (`UserId`, `CustomerId`), never by name, phone, or address.
- Security-relevant and money-relevant actions (login, failed login, role change, rate change, bill void or cancellation, return approval) MUST be auditable. There is no audit mechanism yet; flag it when building one of these.

## Completion Checklist
For changes touching controllers, auth, data access, or configuration, end your summary with **Security notes**:
1. Policy on each new or changed action (`Staff`, `OwnerOnly`, or the `[AllowAnonymous]` reason).
2. Tests added for 403 on Owner-only actions (see `testing.md`).
3. Any new personal data or secrets configuration.
4. Unresolved risks or assumptions about infrastructure.

Never state that code is "secure"; describe which controls were applied and what was not verified.
