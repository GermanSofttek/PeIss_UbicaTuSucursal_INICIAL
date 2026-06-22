# Security Specification

## Purpose

This document defines the project-wide security standards for this repository.

It applies to:

* `frontend/` Angular 21 application.
* `backend/` Java 21 Spring Boot application.
* API contracts between frontend and backend.
* Authentication and authorization behavior.
* Input validation.
* Error handling.
* Logging.
* Secrets and configuration.
* Dependencies.
* File upload/download behavior.
* Git/release safety.
* OpenCode-generated changes.

This file is a project specification.
It defines security standards that must be respected across the project.

For tactical security work, use:

```text id="gd5szi"
.opencode/skills/security/SKILL.md
```

---

## Core Security Principles

### 1. Backend Security Is Authoritative

The backend must enforce real security.

Frontend guards, hidden buttons, disabled UI, and route protection are only user experience protections.

Never rely only on:

```text id="1k07un"
Angular route guards
Hidden buttons
Disabled form controls
User role stored in local storage
Client-provided user ID
Frontend-only validation
```

Backend must enforce:

```text id="f1iw2o"
Authentication
Authorization
Ownership
Role/permission checks
Data access restrictions
Validation
```

---

### 2. Never Trust Client Input

All client input is untrusted.

Untrusted input includes:

```text id="quzmby"
Request bodies
Path params
Query params
Headers
Uploaded files
Route params
Local storage
Session storage
Third-party API responses
Figma placeholder content copied into code
```

Frontend validation improves UX.
Backend validation protects the system.

---

### 3. Do Not Expose Sensitive Data

Sensitive data must not be exposed through:

```text id="5cy1yj"
API responses
Frontend code
Logs
Errors
Git history
Screenshots
Configuration files
Build artifacts
Browser storage
```

Sensitive data includes:

```text id="r0wq60"
Passwords
Tokens
API keys
Authorization headers
Private keys
Certificates
Production credentials
Database credentials
Personal data not required by UI
Internal infrastructure details
Filesystem paths
Stack traces
```

---

### 4. Fail Safely

When errors happen:

* Return safe messages.
* Use stable error codes.
* Do not expose internals.
* Do not leak stack traces.
* Do not reveal secrets.
* Do not expose SQL details.
* Do not expose filesystem paths.
* Do not reveal protected resource existence when risky.

---

### 5. Security Must Be Tested When Meaningful

Security-sensitive changes should include tests.

Examples:

```text id="ye0mk1"
Unauthenticated access
Unauthorized access
Ownership checks
Sensitive fields excluded
Validation errors
Safe error responses
Auth headers handled correctly
Frontend guard behavior
Interceptor behavior
```

If tests are not added, explain why.

---

## Authentication Standards

Authentication answers:

```text id="u97zhz"
Who is the user?
```

Rules:

* Use the project’s existing authentication mechanism.
* Do not invent a new authentication flow without approval.
* Do not store passwords in plaintext.
* Do not log passwords.
* Do not log tokens.
* Do not expose tokens in URLs.
* Do not trust client-provided identity.
* Do not use frontend identity values as proof of identity.
* Validate tokens on the backend.
* Expired or invalid credentials must fail safely.

---

## Token Standards

If the project uses bearer tokens or JWT:

Backend must:

```text id="uuvbql"
Validate signature.
Validate expiration.
Validate issuer/audience if configured.
Validate token structure.
Reject malformed tokens.
Avoid trusting unvalidated token claims.
```

Frontend must:

```text id="5yk4wm"
Avoid logging tokens.
Avoid exposing tokens in URLs.
Avoid storing tokens in unsafe ways without review.
Send tokens only to intended backend APIs.
Handle token expiration safely.
```

Do not place sensitive personal or secret data in token payloads.

---

## Authorization Standards

Authorization answers:

```text id="gq7bgq"
What is the user allowed to do?
```

Backend must enforce:

```text id="nuu848"
Role checks
Permission checks
Ownership checks
Tenant/organization boundaries if applicable
Admin-only actions
Resource-specific access rules
```

Bad pattern:

```text id="dsfo6v"
The frontend hides the button, so the endpoint is safe.
```

Correct pattern:

```text id="d2tjka"
The backend verifies that the authenticated user is allowed to perform the operation.
```

---

## Ownership Rules

When a resource belongs to a user, organization, tenant, or role, backend must verify access.

Examples:

```text id="1mg3lo"
A user can only read their own profile.
A user can only update resources they own.
An admin can access broader resources only if role allows it.
A tenant user cannot access another tenant’s data.
```

Do not trust a user ID sent by the client as proof of ownership.

---

## Frontend Security Standards

Angular frontend must:

* Avoid unsafe HTML rendering.
* Avoid direct DOM manipulation.
* Avoid unnecessary `innerHTML`.
* Avoid `bypassSecurityTrust...` unless reviewed.
* Avoid storing secrets in frontend code.
* Avoid logging sensitive data.
* Normalize backend errors before showing them.
* Use route guards for UX only.
* Use interceptors carefully for auth headers.
* Treat local storage/session storage as untrusted.

Danger patterns:

```typescript id="1pdjgl"
innerHTML
bypassSecurityTrustHtml
bypassSecurityTrustUrl
ElementRef.nativeElement.innerHTML
document.write
localStorage.setItem('token', token)
console.log(token)
```

If these patterns appear, review carefully.

---

## Backend Security Standards

Spring Boot backend must:

* Enforce authentication where required.
* Enforce authorization where required.
* Keep security configuration centralized.
* Avoid disabling security globally.
* Keep public endpoints explicit.
* Validate inputs.
* Use safe error responses.
* Avoid exposing entities with sensitive fields.
* Avoid logging credentials or tokens.
* Protect file operations.
* Review CORS and CSRF intentionally.
* Test protected endpoints.

Public endpoints must be intentionally public.

Examples may include:

```text id="361qk8"
POST /api/auth/login
GET /api/public/...
```

Do not make endpoints public for convenience.

---

## API Security Standards

Every protected API endpoint must define:

```text id="7v8zhc"
Requires authentication:
Required role/permission:
Ownership rule:
Request validation:
Sensitive fields excluded:
401 behavior:
403 behavior:
Error behavior:
Frontend guard/interceptor:
Backend enforcement:
```

API security review must check:

```text id="17w5zb"
Can unauthenticated users access it?
Can authenticated but unauthorized users access it?
Can users access another user’s resource?
Are sensitive fields excluded?
Are filters and sort values validated?
Are error responses safe?
Are logs safe?
```

---

## Input Validation Standards

Backend must validate all external input.

Backend validation should cover:

```text id="mwf6ch"
Required fields
String length
Email format
Numeric ranges
Allowed enum values
Date ranges
Pagination bounds
Sort fields
File size
File type
Ownership
Business constraints
```

Example Java validation:

```java id="q3la15"
public record CreateCustomerRequest(
    @NotBlank
    @Size(max = 120)
    String name,

    @NotBlank
    @Email
    String email
) {}
```

Frontend forms should mirror user-facing validation where practical.

---

## Output Encoding and XSS Standards

Frontend must avoid cross-site scripting risks.

Rules:

* Prefer Angular interpolation for plain text.
* Do not render user-controlled HTML.
* Avoid `innerHTML`.
* Do not use Angular sanitizer bypass APIs casually.
* Validate external URLs before rendering them.
* Do not build scripts, styles, or HTML from user input.
* Do not trust API content just because it came from backend if it contains user-generated text.

Bad:

```typescript id="2nw6ul"
this.safeHtml = this.sanitizer.bypassSecurityTrustHtml(userInput);
```

Better:

```html id="4310vy"
<p>{{ userText }}</p>
```

---

## Error Handling Standards

Backend error responses must be safe and predictable.

Recommended shape:

```json id="u5zi3i"
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request",
  "fieldErrors": [
    {
      "field": "email",
      "message": "Invalid email"
    }
  ]
}
```

Do not return:

```text id="j8af6g"
Stack traces
SQL errors
Exception class names
Internal package names
Filesystem paths
Secrets
Raw exception.toString()
```

Frontend must show user-friendly messages.

Bad UI:

```text id="0gx3ef"
org.hibernate.exception.ConstraintViolationException: could not execute statement
```

Good UI:

```text id="xmg3rb"
No se pudo guardar la información. Revisa los datos e inténtalo nuevamente.
```

---

## Logging Standards

Logs must help debug without leaking sensitive data.

Allowed logging:

```text id="3a6yr8"
Safe resource IDs
Operation names
High-level success/failure events
Validation failures without sensitive values
Authorization failures without secrets
Request IDs
```

Forbidden logging:

```text id="4xrueq"
Passwords
Tokens
Authorization headers
API keys
Private keys
Full sensitive request bodies
Credit/payment data
Production credentials
Database passwords
Secrets
```

Bad:

```java id="14j9su"
log.info("Authorization header: {}", request.getHeader("Authorization"));
```

Good:

```java id="qxqdhq"
log.warn("Unauthorized access attempt for customerId={}", customerId);
```

---

## Secrets Management Standards

Secrets must not be committed.

Secrets include:

```text id="9ig8av"
JWT secrets
Database passwords
OAuth client secrets
API keys
Private keys
Certificates
Cloud credentials
Service account files
Production credentials
```

Do not commit files such as:

```text id="a9v3lx"
.env
.env.local
application-prod.yml
application-secrets.yml
*.pem
*.key
*.p12
*.jks
credentials.json
service-account.json
```

If a secret is committed:

```text id="s330v3"
1. Stop.
2. Report the exposure.
3. Rotate the secret.
4. Remove it from code.
5. Review Git history risk.
6. Document remediation.
```

Deleting it in a later commit is not enough.

---

## Configuration Standards

Configuration must be environment-aware.

Rules:

* Do not hardcode production secrets.
* Do not hardcode production-only URLs unless intended and public.
* Use placeholders in examples.
* Keep secrets externalized.
* Document required environment variables.
* Keep frontend config public-safe.
* Keep backend secret values out of Git.

Safe example:

```text id="yf9p5m"
JWT_SECRET=<set-in-environment>
DATABASE_PASSWORD=<set-in-secret-manager>
```

Unsafe example:

```text id="tvzw2k"
JWT_SECRET=my-real-production-secret
DATABASE_PASSWORD=real-password
```

---

## CORS Standards

CORS must be reviewed as security-sensitive.

Rules:

* Do not allow all origins in production for authenticated APIs.
* Do not use wildcard origins with credentials.
* Keep allowed origins configurable per environment.
* Document frontend/backend origins.
* Do not open CORS broadly just to fix a local error.
* Review CORS changes before release.

Bad production pattern:

```text id="wfx7tp"
allowedOrigins("*")
allowCredentials(true)
```

---

## CSRF Standards

CSRF must be considered based on authentication type.

If the project uses cookie-based authentication:

```text id="400d7s"
CSRF protection is usually required.
Frontend may need to send CSRF token/header.
Backend must validate CSRF token.
```

If the project uses stateless bearer tokens:

```text id="5eig3m"
CSRF risk is different, but configuration must still be intentional.
```

Do not disable CSRF without understanding the authentication flow.

---

## File Upload Security Standards

File uploads are security-sensitive.

For every upload endpoint, define:

```text id="s2o002"
Who can upload?
Max file size?
Allowed MIME types?
Allowed extensions?
Storage location?
Filename handling?
Virus/malware scanning required?
Response metadata?
Error behavior?
```

Rules:

* Validate file size on backend.
* Validate extension and MIME type.
* Do not trust frontend validation only.
* Do not trust original filename.
* Prevent path traversal.
* Do not expose local storage paths.
* Store files with safe generated names if possible.
* Return safe metadata only.

Danger signs:

```java id="oyv0bj"
file.getOriginalFilename()
Paths.get(userInput)
../
```

---

## File Download Security Standards

File downloads are security-sensitive.

Rules:

* Validate authentication.
* Validate authorization.
* Validate ownership.
* Prevent path traversal.
* Do not expose filesystem paths.
* Use safe `Content-Disposition`.
* Sanitize filenames if returned.
* Return safe error responses.

Do not allow users to download files by passing arbitrary paths.

---

## Dependency Security Standards

Before adding or updating dependencies, check:

```text id="y15564"
Is it necessary?
Is it maintained?
Is it compatible with Angular 21 / Java 21 / Spring Boot?
Does it have known vulnerabilities?
Does it increase frontend bundle risk?
Does it affect backend runtime?
Does it affect CI/CD?
Is there a safer built-in alternative?
```

Backend dependency files:

```text id="2e3j4l"
backend/pom.xml
```

Frontend dependency files:

```text id="wef904"
frontend/package.json
package-lock.json
pnpm-lock.yaml
yarn.lock
```

Do not add dependencies for simple logic.

---

## Database and Query Security Standards

Backend data access must protect against injection and unsafe queries.

Rules:

* Use parameterized queries.
* Avoid string-concatenated SQL.
* Validate sort fields.
* Validate filter fields.
* Limit pagination size.
* Avoid exposing database errors.
* Avoid returning data beyond authorization scope.

Danger pattern:

```java id="537z37"
"SELECT * FROM users WHERE name = '" + name + "'"
```

Use framework-safe query mechanisms and parameters.

---

## Pagination, Filtering, and Sorting Security

Pagination/filter/sort can become security problems.

Rules:

* Validate maximum page size.
* Validate allowed sort fields.
* Validate sort direction.
* Validate filters.
* Avoid exposing unauthorized records through filters.
* Avoid unbounded queries.
* Avoid passing raw frontend field names directly to database queries.

Example allowed sort fields:

```text id="m31i17"
name
createdAt
status
```

Reject unknown sort fields.

---

## Frontend Storage Standards

Treat browser storage as untrusted.

Storage types:

```text id="xqx60w"
localStorage
sessionStorage
IndexedDB
cookies
memory state
```

Rules:

* Do not store secrets unless reviewed.
* Do not store sensitive personal data unless necessary.
* Validate data read from storage.
* Handle invalid JSON safely.
* Clear auth/session data on logout.
* Do not trust roles/permissions from storage as authority.

Backend remains authoritative.

---

## HTML, URL, and Redirect Standards

Redirects and URLs must be safe.

Rules:

* Validate redirect targets.
* Avoid open redirects.
* Do not redirect blindly to query param URLs.
* Validate external links.
* Avoid injecting user input into URLs without encoding.
* Do not expose tokens in URLs.

Danger pattern:

```typescript id="dz2hqq"
window.location.href = route.queryParams['redirect'];
```

Use allowlists or internal route validation where needed.

---

## Security Testing Standards

Security-sensitive backend tests should cover:

```text id="lddo8b"
Unauthenticated request -> 401
Authenticated but unauthorized request -> 403
Authorized request -> success
Ownership violation -> 403 or 404 depending on policy
Validation error -> 400
Sensitive fields absent from response
Safe error format
```

Security-sensitive frontend tests should cover:

```text id="hfpmdz"
Guard redirects
Unauthorized UI hidden or disabled
Interceptor adds auth header only when appropriate
Error normalization
No sensitive output rendered
```

Do not ship security-sensitive changes without tests unless a clear reason is documented.

---

## Git Security Standards

Before commit or release, inspect:

```bash id="5p5ar7"
git status
git diff
git diff --staged
```

Check for:

```text id="sl5qb1"
Secrets
Tokens
Credentials
Logs
Generated files
Local config
Sensitive screenshots
Production URLs/config
Dependency changes
Security config changes
```

Do not use `git add .` blindly.

---

## Release Security Standards

Before release, review:

```text id="bt1zik"
Secrets absent
Environment config safe
Auth behavior tested
Authorization behavior tested
CORS safe
Errors safe
Logs safe
Dependencies reviewed
File operations reviewed
Rollback plan available
```

Security config changes must include:

```text id="x4klsa"
What changed
Why
Risk
Validation
Rollback
```

Use:

```text id="5s8r6l"
.opencode/skills/git-release/SKILL.md
```

for release preparation.

---

## Security Review Checklist

Before approving security-sensitive work, check:

```text id="iaq6bw"
Authentication:
- Is authentication required where needed?
- Are tokens handled safely?

Authorization:
- Is backend authorization enforced?
- Are roles/permissions checked?
- Is ownership validated?

Input:
- Are inputs validated?
- Are filters/sorts bounded?
- Are uploads validated?

Output:
- Are sensitive fields excluded?
- Are errors safe?
- Are logs safe?

Frontend:
- Is unsafe HTML avoided?
- Are guards treated as UX only?
- Is storage handled safely?

Config:
- Are secrets absent?
- Are environment variables documented?
- Is CORS safe?
- Is CSRF considered if relevant?

Dependencies:
- Are new dependencies justified?
- Are dependency risks reviewed?

Tests:
- Are security tests added or updated?
- If not, is the reason documented?

Git/Release:
- Is the diff clean?
- Is rollback considered?
```

---

## Common Anti-Patterns

Avoid:

* Treating frontend guards as real security.
* Trusting user IDs from the client.
* Returning entities with sensitive fields.
* Returning raw exception messages.
* Returning stack traces.
* Logging tokens.
* Committing `.env`.
* Hardcoding secrets.
* Using wildcard CORS in production.
* Disabling CSRF without understanding auth flow.
* Rendering user-controlled HTML.
* Using sanitizer bypass APIs casually.
* Accepting file uploads without validation.
* Using raw SQL string concatenation.
* Allowing arbitrary sort fields.
* Storing sensitive data in local storage without review.
* Adding dependencies without security review.
* Claiming security validation without tests or evidence.

---

## Output Expectations

When security-related work is completed, summarize:

```text id="pmtft1"
Summary
- What security behavior or rule changed.

Affected Areas
- frontend:
- backend:
- api:
- config:
- dependencies:
- release:

Security Review
- Authentication:
- Authorization:
- Validation:
- Error handling:
- Logging:
- Secrets:
- CORS/CSRF:
- File handling:

Tests
- Added/updated:
- Not added because:

Validation
- Commands run:
- If not run, explain why.

Risk
- Low/Medium/High and why.

Rollback
- If applicable.

Suggested Commit
- security(...): ...
- fix(security): ...
- docs(security): ...
```

---

## Final Rule

Security must be enforced where it matters: on the backend, in contracts, in validation, in configuration, and in release review.

If a change could expose data, bypass authorization, leak secrets, enable injection, create XSS, or weaken authentication, stop and address it before merging.
