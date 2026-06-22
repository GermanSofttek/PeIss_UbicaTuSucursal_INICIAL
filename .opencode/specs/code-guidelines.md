# Code Guidelines

## Purpose

This document defines general coding standards for this repository.

These guidelines apply to:

* `frontend/` Angular 21 code.
* `backend/` Java 21 and Spring Boot code.
* API contracts between frontend and backend.
* Tests.
* Configuration.
* Documentation.
* OpenCode-generated changes.

These rules are project-wide.
They should be followed even when a more specific skill is not explicitly invoked.

---

## Project Stack

This repository uses:

```text
Frontend:
- Angular 21
- TypeScript
- Angular forms
- Angular routing
- Angular services
- Figma Dev MCP for UI interpretation

Backend:
- Java 21
- Spring Boot
- Maven
- JUnit 5
- Mockito when needed

Process:
- Git
- OpenCode agents
- OpenCode skills
- Project specs
```

---

## Core Rule

Write code that is:

* Clear.
* Typed.
* Testable.
* Secure.
* Small enough to review.
* Aligned with the existing project structure.
* Safe to change later.

Do not write clever code when simple code solves the problem.

---

## Before Changing Code

Before modifying code, inspect:

```text
1. Existing folder structure.
2. Existing naming patterns.
3. Existing component/service/controller patterns.
4. Existing tests.
5. Existing API contracts.
6. Existing error handling.
7. Existing validation rules.
8. Existing security rules.
```

Do not introduce a new pattern unless there is a clear reason.

Consistency beats personal preference.

---

## General Coding Principles

### Keep Changes Scoped

A change should solve the requested problem.

Avoid mixing:

* Feature work.
* Refactor.
* Formatting.
* Dependency updates.
* Test migration.
* Architecture restructuring.

If multiple kinds of work are needed, separate them into logical commits or clearly document why they belong together.

---

### Prefer Readability

Good code should be understandable without excessive explanation.

Prefer:

```text
Clear names.
Small functions.
Direct control flow.
Explicit types.
Simple data structures.
```

Avoid:

```text
Unnecessary abstraction.
Deep nesting.
Overly generic helpers.
Magic values.
Clever one-liners.
```

---

### Use Existing Patterns

If the project already has a convention, follow it.

Examples:

* Existing Angular component structure.
* Existing Spring Boot package structure.
* Existing DTO naming.
* Existing error format.
* Existing test style.
* Existing build commands.

Do not rewrite the project around a new personal preference.

---

## Naming Guidelines

### General Naming

Use names that explain purpose.

Good:

```text
CustomerSearchService
CustomerResponse
CreateCustomerRequest
customer-list-page.component.ts
findActiveCustomers
isLoading
hasResults
```

Bad:

```text
DataService
Helper
Manager
Thing
doStuff
process
x
tmp
```

---

### Boolean Names

Boolean names should read like true/false statements.

Good:

```text
isLoading
isActive
hasError
canSubmit
shouldRetry
```

Bad:

```text
loading
active
error
submit
retry
```

---

### Method Names

Methods should describe action.

Good:

```text
findCustomerById
createCustomer
validateSearchRadius
mapToResponse
handleApiError
```

Bad:

```text
customer
execute
doIt
processData
handle
```

---

### File Names

Use project conventions.

Frontend files should generally use kebab-case:

```text
customer-list-page.component.ts
customer.service.ts
customer-response.model.ts
auth.interceptor.ts
```

Backend Java classes should use PascalCase:

```text
CustomerController.java
CustomerService.java
CustomerRepository.java
CustomerResponse.java
CreateCustomerRequest.java
```

---

## Folder Structure Guidelines

### Root

Expected high-level structure:

```text
/
├── AGENTS.md
├── backend/
├── frontend/
└── .opencode/
    ├── agents/
    ├── skills/
    └── specs/
```

Do not place backend code in `frontend/`.
Do not place frontend code in `backend/`.
Do not place project specs inside individual feature folders unless feature-specific.

---

### Backend

Expected backend structure:

```text
backend/src/main/java/<base-package>/
├── config/
├── controller/
├── service/
├── repository/
├── domain/
├── entity/
├── dto/
├── mapper/
├── exception/
├── validation/
└── security/
```

Follow the actual existing structure if different.

---

### Frontend

Expected frontend structure:

```text
frontend/src/app/
├── core/
├── shared/
├── features/
├── app.config.ts
├── app.routes.ts
└── app.component.ts
```

Feature example:

```text
frontend/src/app/features/customers/
├── pages/
├── components/
├── services/
├── models/
└── customers.routes.ts
```

---

## Backend Guidelines

### Controllers

Controllers should handle HTTP only.

Controllers may:

* Define routes.
* Receive requests.
* Validate DTOs.
* Delegate to services.
* Return response DTOs.
* Set status codes.

Controllers must not:

* Contain business logic.
* Query repositories directly.
* Return entities directly.
* Build complex responses manually.
* Handle every exception locally.

---

### Services

Services should contain business logic.

Services may:

* Apply business rules.
* Coordinate repositories.
* Manage transactions.
* Call mappers.
* Throw domain exceptions.
* Coordinate integrations.

Services must not:

* Return `ResponseEntity`.
* Know frontend details.
* Parse raw HTTP request details.
* Mix unrelated use cases.
* Become huge generic classes.

---

### Repositories

Repositories should handle persistence only.

Repositories may:

* Use Spring Data methods.
* Define custom queries.
* Return entities.
* Return projections if project convention supports it.

Repositories must not:

* Apply HTTP logic.
* Decide status codes.
* Contain business policy.
* Return API response DTOs unless intentionally using projections.

---

### DTOs

Use DTOs at API boundaries.

Recommended naming:

```text
CreateCustomerRequest
UpdateCustomerRequest
CustomerResponse
CustomerSearchResponse
ApiErrorResponse
PageResponse
```

Do not expose JPA entities directly through REST APIs.

---

### Mappers

Use mappers when converting between:

```text
Entity -> Response DTO
Request DTO -> Entity
Domain object -> DTO
```

Mappers should not contain business rules.

Business decisions belong in services.

---

### Exceptions

Use meaningful exceptions.

Good:

```text
CustomerNotFoundException
DuplicateEmailException
UnauthorizedOperationException
InvalidSearchRadiusException
```

Avoid:

```text
RuntimeException
Exception
ErrorException
SomethingWentWrongException
```

Use centralized exception handling when possible.

---

## Java Guidelines

### Use Java 21 Clearly

Use Java 21 features when they improve readability.

Acceptable:

* Records for DTOs.
* Switch expressions.
* Pattern matching where useful.
* Sealed types when modeling closed hierarchies.
* Text blocks for readable test JSON.

Do not use advanced features just to show off.

---

### Prefer Constructor Injection

Use constructor injection for dependencies.

Good:

```java
@Service
public class CustomerService {

    private final CustomerRepository customerRepository;

    public CustomerService(CustomerRepository customerRepository) {
        this.customerRepository = customerRepository;
    }
}
```

Avoid field injection:

```java
@Autowired
private CustomerRepository customerRepository;
```

---

### Null Handling

Avoid returning null when a clearer option exists.

Use:

* `Optional<T>` for possible absence in internal backend logic.
* Empty collections instead of null collections.
* Validation annotations for required request fields.
* Clear exceptions when data must exist.

Do not overuse `Optional` in DTO fields.

---

### Collections

Prefer empty collections over null.

Good:

```java
return List.of();
```

Bad:

```java
return null;
```

---

### Money and Precision

Use `BigDecimal` for money or high-precision numeric values.

Do not use `double` or `float` for money.

---

### Date and Time

Prefer Java Time API:

```text
Instant
LocalDate
LocalDateTime
OffsetDateTime
ZonedDateTime
```

Avoid legacy date classes unless required by existing APIs.

Be explicit about timezone expectations in API contracts.

---

## Frontend Guidelines

### Components

Components should be focused.

A component may:

* Render UI.
* Receive inputs.
* Emit outputs.
* Handle local UI state.
* Coordinate simple user interactions.

A component should not:

* Contain raw HTTP logic.
* Contain large business rules.
* Know backend implementation details.
* Become a thousand-line page.
* Use `any` for API data.

---

### Pages vs Components

Use page components for route-level screens.

Use feature components for parts of a feature screen.

Use shared components only for real reuse.

Do not move a component to `shared/` just because it might be reused someday.

---

### Services

Frontend services should handle:

* HTTP calls.
* Shared state.
* Browser APIs.
* Feature-level data access.
* Mapping when needed.

Components should call typed services, not raw `HttpClient` everywhere.

---

### TypeScript Types

Avoid `any`.

Use:

```typescript
interface
type
literal unions
readonly where helpful
unknown for unknown errors
```

Bad:

```typescript
const response: any = await apiCall();
```

Good:

```typescript
const response: CustomerResponse = await apiCall();
```

If data comes from backend, define a TypeScript model.

---

### API Models

Keep request and response types explicit.

Example:

```typescript
export interface CreateCustomerRequest {
  name: string;
  email: string;
}

export interface CustomerResponse {
  id: number;
  name: string;
  email: string;
  active: boolean;
}
```

Do not use the same type for request and response unless the shapes are truly identical.

---

### Forms

Forms should be typed and validated.

Frontend validation should match backend validation where practical.

Remember:

```text
Frontend validation = user experience.
Backend validation = authority.
```

Do not rely only on frontend validation.

---

### Angular Templates

Templates should be readable.

Avoid:

* Complex logic in templates.
* Deep nested conditions.
* Long inline expressions.
* Repeated blocks that should be components.

Use component methods or computed state carefully when it improves clarity.

---

### Signals and Observables

Use signals for local/component state when appropriate.

Use Observables for async streams, HTTP flows, and existing Angular patterns.

Do not mix signals and Observables randomly.

Follow the project’s existing approach.

---

## API Contract Guidelines

An API contract includes:

```text
Method
Path
Path params
Query params
Request body
Response body
Success status
Error statuses
Validation rules
Auth requirements
Pagination/filter/sort behavior
```

Backend DTOs and frontend TypeScript models must match.

If the backend changes, check frontend consumers.

If the frontend changes, check backend contracts.

Use `api-contracts` skill for detailed API work.

---

## Error Handling Guidelines

### Backend Errors

Backend errors should be predictable and safe.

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

Do not expose:

```text
Stack traces
SQL queries
Internal class names
Filesystem paths
Secrets
Raw exception strings
```

---

### Frontend Errors

Frontend should:

* Normalize API errors.
* Show user-friendly messages.
* Handle loading states.
* Handle empty states.
* Handle error states.
* Avoid showing raw backend objects.

Do not show stack traces or internal backend messages to users.

---

## Validation Guidelines

Validation should exist where it matters.

Backend validation:

* Required fields.
* Length.
* Format.
* Numeric ranges.
* Allowed values.
* Business rules.
* Ownership/security rules.

Frontend validation:

* Required fields.
* Basic format.
* UX-friendly messages.
* Submit prevention where appropriate.
* Backend field error mapping.

Validation rules should not contradict each other.

---

## Logging Guidelines

Logs should help debug without leaking sensitive data.

Log:

* Safe IDs.
* Operation names.
* High-level events.
* Safe validation failures.
* Security-relevant events when appropriate.

Do not log:

* Passwords.
* Tokens.
* Authorization headers.
* API keys.
* Full sensitive request bodies.
* Private user data.
* Secrets.
* Production credentials.

Bad:

```java
log.info("Authorization: {}", request.getHeader("Authorization"));
```

Good:

```java
log.warn("Unauthorized access attempt for customerId={}", customerId);
```

---

## Security Guidelines

Security must be considered in every meaningful change.

Rules:

* Backend enforces security.
* Frontend guards improve UX only.
* Never commit secrets.
* Validate all untrusted input.
* Do not expose sensitive DTO fields.
* Do not render unsafe HTML.
* Do not log tokens.
* Do not disable security casually.
* Do not allow broad CORS in production without review.
* Review file upload/download features carefully.

Use `security` skill for security-sensitive work.

---

## Dependency Guidelines

Before adding a dependency, ask:

```text
Is it necessary?
Is it already available?
Is it maintained?
Is it compatible with the stack?
Does it affect security?
Does it affect bundle size?
Does it affect build time?
Does it affect deployment?
```

Backend dependency changes affect:

```text
backend/pom.xml
```

Frontend dependency changes affect:

```text
frontend/package.json
lockfiles
```

Do not add dependencies for simple logic.

---

## Testing Guidelines

Meaningful behavior changes should include tests.

Backend tests may include:

* Service unit tests.
* Controller contract tests.
* Repository tests.
* Mapper tests.
* Validation tests.
* Security tests.

Frontend tests may include:

* Component tests.
* Form tests.
* HTTP service tests.
* Guard tests.
* Interceptor tests.
* Pipe/directive tests.

Do not add tests that only assert that something exists.

Weak:

```typescript
expect(component).toBeTruthy();
```

Better:

```typescript
expect(fixture.nativeElement.textContent).toContain('No results found');
```

Use `tdd`, `junit-5`, and `angular-testing` skills for detailed test work.

---

## Figma Guidelines

When implementing UI from Figma:

* Use `Figma Dev MCP`.
* Identify exact file/page/frame/node if available.
* Translate Figma into maintainable Angular.
* Do not copy every Figma layer into a component.
* Reuse project components where appropriate.
* Preserve key layout, copy, states, and interactions.
* Test user-visible behavior.
* Document known differences.

Use `figma-ui` skill for UI implementation.

---

## Comment Guidelines

Comments should explain why, not repeat what.

Good:

```typescript
// Backend returns distance in meters, but UI displays kilometers.
```

Bad:

```typescript
// Add one to index
index++;
```

Use comments when:

* Business rule is not obvious.
* Security reason exists.
* Workaround exists.
* External system constraint exists.
* A future developer might incorrectly simplify the code.

Do not use comments to hide unclear code.
Improve the code first when possible.

---

## Configuration Guidelines

Configuration should be environment-aware.

Do not hardcode:

* Production URLs.
* Passwords.
* Tokens.
* Secrets.
* Environment-specific behavior.

Document new environment variables.

Use placeholders for sensitive values:

```text
JWT_SECRET=<set-in-environment>
DATABASE_PASSWORD=<set-in-secret-manager>
```

Do not commit real secrets.

---

## Formatting Guidelines

Follow existing formatting.

Do not reformat unrelated files.

Avoid formatting-only changes mixed with feature work.

If a formatter exists, use the project formatter.

If there is no formatter, preserve local style.

---

## Build and Validation Commands

Use commands that exist in the project.

Backend common commands:

```bash
cd backend
./mvnw test
./mvnw clean verify
```

Fallback if Maven wrapper is not available:

```bash
cd backend
mvn test
mvn clean verify
```

Frontend common commands:

```bash
cd frontend
npm run test
npm run build
npm run lint
```

Only claim validation passed if the commands were actually run.

---

## Git Guidelines

Before commit:

```bash
git status
git diff
git diff --staged
```

Check:

* No secrets.
* No unrelated files.
* No generated files unless intentional.
* Tests included where needed.
* Commit message is clear.

Use conventional commits:

```text
feat(frontend): add customer search screen
feat(backend): add customer search endpoint
fix(api): align customer response fields
test(frontend): cover customer form validation
docs(specs): add code guidelines
```

Use `git-release` skill for release-related work.

---

## Documentation Guidelines

Update documentation when:

* Setup changes.
* Commands change.
* API contracts change.
* Architecture changes.
* Security assumptions change.
* Figma workflow changes.
* Release/deploy behavior changes.

Do not document imaginary behavior.

Documentation must match the actual code.

Use `docs` skill for documentation work.

---

## Definition of Done

A change is done when:

```text
1. The requested behavior is implemented.
2. Code follows existing project structure.
3. Backend/frontend contracts are aligned if applicable.
4. Validation and errors are handled.
5. Security impact is considered.
6. Tests are added or updated when meaningful.
7. Relevant commands were run or skipped with explanation.
8. No secrets or accidental files are included.
9. Documentation is updated when needed.
10. The result can be reviewed clearly.
```

---

## Review Checklist

Before finishing code work, check:

* Is the change scoped?
* Did you follow existing patterns?
* Are names clear?
* Is backend layered correctly?
* Is frontend structured correctly?
* Are API contracts aligned?
* Are DTOs/types explicit?
* Is `any` avoided?
* Are errors handled?
* Are validations consistent?
* Are logs safe?
* Are secrets excluded?
* Are dependencies justified?
* Are tests meaningful?
* Were validation commands run?
* Is documentation needed?
* Is the suggested commit clear?

---

## Common Anti-Patterns

Avoid:

* Large unrelated changes.
* Clever code that is hard to read.
* New architecture for a small task.
* Business logic in controllers.
* Raw HTTP calls scattered across Angular components.
* Returning entities directly from APIs.
* Using `any` for API data.
* Hiding security only in frontend.
* Logging secrets or tokens.
* Showing raw backend errors to users.
* Adding dependencies without reason.
* Deleting failing tests.
* Claiming tests passed without running them.
* Reformatting unrelated files.
* Copying Figma layers directly into Angular structure.
* Creating shared components before real reuse exists.
* Committing generated files or local config.

---

## Output Expectations

When completing code work, summarize:

```text
Summary
- What changed.

Files Changed
- path: purpose.

Backend
- Controllers/services/DTOs/tests affected, if applicable.

Frontend
- Components/services/models/tests affected, if applicable.

API Contract
- None, or describe method/path/request/response/status/error changes.

Validation
- Commands run:
- Result:
- If not run, explain why.

Security
- Any security-sensitive impact.

Risk
- Low/Medium/High and why.

Suggested Commit
- feat(...): ...
- fix(...): ...
- test(...): ...
- docs(...): ...
```

---

## Final Rule

Write code as if another developer must safely change it next month.

Simple, typed, tested, secure, and consistent beats clever, broad, fragile, or undocumented.
