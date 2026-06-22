# Security Skill

## Purpose

Use this skill when creating, reviewing, refactoring, or testing security-sensitive code in this repository.

This project uses:

* Angular 21 frontend.
* TypeScript.
* Java 21 backend.
* Spring Boot.
* Maven.
* Git.
* Figma-driven UI when applicable.

This skill defines security rules for frontend, backend, API contracts, secrets, logging, validation, authorization, dependencies, and release safety.

Security is not optional polish.
Security must be considered during implementation, review, testing, and release.

---

## When to Use This Skill

Invoke this skill before:

* Handling authentication.
* Handling authorization.
* Adding route guards.
* Adding backend security rules.
* Adding interceptors.
* Handling JWT/tokens.
* Handling passwords.
* Handling roles/permissions.
* Handling user identity.
* Creating file upload/download features.
* Logging request/user data.
* Changing CORS.
* Changing error responses.
* Adding dependencies.
* Reading/writing environment files.
* Touching secrets/config.
* Reviewing PRs before release.

---

## Related Skills

Use with:

| Task                       | Additional Skills                             |
| -------------------------- | --------------------------------------------- |
| Backend security           | `java-21`, `spring-boot`, `junit-5`           |
| Frontend security          | `angular-21`, `typescript`, `angular-testing` |
| API security               | `api-contracts`                               |
| Dependency/security review | `maven`, `git-release`                        |
| Secure refactor            | `tdd`                                         |
| Architecture decision      | `architecture`                                |
| Documentation              | `docs`                                        |

---

## Core Principles

### 1. Backend Enforces Security

Frontend security improves user experience, but backend security is authoritative.

Frontend guards can hide screens.
Backend authorization protects data.

Never rely only on:

* Angular route guards.
* Hidden buttons.
* Disabled UI.
* Frontend validation.
* User role stored in local storage.
* Client-provided user ID.

Backend must validate access.

---

### 2. Never Commit Secrets

Do not commit:

* Passwords.
* API keys.
* Tokens.
* Private keys.
* Certificates.
* Production credentials.
* Database credentials.
* OAuth secrets.
* JWT signing secrets.
* Cloud credentials.

Watch for:

```text
.env
.env.local
application-prod.yml
application-secrets.yml
*.pem
*.key
*.p12
*.jks
*.log
credentials.json
service-account.json
```

If a secret was committed, deleting it later is not enough.
Report the risk and rotate the secret.

---

### 3. Validate on Both Sides

Frontend validation improves UX.
Backend validation protects data.

Do not rely only on Angular forms.

Backend should validate:

* Required fields.
* String length.
* Email format.
* Numeric ranges.
* Allowed enum/status values.
* Ownership rules.
* Permission rules.
* File type/size.
* Business constraints.

---

### 4. Fail Safely

When something fails:

* Do not expose stack traces.
* Do not expose SQL errors.
* Do not expose internal class names.
* Do not expose infrastructure details.
* Do not expose secrets.
* Do not expose whether protected data exists unless safe.

Return predictable, safe errors.

---

## Authentication

Authentication answers:

```text
Who is the user?
```

Rules:

* Use the project’s existing authentication mechanism.
* Do not invent a new auth flow unless requested.
* Do not store passwords in plaintext.
* Do not log credentials.
* Do not log auth headers.
* Do not expose tokens in URLs.
* Do not store long-lived sensitive tokens in unsafe frontend storage.
* Do not trust client-provided identity.

If using JWT:

* Validate signature.
* Validate expiration.
* Validate issuer/audience if applicable.
* Do not parse JWT on backend without validation.
* Do not place sensitive data inside token payload.

---

## Authorization

Authorization answers:

```text
What is the user allowed to do?
```

Backend must enforce:

* Role checks.
* Permission checks.
* Ownership checks.
* Resource access rules.
* Admin-only operations.
* Tenant or organization boundaries if applicable.

Bad:

```text
Frontend hides button, so backend endpoint is safe.
```

Good:

```text
Backend verifies the authenticated user can perform the operation.
```

---

## Angular Security

Angular frontend rules:

* Do not render unsafe HTML.
* Avoid direct DOM manipulation.
* Avoid `innerHTML` unless sanitized and justified.
* Do not bypass Angular sanitization casually.
* Do not use `bypassSecurityTrust...` unless reviewed.
* Do not store secrets in frontend code.
* Do not put tokens in logs.
* Do not expose internal backend errors.
* Do not trust data from route params, query params, local storage, or API responses without handling edge cases.

Danger signs:

```typescript
innerHTML
bypassSecurityTrustHtml
bypassSecurityTrustUrl
document.write
ElementRef.nativeElement.innerHTML
localStorage token misuse
```

If any appear, review carefully.

---

## Spring Boot Security

Backend rules:

* Use Spring Security patterns already present.
* Keep security configuration centralized.
* Do not disable security globally for convenience.
* Do not open endpoints unless intentionally public.
* Do not expose sensitive fields in DTOs.
* Do not log Authorization headers.
* Validate ownership/permissions in service/security layer.
* Use method-level security only if project convention supports it.
* Test protected endpoints.

Public endpoints should be explicit.

Example public endpoints may include:

```text
POST /api/auth/login
GET /api/public/...
```

Everything else should be reviewed.

---

## API Security

Every API contract should define:

```text
Auth required:
Roles/permissions:
Ownership rule:
Request validation:
Sensitive fields:
Error behavior:
Frontend handling:
```

Check:

* Can unauthenticated users access it?
* Can authenticated but unauthorized users access it?
* Can users access other users’ resources?
* Are IDs guessable and protected?
* Are filters validated?
* Are sort fields validated?
* Are error responses safe?

---

## Input Validation

Validate all untrusted input.

Untrusted input includes:

* Request body.
* Query params.
* Path params.
* Headers.
* Uploaded files.
* Local storage values.
* Figma-provided placeholder data if copied.
* Third-party API responses.
* User-generated content.

Backend validation examples:

```java
@NotBlank
@NotNull
@Email
@Size
@Min
@Max
@Positive
@Pattern
```

Frontend validation must match UX expectations, but backend validation is final.

---

## Output Encoding and XSS

Frontend must avoid XSS risk.

Rules:

* Prefer Angular template interpolation.
* Avoid unsafe HTML injection.
* Sanitize any HTML that must be rendered.
* Avoid trusting user-generated HTML.
* Avoid bypass APIs unless reviewed.
* Do not render external URLs without validation.
* Do not use user input to build script/style content.

Bad:

```typescript
this.html = this.sanitizer.bypassSecurityTrustHtml(userInput);
```

Good:

```typescript
// Avoid rendering user-controlled HTML.
// Prefer plain text interpolation.
```

---

## Error Handling

Backend errors should be safe and predictable.

Recommended shape:

```json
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

```text
Stack trace
SQL query
Internal class name
Filesystem path
Secret/config value
Raw exception.toString()
```

Frontend should show user-friendly messages, not raw error objects.

---

## Logging

Logs are useful, but dangerous if careless.

Log:

* Operation identifiers.
* Safe IDs.
* High-level events.
* Validation failures if safe.
* Security-relevant events.
* Failed login attempts if applicable.
* Authorization failures if applicable.

Do not log:

* Passwords.
* Tokens.
* Authorization headers.
* API keys.
* Full request bodies with sensitive data.
* Sensitive personal data.
* Private files.
* Secrets.
* Stack traces for expected business errors unless project convention allows it.

Good:

```java
log.warn("Unauthorized access attempt for customerId={}", customerId);
```

Bad:

```java
log.info("Authorization header: {}", request.getHeader("Authorization"));
```

---

## Secrets Management

Rules:

* Use environment variables or approved secret management.
* Keep secrets out of Git.
* Keep secrets out of logs.
* Keep secrets out of frontend code.
* Rotate leaked secrets.
* Use different secrets per environment.
* Do not share production secrets in local config.
* Do not hardcode credentials in tests.

Safe local examples should use placeholders:

```text
DATABASE_PASSWORD=change-me
JWT_SECRET=local-dev-only
```

---

## CORS

CORS controls which origins can call backend APIs from browsers.

Rules:

* Do not use wildcard CORS for authenticated APIs.
* Do not allow all origins in production.
* Keep environment-specific origins configurable.
* Avoid exposing unnecessary headers.
* Review credentials settings carefully.
* Test frontend/backend integration.

Bad production pattern:

```text
allowedOrigins("*")
allowCredentials(true)
```

---

## CSRF

Review CSRF depending on authentication type.

If using cookie-based authentication:

* CSRF protection usually matters.
* Review Spring Security CSRF configuration.
* Ensure frontend sends required token/header if applicable.

If using stateless bearer tokens:

* CSRF risk differs, but configuration must still be intentional.

Do not disable CSRF without understanding authentication flow.

---

## File Upload Security

For uploads:

* Validate file size.
* Validate MIME type.
* Validate extension.
* Do not trust client-provided MIME type alone.
* Store files safely.
* Do not expose local filesystem paths.
* Rename files safely.
* Prevent path traversal.
* Scan files if project requires it.
* Restrict who can upload.
* Return safe metadata only.

Danger signs:

```java
file.getOriginalFilename()
Paths.get(userInput)
../
```

---

## File Download Security

For downloads:

* Validate authorization.
* Validate ownership.
* Prevent path traversal.
* Do not expose internal storage paths.
* Use safe content disposition.
* Avoid reflecting raw filenames without sanitization.
* Return safe errors.

---

## Dependency Security

Before adding or updating dependencies:

* Confirm it is needed.
* Confirm it is maintained.
* Confirm compatibility.
* Check for known vulnerabilities if tooling exists.
* Avoid abandoned libraries.
* Avoid unnecessary transitive risk.
* Prefer framework-supported libraries.

Backend:

```text
pom.xml
```

Frontend:

```text
package.json
package-lock.json
pnpm-lock.yaml
yarn.lock
```

Do not add a dependency for simple code.

---

## Environment Files

Frontend environment files must not contain secrets.

Backend config files must not contain production secrets.

Review:

```text
frontend/src/environments/
backend/src/main/resources/application*.yml
backend/src/main/resources/application*.properties
```

Safe values:

* Public API base URL.
* Feature flags.
* Public environment name.

Unsafe values:

* DB password.
* JWT secret.
* Private API key.
* OAuth client secret.
* Cloud secret.

---

## Security Testing

Backend tests should cover:

* Unauthenticated request.
* Unauthorized role.
* Authorized request.
* Ownership rule.
* Validation error.
* Safe error response.
* Sensitive fields excluded.

Frontend tests should cover:

* Guard redirects.
* UI hidden for unauthorized users.
* Interceptor adds auth header safely.
* Error normalization.
* Sensitive data not displayed.

Security-sensitive changes should not ship without tests or a documented reason.

---

## Git and Release Security

Before commit or release:

```bash
git status
git diff
git diff --staged
```

Check for:

* Secrets.
* Config files.
* Logs.
* Generated files.
* Build artifacts.
* Sensitive screenshots.
* Dependency changes.
* Security config changes.

If security config changed, PR notes must explain:

```text
What changed:
Why:
Risk:
Validation:
Rollback:
```

---

## Common Anti-Patterns

Avoid:

* Trusting frontend guards as security.
* Disabling backend security to make development easier.
* Committing `.env`.
* Logging tokens.
* Returning stack traces to frontend.
* Exposing JPA entities with sensitive fields.
* Using `any` around auth/session data.
* Rendering user-controlled HTML.
* Using `bypassSecurityTrust...` casually.
* Allowing wildcard CORS in production.
* Accepting file uploads without validation.
* Adding dependencies without review.
* Showing raw backend errors to users.
* Hardcoding secrets in tests.
* Relying only on frontend validation.

---

## Security Review Checklist

Before approving security-sensitive work:

* Are secrets absent?
* Is backend authorization enforced?
* Are frontend guards only UX?
* Are inputs validated?
* Are errors safe?
* Are logs safe?
* Are sensitive fields excluded?
* Are dependencies justified?
* Is CORS safe?
* Is CSRF considered if relevant?
* Are file uploads/downloads safe if present?
* Are tests added or updated?
* Is release risk documented?

---

## Output Expectations

When completing security work, summarize:

```text
Summary
- What security-relevant behavior changed.

Affected Areas
- backend:
- frontend:
- api:
- config:
- dependencies:

Security Notes
- Auth:
- Authorization:
- Validation:
- Secrets:
- Logging:
- Error handling:

Validation
- Tests/build commands run.
- If not run, explain why.

Risk
- Low/Medium/High and why.

Suggested Commit
- security(...): ...
- fix(security): ...
```

---

## Final Rule

Act like a senior application security reviewer.

Security must be practical, specific, and enforceable.
Do not create fear, but do not ignore risk.
If something could leak data, bypass authorization, expose secrets, or create XSS/injection risk, stop and address it before release.
