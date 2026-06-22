# Development Specification

## Purpose

This document defines the standard development workflow for this repository.

It applies to:

* Backend development in `backend/`.
* Frontend development in `frontend/`.
* Full-stack features.
* Bug fixes.
* Refactors.
* Tests.
* API contract changes.
* Figma-driven UI work.
* OpenCode-generated implementation work.

This file explains how work should move from requirement to implementation, validation, and delivery.

For specific technical guidance, use the relevant skill in:

```text id="nr2pvx"
.opencode/skills/
```

---

## Project Stack

```text id="dgg8wf"
Frontend:
- Angular 21
- TypeScript
- Angular routing
- Angular forms
- Angular services
- Angular tests

Backend:
- Java 21
- Spring Boot
- Maven
- JUnit 5
- Mockito when needed

Design:
- Figma
- Figma Dev MCP

Process:
- Git
- OpenCode agents
- OpenCode skills
- Project specs
```

---

## Development Principles

### 1. Understand Before Editing

Before changing code, understand:

```text id="hql8lv"
What is being requested?
What files are affected?
What current behavior exists?
What expected behavior is needed?
What tests already exist?
What API contracts are involved?
What security risks exist?
```

Do not edit code blindly.

---

### 2. Make Small, Reviewable Changes

Prefer small, focused changes.

Avoid mixing unrelated work in the same change.

If multiple types of changes are required, separate them logically.

---

### 3. Follow Existing Patterns

Before adding new patterns, inspect current ones.

Check:

```text id="cwaizw"
backend/src/
frontend/src/
existing tests
existing services
existing components
existing controllers
existing DTOs
existing API calls
existing error handling
```

Consistency is part of quality.

---

### 4. Validate Meaningful Work

A meaningful code change should usually include:

```text id="b0u1jf"
Tests added or updated
Build/test command run
API contract checked
Security impact checked
Documentation updated when needed
```

If validation cannot be run, explain why.

Do not claim something passed unless it was actually run.

---

## Standard Development Workflow

Use this workflow for most tasks:

```text id="lcjfh8"
1. Read the requirement.
2. Identify affected area: backend, frontend, full stack, docs, config, tests.
3. Inspect existing code and patterns.
4. Identify relevant skills/specs.
5. Plan the smallest safe change.
6. Add or update tests when behavior changes.
7. Implement the change.
8. Validate locally with relevant commands.
9. Review diff for scope, secrets, and accidental files.
10. Summarize changes, validation, risk, and suggested commit.
```

---

## Work Classification

Classify work before starting.

### Backend Work

Examples:

```text id="qfy605"
New endpoint
Service rule
Repository query
DTO change
Mapper change
Validation change
Error handling
Security rule
Maven dependency
```

Use:

```text id="imarmv"
spring-boot
java-21
maven
junit-5
api-contracts
security
tdd
```

---

### Frontend Work

Examples:

```text id="l4s0nr"
New page
Component change
Form behavior
Angular service
Route change
Guard
Interceptor
State handling
Figma UI implementation
```

Use:

```text id="if6ao4"
angular-21
typescript
angular-testing
figma-ui
api-contracts
security
tdd
```

---

### Full-Stack Work

Examples:

```text id="h30nk5"
Angular screen consuming new Spring Boot endpoint
DTO and TypeScript model alignment
Search/filter/pagination feature
Backend validation shown in frontend form
Error format consumed by UI
```

Use:

```text id="xdrdis"
api-contracts
spring-boot
angular-21
typescript
junit-5
angular-testing
tdd
security
```

---

### Process Work

Examples:

```text id="ox35cq"
Git branch
Commit
PR
Release
Deploy notes
Rollback
Changelog
Documentation
```

Use:

```text id="rwth3i"
git-release
docs
architecture
security
```

---

## Backend Development Workflow

For backend changes:

```text id="bj9fli"
1. Inspect backend package structure.
2. Identify controller/service/repository/DTO/mapper affected.
3. Check existing tests.
4. Confirm API contract impact.
5. Add or update tests.
6. Implement the smallest safe change.
7. Run backend validation.
8. Review logs, errors, and security impact.
```

---

## Backend Implementation Rules

### Controllers

Controllers should:

* Define HTTP endpoints.
* Receive request DTOs.
* Validate inputs.
* Delegate to services.
* Return response DTOs.
* Use correct status codes.

Controllers should not:

* Contain business logic.
* Query repositories directly.
* Return entities.
* Handle all exceptions locally.
* Know frontend implementation details.

---

### Services

Services should:

* Own business logic.
* Coordinate repositories.
* Manage transactions.
* Throw business exceptions.
* Use mappers.
* Stay testable.

Services should not:

* Return `ResponseEntity`.
* Parse raw HTTP details.
* Become generic catch-all classes.
* Mix unrelated features.

---

### Repositories

Repositories should:

* Handle data access.
* Use Spring Data conventions.
* Keep query logic focused.

Repositories should not:

* Own business rules.
* Decide HTTP status codes.
* Return API DTOs casually.
* Leak persistence complexity upward unnecessarily.

---

### DTOs and Mappers

Use DTOs at API boundaries.

Use mappers when converting between:

```text id="tnavck"
Request DTO -> Entity/domain object
Entity/domain object -> Response DTO
```

Do not expose JPA entities directly from controllers.

---

## Backend Validation Commands

Use commands that exist in the project.

Common commands:

```bash id="fmsgdf"
cd backend
./mvnw test
./mvnw clean verify
```

Fallback when Maven wrapper is not available:

```bash id="ar344e"
cd backend
mvn test
mvn clean verify
```

Targeted test example:

```bash id="t1a4le"
cd backend
./mvnw -Dtest=CustomerServiceTest test
```

Do not claim backend validation passed unless it ran.

---

## Frontend Development Workflow

For frontend changes:

```text id="k65nqc"
1. Inspect frontend feature structure.
2. Identify page/component/service/model affected.
3. Check existing tests.
4. Confirm API contract impact.
5. If Figma-driven, inspect Figma through Figma Dev MCP.
6. Add or update tests.
7. Implement the smallest safe change.
8. Run frontend validation.
9. Review accessibility, error states, and responsive behavior when relevant.
```

---

## Frontend Implementation Rules

### Components

Components should:

* Render UI.
* Receive inputs.
* Emit outputs.
* Manage local UI state.
* Handle simple interactions.

Components should not:

* Call raw HTTP repeatedly.
* Contain large business logic.
* Use `any` for backend data.
* Become overly large.
* Duplicate service behavior.

---

### Services

Services should:

* Own HTTP calls.
* Expose typed methods.
* Normalize API responses when needed.
* Manage shared feature state when needed.

Example:

```typescript id="wtfd3h"
getCustomers(request: CustomerSearchRequest): Observable<PageResponse<CustomerResponse>>
```

Avoid:

```typescript id="ey5gk6"
getData(params: any): Observable<any>
```

---

### Models

Use typed request and response models.

Example:

```typescript id="m0l82q"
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

Do not use `any` to avoid contract work.

---

### Forms

Forms should:

* Be typed where possible.
* Match backend validation where practical.
* Show useful validation messages.
* Prevent invalid submission where appropriate.
* Handle backend field errors.

Frontend validation is UX.
Backend validation is authoritative.

---

## Frontend Validation Commands

Use commands from `frontend/package.json`.

Common commands:

```bash id="r3zkgx"
cd frontend
npm run test
npm run build
npm run lint
```

If Angular CLI is used directly:

```bash id="uichz3"
cd frontend
ng test
ng build
```

Prefer npm scripts when they exist.

Do not claim frontend validation passed unless it ran.

---

## Full-Stack Development Workflow

For full-stack changes:

```text id="otj6c2"
1. Define API contract first.
2. Implement or update backend DTO/controller/service.
3. Add backend controller/service tests.
4. Update frontend TypeScript models.
5. Update Angular service.
6. Add frontend HTTP service tests.
7. Update components/forms consuming the service.
8. Validate backend and frontend.
9. Document contract changes when needed.
```

---

## API Contract Development Rules

Every API change must check:

```text id="tbfdvg"
Method
Path
Request DTO
Response DTO
Status codes
Error response
Validation rules
Auth requirements
Pagination/filter/sort
Frontend service
TypeScript models
Components/forms affected
```

If backend DTOs and frontend models disagree, the feature is not done.

Use:

```text id="c2godc"
.opencode/skills/api-contracts/SKILL.md
.opencode/specs/api-contracts.md
```

---

## Figma-Driven Development Workflow

When implementing from Figma:

```text id="z3odf6"
1. Identify the exact Figma file/page/frame/node.
2. Use Figma Dev MCP.
3. Extract layout, copy, states, components, variants, and interactions.
4. Map Figma to Angular page/component structure.
5. Reuse existing components where appropriate.
6. Implement behavior with typed data.
7. Add tests for user-visible behavior.
8. Document known differences if any.
```

Do not create one Angular component per Figma layer.

Do not blindly copy Figma CSS if it makes the app hard to maintain.

---

## Test-Driven Development

For behavior changes, prefer a test-supported workflow.

Recommended flow:

```text id="h9uif4"
1. Inspect existing tests.
2. Add or update a test for expected behavior.
3. Confirm failure when practical.
4. Implement the smallest correct change.
5. Run relevant tests.
6. Refactor only after tests pass.
```

Use:

```text id="l5c60d"
.opencode/skills/tdd/SKILL.md
```

---

## Bug Fix Workflow

For bugs:

```text id="yrzpq5"
1. Reproduce or identify the failing behavior.
2. Search for existing tests.
3. Add a regression test when meaningful.
4. Fix the smallest amount of code.
5. Run targeted tests.
6. Run broader validation if risk is medium/high.
7. Document what caused the bug and how it was fixed.
```

Do not fix silently without a test unless it is genuinely impractical.

---

## Refactor Workflow

For refactors:

```text id="iw8td0"
1. Identify behavior that must remain unchanged.
2. Check existing tests.
3. Add characterization tests if coverage is weak.
4. Refactor in small steps.
5. Avoid behavior changes unless explicit.
6. Run tests after meaningful steps.
7. Summarize why the refactor is safe.
```

Do not combine a large refactor with unrelated feature work.

---

## Documentation Workflow

Update documentation when:

```text id="zquvsi"
Setup changes.
Commands change.
API contracts change.
Architecture changes.
Security assumptions change.
Figma workflow changes.
Release/deploy process changes.
```

Use:

```text id="di84hm"
.opencode/skills/docs/SKILL.md
```

Documentation must match actual code and commands.

---

## Security Review During Development

Every meaningful change should consider security.

Check:

```text id="j1d2jc"
Does this expose data?
Does this change authorization?
Does this use user input?
Does this handle secrets?
Does this log sensitive data?
Does this render HTML?
Does this upload/download files?
Does this change CORS?
Does this add a dependency?
```

Use:

```text id="vma53q"
.opencode/skills/security/SKILL.md
.opencode/specs/security.md
```

for security-sensitive changes.

---

## Dependency Change Workflow

Before adding or updating dependencies:

```text id="glxz0a"
1. Confirm the dependency is necessary.
2. Check if existing tools already solve the problem.
3. Check compatibility with project stack.
4. Check security and maintenance risk.
5. Update lockfile correctly if frontend dependency.
6. Run build/tests.
7. Document why the dependency is needed.
```

Backend dependency file:

```text id="rb7qj5"
backend/pom.xml
```

Frontend dependency files:

```text id="sm9fbi"
frontend/package.json
package-lock.json / pnpm-lock.yaml / yarn.lock
```

Do not add dependencies for simple logic.

---

## Configuration Change Workflow

For config changes:

```text id="qmns0h"
1. Identify affected environment.
2. Confirm no secrets are committed.
3. Document new variables.
4. Update examples with placeholders only.
5. Validate local build/run behavior.
6. Document release impact if needed.
```

Do not hardcode production credentials, URLs, or secrets.

---

## Git Workflow

Before committing:

```bash id="sx7tvb"
git status
git diff
git diff --staged
```

Check:

```text id="idyntd"
No secrets.
No unrelated files.
No generated files unless intentional.
Tests added/updated where needed.
Validation documented.
Commit message is clear.
```

Use conventional commits:

```text id="dzutcn"
feat(frontend): add customer search page
feat(backend): add customer search endpoint
fix(api): align customer response contract
test(frontend): cover customer form validation
docs(specs): add development workflow
```

Use:

```text id="klh9xc"
.opencode/skills/git-release/SKILL.md
```

for Git/release work.

---

## Development Validation Matrix

Use this as a guide.

| Change Type           | Backend Validation             | Frontend Validation                 | Other                            |
| --------------------- | ------------------------------ | ----------------------------------- | -------------------------------- |
| Backend service logic | `./mvnw test`                  | N/A                                 | Service tests                    |
| Backend API endpoint  | `./mvnw test` / `clean verify` | HTTP service tests if consumed      | API contract review              |
| Frontend component    | N/A                            | `npm run test` / `npm run build`    | Figma/accessibility review if UI |
| Frontend service      | N/A                            | `npm run test`                      | API contract review              |
| Full-stack feature    | `./mvnw test`                  | `npm run test` / `npm run build`    | Contract + security              |
| Docs only             | N/A                            | N/A                                 | Check paths/commands             |
| Dependency change     | Build/test                     | Build/test                          | Security/release review          |
| Security change       | Security tests                 | Guard/interceptor tests if relevant | Security review                  |
| Refactor              | Relevant tests                 | Relevant tests                      | Scope review                     |

Use actual project commands.

---

## Definition of Ready

A task is ready to implement when:

```text id="e6mgyg"
1. Expected behavior is clear.
2. Affected area is known.
3. Existing patterns can be inspected.
4. API contract impact is known or can be determined.
5. Figma source is identified if UI-driven.
6. Security risk is understood.
7. Validation approach is known.
```

If some information is missing, make a reasonable, clearly stated assumption and proceed with the safest scope.

---

## Definition of Done

A development task is done when:

```text id="u2q465"
1. Requested behavior is implemented.
2. Existing project structure is respected.
3. Code is typed and readable.
4. Backend/frontend contracts are aligned.
5. Validation and error handling are covered.
6. Security impact is considered.
7. Tests are added/updated when meaningful.
8. Relevant commands are run or skipped with explanation.
9. Documentation is updated when needed.
10. Git diff is reviewed for accidental files/secrets.
11. Risk is documented.
12. Suggested commit is provided.
```

---

## Common Anti-Patterns

Avoid:

* Coding before understanding current behavior.
* Making broad changes for a narrow task.
* Mixing refactor with feature work.
* Creating new patterns without checking existing ones.
* Adding dependencies without justification.
* Changing API contracts without frontend updates.
* Using `any` for backend API data.
* Returning backend entities directly.
* Placing business logic in controllers.
* Calling raw HTTP directly from many components.
* Skipping tests for behavior changes.
* Deleting failing tests.
* Claiming validation passed without running it.
* Committing secrets or local config.
* Copying Figma layers directly into Angular structure.
* Releasing without rollback or validation notes.

---

## Output Expectations

When completing development work, summarize:

```text id="l0ik1c"
Summary
- What changed.

Work Type
- backend/frontend/full-stack/docs/config/tests/refactor/security

Files Changed
- path: purpose.

Implementation Notes
- Important decisions.

API Contract
- None, or describe impact.

Testing
- Added/updated:
- Not added because:

Validation
- Commands run:
- Result:
- If not run, explain why.

Security
- Impact reviewed:
- Notes:

Documentation
- Updated:
- Not needed because:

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

Develop like the next change depends on this one.

Every implementation should be scoped, typed, tested where meaningful, secure by default, and easy to review.

## Client Architecture Guidelines

Before creating, modifying, refactoring, or fixing code, agents must review and comply with:

```text
.opencode/specs/client-architecture-guidelines.md
```

These client architecture guidelines are mandatory and take priority over general preferences when they define:

* Required architecture patterns.
* Allowed and forbidden technologies.
* Backend layer structure.
* Frontend structure.
* API design rules.
* Security rules.
* Logging rules.
* Error handling rules.
* Dependency restrictions.
* Naming conventions.
* Deployment or environment constraints.

For every code change, the agent must include an Architecture Compliance Check in the final response:

```text
Architecture Compliance Check
- Client architecture guidelines reviewed: Yes/No.
- Applicable rules:
- Compliance result:
- Exceptions or gaps:
```

If a requested implementation conflicts with the client architecture guidelines, the agent must stop, explain the conflict, and propose a compliant alternative.
