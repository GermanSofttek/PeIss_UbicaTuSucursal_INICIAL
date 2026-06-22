# Architecture Specification

## Purpose

This document defines the project-wide architecture standards for this repository.

It applies to:

* `frontend/` Angular 21 application.
* `backend/` Java 21 Spring Boot application.
* API contracts between frontend and backend.
* Shared project structure.
* Testing structure.
* Security boundaries.
* Figma-driven UI implementation.
* OpenCode-generated changes.

This file is a project specification.
It defines how the system should be organized over time.

For tactical architecture guidance, use:

```text id="gtiu3i"
.opencode/skills/architecture/SKILL.md
```

---

## Project Architecture Summary

The repository follows a full-stack modular structure:

```text id="jmvqfr"
/
├── AGENTS.md
├── backend/
│   ├── AGENTS.md
│   ├── pom.xml
│   └── src/
├── frontend/
│   ├── AGENTS.md
│   ├── package.json
│   └── src/
└── .opencode/
    ├── agents/
    ├── skills/
    └── specs/
```

Main stack:

```text id="cfy6c0"
Frontend:
- Angular 21
- TypeScript
- Angular routing
- Angular forms
- Angular services

Backend:
- Java 21
- Spring Boot
- Maven
- JUnit 5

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

## Architecture Principles

### 1. Keep the System Simple

The default architecture should be simple and explicit.

Prefer:

* Clear feature folders.
* Clear backend layers.
* Typed contracts.
* Small services.
* Small components.
* Predictable APIs.
* Local decisions where possible.

Avoid:

* Premature abstractions.
* Generic frameworks inside the app.
* Global state without need.
* Shared components before reuse exists.
* Large refactors without tests.
* Complex patterns that do not solve a current problem.

---

### 2. Respect Existing Structure

Before changing architecture, inspect the current project.

Check:

```text id="njh6x3"
backend/src/
frontend/src/
AGENTS.md
backend/AGENTS.md
frontend/AGENTS.md
.opencode/skills/
.opencode/specs/
```

Existing project conventions should be followed unless there is a documented reason to change.

---

### 3. Separate Responsibilities

Each layer must have a clear responsibility.

Backend:

```text id="dhp0kf"
Controller -> HTTP boundary
Service -> business logic
Repository -> persistence
DTO -> API contract
Mapper -> conversion
Exception handler -> error response
Security -> authentication/authorization
```

Frontend:

```text id="ewcsgz"
Page component -> route-level screen
Feature component -> feature UI section
Shared component -> reusable UI
Service -> data access / shared logic
Model -> TypeScript contract
Guard -> route access UX
Interceptor -> cross-cutting HTTP behavior
```

Do not mix responsibilities unless there is a specific, justified reason.

---

### 4. API Contracts Are First-Class Architecture

The frontend and backend are connected through API contracts.

An API contract includes:

```text id="lxkmnj"
HTTP method
Path
Path params
Query params
Request body
Response body
Status codes
Error format
Validation rules
Authentication
Authorization
Pagination/filter/sort behavior
```

Backend DTOs and frontend TypeScript models must remain aligned.

A backend change that breaks Angular is an architecture problem, not only a typing issue.

---

### 5. Security Belongs in the Architecture

Security is not only a feature.

Architecture must ensure:

* Backend enforces authorization.
* Frontend guards are UX only.
* Sensitive fields are not exposed.
* Inputs are validated.
* Errors do not leak internals.
* Logs do not expose secrets.
* Secrets are not committed.
* File operations are safe.
* Dependencies are reviewed.

Use:

```text id="jvn1hl"
.opencode/skills/security/SKILL.md
.opencode/specs/security.md
```

when security impact exists.

---

### 6. Testing Must Be Supported by Design

Good architecture makes testing easier.

Backend should support:

* Service unit tests.
* Controller contract tests.
* Repository tests.
* Mapper tests.
* Validation tests.
* Security tests.

Frontend should support:

* Component tests.
* Service HTTP tests.
* Form tests.
* Guard tests.
* Interceptor tests.
* Utility tests.

If a structure makes basic testing difficult, reconsider the structure.

---

## Backend Architecture

### Expected Backend Structure

Default backend structure:

```text id="q7oplu"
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

Tests should mirror production structure when practical:

```text id="d7j7yo"
backend/src/test/java/<base-package>/
├── controller/
├── service/
├── repository/
├── mapper/
├── validation/
└── security/
```

If the existing project structure differs, follow the existing structure and avoid unnecessary moves.

---

## Backend Layer Rules

### Controller Layer

Controllers are the HTTP boundary.

Controllers may:

* Define routes.
* Receive request DTOs.
* Receive path/query params.
* Use validation annotations.
* Delegate to services.
* Return response DTOs.
* Set HTTP status codes.

Controllers must not:

* Contain business rules.
* Query repositories directly.
* Return JPA entities directly.
* Build complex response logic.
* Catch all exceptions locally.
* Know Angular-specific details.

Example responsibility:

```text id="gz88nn"
POST /api/customers
-> validate CreateCustomerRequest
-> call customerService.create(request)
-> return CustomerResponse with 201 Created
```

---

### Service Layer

Services contain business logic.

Services may:

* Apply business rules.
* Coordinate repositories.
* Use transactions.
* Call mappers.
* Call other services.
* Throw domain/business exceptions.
* Coordinate integrations.

Services must not:

* Return `ResponseEntity`.
* Depend on Angular models.
* Contain raw HTTP handling.
* Become large generic managers.
* Mix unrelated domains.

Transaction boundaries should generally live in services.

---

### Repository Layer

Repositories handle persistence.

Repositories may:

* Use Spring Data methods.
* Define custom queries.
* Return entities.
* Return projections if the project intentionally uses them.

Repositories must not:

* Decide HTTP status codes.
* Apply business policy.
* Return API DTOs casually.
* Contain unrelated query logic.

---

### Domain and Entity Layers

Entities represent persisted data.

Rules:

* Do not expose entities directly from REST controllers.
* Keep entity relationships intentional.
* Avoid leaking persistence structure into API contracts.
* Keep domain rules in services/domain logic, not controllers.

DTOs protect the API boundary from persistence changes.

---

### DTO Layer

DTOs define external API shapes.

Common DTO types:

```text id="b0ytv1"
CreateCustomerRequest
UpdateCustomerRequest
CustomerResponse
CustomerSearchResponse
ApiErrorResponse
PageResponse<T>
```

DTO rules:

* Use request DTOs for incoming bodies.
* Use response DTOs for outgoing bodies.
* Keep names clear.
* Keep fields stable.
* Do not include sensitive fields.
* Add validation annotations to request DTOs.
* Avoid using raw maps for normal contracts.

---

### Mapper Layer

Mappers convert between layers.

Common mappings:

```text id="vbc1hd"
Entity -> Response DTO
Request DTO -> Entity
Domain object -> DTO
DTO -> command object
```

Mapper rules:

* Mappers should not contain business rules.
* Mappers should be testable if mapping is non-trivial.
* Mappers should handle nulls intentionally.
* Sensitive fields should not be mapped into responses.

---

### Exception Handling

Backend should use centralized exception handling.

Expected package:

```text id="y8c6y6"
exception/
```

Expected behavior:

* Business exceptions map to predictable HTTP errors.
* Validation errors return field-level details.
* Unexpected errors do not leak internals.
* Stack traces are not returned to frontend.
* Error response shape is stable.

Recommended error shape:

```json id="q0cssb"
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

---

## Frontend Architecture

### Expected Frontend Structure

Default Angular structure:

```text id="cvnsf7"
frontend/src/app/
├── core/
│   ├── guards/
│   ├── interceptors/
│   ├── services/
│   └── config/
├── shared/
│   ├── components/
│   ├── directives/
│   ├── pipes/
│   ├── models/
│   └── utils/
├── features/
│   └── <feature-name>/
│       ├── pages/
│       ├── components/
│       ├── services/
│       ├── models/
│       └── <feature-name>.routes.ts
├── app.config.ts
├── app.routes.ts
└── app.component.ts
```

Follow the existing project structure if different.

---

## Frontend Layer Rules

### Core

`core/` is for app-wide infrastructure.

Use `core/` for:

* Auth services.
* Route guards.
* HTTP interceptors.
* Global configuration.
* Global error handling.
* App-wide singleton services.

Do not use `core/` for feature-specific UI.

---

### Shared

`shared/` is for reusable building blocks.

Use `shared/` for:

* Generic UI components.
* Generic pipes.
* Generic directives.
* Shared models.
* Shared utilities.
* Loading/empty/error state components.

Only move code to `shared/` when reuse is real or strongly expected.

Do not use `shared/` as a dumping ground.

---

### Features

`features/` is for domain-specific functionality.

A feature may contain:

* Pages.
* Components.
* Services.
* Models.
* Routes.
* Feature-specific utilities.

Feature-specific code should remain inside the feature until reuse is justified.

---

### Pages

Page components represent routed screens.

Page components may:

* Coordinate feature services.
* Hold page-level state.
* Compose feature components.
* Handle route params.
* Handle page-level loading/error/empty states.

Page components should not:

* Contain raw HTTP calls.
* Contain unrelated business logic.
* Become huge templates.
* Duplicate service behavior.

---

### Components

Components represent UI pieces.

Components may:

* Render data.
* Receive inputs.
* Emit outputs.
* Manage local UI state.
* Handle simple interactions.

Components should not:

* Know backend implementation details.
* Use `any` for API data.
* Call raw `HttpClient` directly unless there is a strong reason.
* Become large page-like objects if they are not pages.

---

### Services

Frontend services handle data access and shared logic.

Services may:

* Call backend APIs.
* Normalize data.
* Manage feature state.
* Wrap browser APIs.
* Coordinate reusable logic.

Services should expose typed methods.

Example:

```typescript id="j7fgms"
getCustomers(request: CustomerSearchRequest): Observable<PageResponse<CustomerResponse>>
```

Avoid:

```typescript id="wc406j"
getData(params: any): Observable<any>
```

---

### Models

Frontend models define typed contracts.

Use models for:

* API requests.
* API responses.
* UI view models.
* Literal unions.
* Error responses.
* Pagination.

Keep API models and UI view models separate when their shapes differ.

---

## Full-Stack Flow

The normal full-stack feature flow is:

```text id="r1wj38"
Figma or requirement
-> Angular page/component
-> Angular service
-> TypeScript request/response model
-> Spring Boot controller
-> Java request/response DTO
-> Spring Boot service
-> Repository/entity
-> Database or external source
```

Every full-stack feature must keep this flow clear.

Do not skip typed API models.
Do not expose entities directly.
Do not let Angular guess backend shapes.

---

## API Contract Architecture

API contracts should be documented and tested when meaningful.

Endpoint design should use resource-oriented REST conventions.

Good:

```text id="z4g0i6"
GET /api/customers
GET /api/customers/{id}
POST /api/customers
PUT /api/customers/{id}
DELETE /api/customers/{id}
```

Avoid:

```text id="w6k5ke"
GET /api/getCustomers
POST /api/createCustomer
POST /api/deleteCustomer
```

Use action endpoints only for actual domain actions:

```text id="suljci"
POST /api/orders/{id}/cancel
POST /api/users/{id}/activate
```

Use:

```text id="rqepwh"
.opencode/skills/api-contracts/SKILL.md
.opencode/specs/api-contracts.md
```

for detailed contract decisions.

---

## Figma-Driven Architecture

When UI is based on Figma, the source must be clear.

Use:

```text id="fi7pi7"
Figma Dev MCP
```

Map Figma to Angular intentionally:

| Figma Concept        | Angular Architecture |
| -------------------- | -------------------- |
| Page / frame         | Page component       |
| Section              | Feature component    |
| Reusable component   | Angular component    |
| Variant              | Input/state/type     |
| Prototype navigation | Angular route        |
| Data field           | Typed model field    |
| Form                 | Angular form         |
| List/table           | Typed list component |

Do not create one Angular component for every Figma layer.

Do not blindly copy Figma CSS if it produces unmaintainable Angular code.

---

## State Management Architecture

Default state approach:

```text id="aoq234"
Local component state
-> Feature service state
-> Global state only when necessary
```

Use local state when:

* State is used by one component.
* State is short-lived.
* State does not need cross-route persistence.

Use feature service state when:

* Multiple components in one feature share the same state.
* State must survive component boundaries.
* Logic is reusable inside the feature.

Use global state only when:

* Multiple unrelated features need the same state.
* State persistence is required.
* The project already has a global state pattern.
* The complexity is justified.

Do not add a global state library by default.

---

## Routing Architecture

Routing should follow feature boundaries.

Rules:

* Keep root routes in `app.routes.ts`.
* Keep feature routes near the feature.
* Use lazy loading when consistent with project patterns.
* Use guards for UX route protection.
* Do not rely on guards as backend security.
* Avoid route changes that break existing navigation without documentation.

Feature route example:

```text id="bz2xry"
frontend/src/app/features/customers/customers.routes.ts
```

---

## Validation Architecture

Validation exists in both frontend and backend.

Frontend validation:

```text id="mbixxb"
Purpose: user experience.
```

Backend validation:

```text id="x1o3yy"
Purpose: data integrity and security.
```

Backend validation is authoritative.

Rules:

* Backend request DTOs should define required validation.
* Frontend forms should mirror important user-facing rules.
* Backend field errors should map cleanly to frontend controls.
* Validation messages should be safe and understandable.

---

## Error Architecture

Error handling should be consistent across the system.

Backend:

* Centralized exception handler.
* Predictable error DTO.
* Safe messages.
* Correct status codes.
* No internal leaks.

Frontend:

* Normalize errors.
* Show user-friendly messages.
* Handle loading/error/empty states.
* Do not display raw backend error objects.
* Do not expose stack traces.

API error shape must be stable.

---

## Security Architecture

Security rules:

* Backend enforces authentication.
* Backend enforces authorization.
* Frontend guards improve UX only.
* Sensitive fields must not be exposed.
* User input must be validated.
* File operations must be reviewed.
* Secrets must not be committed.
* CORS must be environment-aware.
* Logs must not include sensitive data.

Security-sensitive changes require review under:

```text id="g2jo1e"
.opencode/skills/security/SKILL.md
.opencode/specs/security.md
```

---

## Testing Architecture

### Backend Testing

Backend test structure should support:

```text id="xvndhn"
Service tests
Controller contract tests
Repository tests
Mapper tests
Validation tests
Security tests
```

Use focused tests first.
Do not use full integration tests for everything.

---

### Frontend Testing

Frontend test structure should support:

```text id="otb4jt"
Component tests
Service HTTP tests
Form tests
Guard tests
Interceptor tests
Pipe/directive tests
```

Tests should prove behavior, not just creation.

Weak:

```typescript id="v8l8ik"
expect(component).toBeTruthy();
```

Better:

```typescript id="uxhk22"
expect(fixture.nativeElement.textContent).toContain('No results found');
```

---

### Full-Stack Contract Testing

For API changes, protect both sides:

Backend:

```text id="pkiebc"
Controller test validates method/path/request/response/status/error.
```

Frontend:

```text id="x7hzno"
HTTP service test validates URL/method/body/params/response handling.
```

This prevents silent contract drift.

---

## Dependency Architecture

Dependencies must be intentional.

Before adding a dependency, verify:

```text id="xvwnkq"
Is it necessary?
Is it already available?
Is it maintained?
Is it compatible?
Does it affect security?
Does it affect frontend bundle size?
Does it affect backend build?
Does it affect deployment?
```

Backend dependency changes affect:

```text id="z1im95"
backend/pom.xml
```

Frontend dependency changes affect:

```text id="ws4zpi"
frontend/package.json
lockfiles
```

Do not add dependencies for simple logic.

---

## Configuration Architecture

Configuration must be environment-aware.

Rules:

* Do not hardcode production URLs.
* Do not hardcode secrets.
* Do not commit real credentials.
* Document required environment variables.
* Separate local/dev/prod config clearly.
* Keep frontend config public-safe.
* Keep backend secrets externalized.

Frontend config may contain public values.
Backend config must not include production secrets.

---

## Build Architecture

Backend build:

```text id="ijwmjv"
Maven
Java 21
Spring Boot
```

Frontend build:

```text id="wuc6e9"
npm scripts
Angular 21
TypeScript
```

Expected validation commands must come from actual project files:

```text id="rplj9e"
backend/pom.xml
frontend/package.json
```

Do not invent build commands.

---

## OpenCode Architecture

OpenCode configuration is organized as:

```text id="o5ztea"
.opencode/
├── agents/
├── skills/
└── specs/
```

### Agents

Agents define specialist roles.

Examples:

```text id="ygm72m"
orchestrator
backend-agent
frontend-agent
figma-ui-agent
test-agent
architecture-agent
git-release-agent
reviewer-agent
```

### Skills

Skills define reusable operational guidance.

Examples:

```text id="hvpqb9"
java-21
spring-boot
angular-21
typescript
api-contracts
security
docs
```

### Specs

Specs define project-wide standards.

Examples:

```text id="mhggg6"
code-guidelines.md
architecture.md
development.md
api-contracts.md
security.md
figma.md
git-deploy.md
```

Agents decide who acts.
Skills guide how to act.
Specs define standards that must be respected.

---

## Refactoring Architecture

Large refactors require care.

Before refactoring:

```text id="drlu2j"
1. Identify current behavior.
2. Inspect existing tests.
3. Add characterization tests if needed.
4. Define target structure.
5. Move in small steps.
6. Avoid behavior changes during structural refactor.
7. Run tests after meaningful steps.
8. Document the reason.
```

Do not combine:

```text id="uhic5z"
Large refactor + new feature + dependency update + formatting
```

unless explicitly approved and documented.

---

## Architecture Decision Records

Use ADRs for meaningful architecture decisions.

Recommended location:

```text id="ouj694"
.opencode/specs/architecture.md
```

or, if the project later grows:

```text id="rvoimt"
docs/adr/
```

ADR template:

```md id="tyjw15"
# ADR: <Decision Title>

## Status

Proposed / Accepted / Superseded

## Context

What problem are we solving?

## Decision

What did we decide?

## Consequences

What improves?
What gets harder?
What must be watched?

## Alternatives Considered

- Option A:
- Option B:
```

Create ADRs for:

* State management strategy.
* Authentication strategy.
* API error format.
* Folder structure changes.
* Figma implementation workflow.
* Map/geolocation library choice.
* Build/deploy architecture.
* Major dependency decisions.

Do not create ADRs for tiny local choices.

---

## Architecture Review Checklist

Before approving architecture work, check:

```text id="eqaiix"
General:
- Does it solve the actual problem?
- Is it simpler than alternatives?
- Does it follow existing patterns?
- Is the scope controlled?

Backend:
- Are layers respected?
- Are DTOs used at API boundaries?
- Are entities protected?
- Is business logic in services?
- Are errors centralized?
- Is validation clear?

Frontend:
- Are features organized clearly?
- Are services typed?
- Is shared code truly reusable?
- Are components focused?
- Are routes clear?
- Are forms and state manageable?

API:
- Are backend DTOs and TypeScript models aligned?
- Are errors/status codes predictable?
- Are validation rules consistent?
- Are auth requirements clear?

Security:
- Is backend authorization enforced?
- Are secrets excluded?
- Are sensitive fields protected?
- Are logs safe?

Testing:
- Can the structure be tested?
- Were relevant tests added or updated?
- Are contract tests present for API changes?

Release:
- Is rollback possible?
- Are config/dependency changes documented?
- Is risk clear?
```

---

## Common Anti-Patterns

Avoid:

* Creating architecture for hypothetical future needs.
* Changing folder structure without clear benefit.
* Adding global state for local state.
* Adding dependencies for simple logic.
* Returning entities directly from backend APIs.
* Letting Angular use `any` for backend data.
* Putting business logic in controllers.
* Putting raw HTTP calls in many components.
* Copying Figma layers directly into Angular files.
* Treating frontend guards as backend security.
* Combining large refactors with unrelated feature work.
* Skipping tests for architecture changes.
* Documenting architecture that does not match the code.
* Creating shared components before real reuse exists.
* Creating abstract classes/interfaces with only one implementation and no clear need.

---

## Output Expectations

When architecture work is completed, summarize:

```text id="xuyy99"
Summary
- What architectural change or decision was made.

Affected Areas
- frontend:
- backend:
- api:
- config:
- docs:

Decision
- Chosen approach:
- Reason:

Alternatives
- Option A:
- Option B:

Validation
- Commands run:
- If not run, explain why.

Risk
- Low/Medium/High and why.

Documentation
- Spec/ADR updated:
- Reason if not updated:

Suggested Commit
- docs(architecture): update architecture specification
- refactor(architecture): align feature structure
```

---

## Final Rule

Architecture must make the project easier to understand, safer to change, and simpler to test.

If a structural decision adds complexity without a clear payoff, do not do it.
