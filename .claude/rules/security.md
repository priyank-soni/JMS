---
paths:
  - "src/**/*.cs"
  - "src/**/*.cshtml"
  - "src/**/*.razor"
  - "src/**/appsettings*.json"
---

# Security Standards

## Scope & Precedence
- Applies to all new and modified code and configuration.
- **Never weaken an existing security control without explicit approval.** This includes: removing authorization from an existing endpoint or making it anonymous, using `IgnoreQueryFilters()`, widening CORS, relaxing token validation, disabling HTTPS/HSTS/antiforgery, lowering size limits, or disabling certificate validation. This applies even to fix a failing test or local error.
- Error responses and exception logging follow `errors.md`; dependencies follow `packages.md`.
- Infrastructure controls (TLS, WAF, DB account privileges, key rotation, retention policies) are outside code changes. If a change depends on one, state the assumption in your summary.

## 1. Authentication
- Use the project's existing authentication setup. Do not add new schemes or identity libraries without asking.
- JWT validation MUST keep `ValidateIssuer`, `ValidateAudience`, `ValidateLifetime`, and `ValidateIssuerSigningKey` enabled, with explicit `ValidAlgorithms`. `RequireHttpsMetadata` is `false` only in Development.
- Never implement custom token formats, session handling, or password storage. Use ASP.NET Core Identity's `PasswordHasher<T>` or the project's existing hasher.
- Login, registration, password reset, and OTP endpoints MUST use the project's rate-limiting policy. If none exists, flag it.

## 2. Authorization
- Every endpoint states its access explicitly: the project's permission check (`RequirePermission(...)` or a permission attribute such as `[HasPermission(...)]`), `RequireAuthorization(...)`/`[Authorize(Policy = ...)]`, or `AllowAnonymous()`/`[AllowAnonymous]` with a comment explaining why (new anonymous endpoints are flagged in the summary). Never rely on the global default alone.
- The fallback policy (authenticated user required) stays in place as a safety net for anything missed.
- Prefer the project's permission check and named policies over inline role checks.
- Resource-level authorization is mandatory: filter by owner/tenant **in the database query** (`Where(x => x.TenantId == tenantId)`), not after loading. Use the project's tenant query filters where they exist.
- Return 404 (not 403) when a resource exists but belongs to another user or tenant, to prevent enumeration.
- In requests, take user and tenant identity only from the authenticated `ClaimsPrincipal` (exposed to Application through `ICurrentUser`). Never from request bodies, route values, query strings, or headers.
- Background jobs and message consumers use an explicit system identity or the tenant from a trusted message (see `architecture.md`), and apply the same ownership and tenant filters as API requests.

## 3. Input Handling
- Bind requests to dedicated request DTOs, never to EF entities. Never bind server-controlled fields (`Id`, `OwnerId`, `TenantId`, `Role`, `IsAdmin`, timestamps) from the request.
- Enforce length and range limits on every string and collection that comes from a request, in the command/query validator (see `errors.md`).
- Dynamic sorting or filtering by field name MUST use an allow-list of permitted fields.
- Redirects to a user-supplied URL MUST use `LocalRedirect` or check `Url.IsLocalUrl`.
- Never return HTML built from user input. In Razor, do not use `Html.Raw` or `MarkupString` on user data.
- Deserialize only with `System.Text.Json` into concrete types. Never enable polymorphic type-name handling (`TypeNameHandling` other than `None`).

## 4. Data Access
- Use EF Core LINQ or `FromSql`/`ExecuteSql` (interpolation is parameterized). Never `FromSqlRaw`/`ExecuteSqlRaw` with concatenated or interpolated user input.
- Dapper/ADO.NET: always pass values as parameters (`new { id }`, `DbParameter`); never concatenate or interpolate values into SQL. Column and sort names come from an allow-list.
- Responses return only fields the caller needs (see `performance.md`). Never return password hashes, security stamps, internal flags, or other users' data.
- Do not add personal data to responses, logs, or new columns without flagging it in your summary.

## 5. Secrets & Configuration
- No secrets in code or committed config: passwords, API keys, connection strings with credentials, signing keys, certificates.
- Development uses user-secrets; other environments use the project's secret store (e.g. Key Vault) or environment variables. Reference secrets by configuration key only.
- Do not add realistic-looking placeholder secrets to `appsettings*.json`; use an empty value.

## 6. Cryptography
- Use `RandomNumberGenerator` for tokens, codes, and nonces. Never `Random` or `Guid.NewGuid()` for security values.
- Compare secrets and tokens with `CryptographicOperations.FixedTimeEquals`.
- Encrypt application data with the ASP.NET Core Data Protection API or `AesGcm`. No MD5/SHA1 for security purposes, no custom algorithms.
- Never disable TLS certificate validation (`ServerCertificateCustomValidationCallback` returning `true`, `DangerousAcceptAnyServerCertificateValidator`) in committed code.

## 7. Outbound Requests (SSRF)
- Do not make requests to user-supplied URLs. If required, allow-list hosts and schemes (HTTPS only), block private, loopback, and link-local addresses (including `169.254.169.254`), and disable automatic redirects.

## 8. Files
- Never build file paths from user input. Generate server-side names (GUID); if a path must include input, use `Path.GetFileName` and verify the resolved full path stays inside the intended root.
- Uploads: enforce size limits, verify the file signature (magic bytes) against an allow-list, ignore the client's filename and MIME type, and store outside `wwwroot`.
- Serve user files with an explicit `Content-Type`, `Content-Disposition: attachment`, and authorization checks.

## 9. Browser Security (cookie auth / browser clients)
- Cookies: `HttpOnly`, `Secure`, `SameSite=Lax` or `Strict`.
- Cookie-authenticated state-changing endpoints MUST use antiforgery validation.
- CORS uses a named policy with explicit origins from configuration. `AllowAnyOrigin` is banned at build; a public, unauthenticated API needs approval and a justified suppression. CORS is not authorization.
- Do not remove `UseHttpsRedirection`, `UseHsts`, or existing security headers.

## 10. Logging & Audit
- Never log tokens, `Authorization`/`Cookie` headers, passwords, secrets, connection strings, personal data, or full request/response bodies, at any level.
- Identify people in logs by ID (`UserId`, `CustomerId`), never by email, name, phone, or address.
- Security-relevant actions (login, failed login, permission or role change, data export, account deletion) MUST go through the project's audit mechanism. If none exists, flag it.

## Completion Checklist
For changes touching endpoints, auth, data access, files, or configuration, end your summary with **Security notes**:
1. Access rule on each new or changed endpoint (permission/policy name, or the `AllowAnonymous()`/`[AllowAnonymous]` reason).
2. How resource-level and tenant isolation is enforced.
3. Tests added for: unauthenticated (401), another user's/tenant's resource (404), insufficient permission (403).
4. Any new personal data, external calls, file handling, or secrets configuration.
5. Unresolved risks or assumptions about infrastructure.

Never state that code is "secure"; describe which controls were applied and what was not verified.
