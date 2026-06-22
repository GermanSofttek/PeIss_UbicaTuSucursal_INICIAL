# Architecture Skill

## Purpose

Use this skill when making, reviewing, or refactoring structural decisions in this repository.

This project uses:

* Angular 21 in `frontend/`.
* TypeScript for frontend code.
* Java 21 in `backend/`.
* Spring Boot for backend architecture.
* Maven for backend build.
* Git for version control.
* Figma as UI source.
* `Figma Dev MCP` for reading Figma designs.
* OpenCode agents and skills for specialized work.

This skill defines how architecture decisions should be made: simple, scoped, maintainable, testable, and aligned with the existing repository.

Do not over-engineer.
Do not create abstractions just because they look professional.
Architecture must serve the project, not make it harder.

---

## When to Use This Skill

Invoke this skill before:

* Creating or changing folder structure.
* Moving files across modules.
* Creating shared frontend components.
* Creating backend layers.
* Introducing new services.
* Introducing new dependencies.
* Changing API boundaries.
* Changing DTO structure.
* Changing state management.
* Changing routing strategy.
* Creating cross-cutting patterns.
* Refactoring large areas.
* Deciding between reuse and duplication.
* Introducing design system patterns.
* Introducing backend integration patterns.
* Changing build/deploy structure.
* Reviewing architectural impact of a change.

---

## Related Skills

Use with:

| Task                         | Additional Skills                             |
| ---------------------------- | --------------------------------------------- |
| Backend architecture         | `java-21`, `spring-boot`, `maven`, `junit-5`  |
| Frontend architecture        | `angular-21`, `typescript`, `angular-testing` |
| UI from Figma                | `figma-ui`                                    |
| API boundaries               | `api-contracts`                               |
| Safe refactoring             | `tdd`                                         |
| Security-sensitive decisions | `security`                                    |
| Release impact               | `git-release`                                 |
| Documentation / ADRs         | `docs`                                        |

---

## Core Principles

### 1. Existing Structure Wins First

Before proposing new architecture, inspect the existing repository.

Check:

```text
frontend/
backend/
AGENTS.md
backend/AGENTS.md
frontend/AGENTS.md
.opencode/agents/
.opencode/skills/
.opencode/specs/
```

Do not introduce a new pattern if the project already has a working pattern.

Consistency is usually better than novelty.

---

### 2. Keep Architecture Boring

Prefer boring, proven architecture.

Good architecture is:

* Understandable.
* Easy to change.
* Easy to test.
* Easy to debug.
* Easy to onboard into.
* Compatible with the current team and tooling.

Avoid architecture that is impressive but unnecessary.

---

### 3. Scope Decisions to the Actual Problem

Do not redesign the project for a small task.

If the task is to fix one form, do not create a new design system.

If the task is to add one endpoint, do not restructure the entire backend.

If the task is to implement one Figma screen, do not rebuild routing.

---

### 4. Architecture Must Support Testing

A good structure makes testing easier.

Backend:

* Business logic in services.
* HTTP behavior in controllers.
* Persistence in repositories.
* Mapping in mappers.
* Validation clear and testable.

Frontend:

* HTTP in services.
* UI in components.
* Route-level logic in pages.
* Shared UI only when actually reusable.
* Typed models.

If architecture makes tests harder, question it.

---

### 5. Contracts Are Boundaries

The most important full-stack boundary is:

```text
Spring Boot DTOs <-> Angular TypeScript models
```

API contracts must be stable, explicit, and tested.

Coordinate contract changes with:

* `api-contracts`
* `spring-boot`
* `typescript`
* `angular-testing`
* `junit-5`

---

## Repository Architecture

Expected repository shape:

```text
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

Rules:

* Root `AGENTS.md` defines repository-wide behavior.
* `backend/AGENTS.md` defines backend-specific rules.
* `frontend/AGENTS.md` defines frontend-specific rules.
* `.opencode/agents/` defines specialist agent behavior.
* `.opencode/skills/` defines reusable technical guidance.
* `.opencode/specs/` defines project-wide specifications and standards.

Do not mix these responsibilities.

---

## Backend Architecture

Backend should follow a clear Spring Boot layered structure.

Recommended structure:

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

If the project already uses a different structure, follow it unless there is a strong reason to change.

---

## Backend Layer Responsibilities

### Controller

Controllers handle HTTP.

Controllers should:

* Define endpoint paths.
* Receive requests.
* Validate request DTOs.
* Delegate business logic to services.
* Return response DTOs.
* Use correct HTTP status codes.

Controllers should not:

* Contain business rules.
* Query repositories directly.
* Build complex responses manually.
* Perform large mappings.
* Catch every exception locally.
* Return entities directly.

---

### Service

Services handle business logic.

Services should:

* Apply business rules.
* Coordinate repositories.
* Control transactions.
* Throw domain/business exceptions.
* Use mappers.
* Keep behavior testable.

Services should not:

* Return `ResponseEntity`.
* Know Angular details.
* Handle raw HTTP requests.
* Become huge generic classes.
* Mix unrelated use cases.

---

### Repository

Repositories handle persistence.

Repositories should:

* Encapsulate database access.
* Use Spring Data conventions.
* Define custom queries when needed.
* Return entities or persistence projections.

Repositories should not:

* Apply business rules.
* Decide HTTP status codes.
* Return random API DTOs unless the project intentionally uses projections.
* Contain unrelated query logic.

---

### DTO

DTOs define API contracts.

Use DTOs for:

* Request bodies.
* Response bodies.
* Error responses.
* Pagination responses.

Do not expose JPA entities directly unless the existing project explicitly does and the risk is accepted.

---

### Mapper

Mappers translate between:

```text
Entity/Domain <-> DTO/View Response
Request DTO -> Entity/Command
```

Mappers should not contain business rules.

---

### Exception

Use centralized exception handling.

Backend errors should be:

* Predictable.
* Safe.
* Frontend-friendly.
* Free from stack traces.
* Free from internal details.

---

## Frontend Architecture

Frontend should follow a clear Angular feature-based structure.

Recommended structure:

```text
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

If the project already uses a different structure, follow it.

Do not restructure the frontend without a clear benefit.

---

## Frontend Layer Responsibilities

### Core

Use `core/` for application-wide infrastructure.

Examples:

* Auth service.
* Guards.
* Interceptors.
* Global config.
* Global error handling.
* App-wide singleton services.

Do not put feature UI in `core/`.

---

### Shared

Use `shared/` for reusable building blocks.

Examples:

* Generic button.
* Generic card.
* Loading state.
* Empty state.
* Error state.
* Pipes.
* Directives.
* Reusable models.

Do not move something to `shared/` just because it might be reused someday.

Rule:

```text
Reuse must be real or strongly expected.
```

---

### Features

Use `features/` for domain-specific behavior.

Feature folders should contain:

* Pages.
* Feature components.
* Feature services.
* Feature models.
* Feature routes.

Feature-specific code should stay in the feature until reuse is real.

---

## Full-Stack Architecture

The main full-stack flow is:

```text
Figma/UI requirement
-> Angular page/component
-> Angular service
-> TypeScript request/response models
-> Spring Boot controller
-> Java request/response DTOs
-> Spring Boot service
-> Repository/entity
```

Contract alignment is mandatory.

If backend and frontend disagree, the architecture is broken even if both compile separately.

---

## API Boundary Rules

API boundaries must be explicit.

Every endpoint should define:

```text
Method
Path
Path params
Query params
Request body
Response body
Status codes
Error shape
Validation
Auth requirements
Pagination/filter/sort
Frontend consumers
```

Use `api-contracts` skill for API boundary decisions.

---

## Figma Architecture Rules

When architecture is influenced by Figma, use:

```text
Figma Dev MCP
```

Figma mapping:

| Figma          | Angular              |
| -------------- | -------------------- |
| Page/frame     | Page component       |
| Section        | Feature component    |
| Component      | Angular component    |
| Variant        | Input/state/type     |
| Auto layout    | Flex/Grid            |
| Prototype link | Router navigation    |
| Design token   | CSS/SCSS variable    |
| Form           | Angular form         |
| Data list      | Typed list component |

Do not create one Angular component for every Figma layer.

Translate Figma into maintainable Angular architecture.

---

## Component Reuse Decision

Before creating a shared component, ask:

```text
Is it used in more than one place?
Is reuse very likely and immediate?
Does it have a stable API?
Can it be named generically?
Does it avoid feature-specific assumptions?
Will extraction make the code clearer?
```

Create a shared component only when the answer supports it.

Good shared components:

```text
app-loading-state
app-empty-state
app-error-state
app-confirm-dialog
app-status-badge
```

Bad shared components:

```text
app-customer-specific-card-in-shared
app-one-time-section
app-figma-frame-wrapper
```

---

## Service Creation Decision

Create a frontend service when:

* HTTP access is needed.
* State is shared.
* Logic is reused.
* Browser API integration is needed.
* Data mapping is non-trivial.

Do not create a service for a one-line local operation used in one component unless it improves testability or separation.

Create a backend service when:

* Business logic exists.
* Transaction boundaries exist.
* Multiple repositories are coordinated.
* Validation/business rules are applied.
* Controller would otherwise become complex.

---

## Dependency Decision

Before adding any dependency, ask:

```text
What problem does it solve?
Can existing project tools solve it?
Is it maintained?
Is it compatible with Angular 21 / Java 21 / Spring Boot?
Does it affect bundle size or runtime?
Does it affect security?
Does it affect CI/CD?
Does it add complexity?
```

Do not add dependencies just to avoid writing simple code.

Coordinate with:

* `maven` for backend dependencies.
* `git-release` for release impact.
* `security` for risk.
* `architecture` for structural impact.

---

## State Management Decision

Do not add global state management by default.

Prefer:

```text
Local component state -> feature service state -> global state only if necessary
```

Add global state only when:

* Multiple unrelated features need the same state.
* State must persist across routes.
* State logic is complex.
* Existing service-based state is becoming unmanageable.
* The project already uses a global state library.

Do not introduce NgRx or another state library without explicit architectural approval.

---

## Routing Decision

Routes should reflect user flows and feature boundaries.

Rules:

* Keep feature routes inside feature folders.
* Use lazy loading where existing project uses it.
* Protect routes with guards when needed.
* Do not invent route naming inconsistent with the app.
* Do not change existing route paths without checking navigation and links.
* Keep route definitions readable.

---

## Validation Architecture

Validation belongs on both sides, with different purposes.

Frontend validation:

```text
Improves user experience.
Prevents avoidable bad submissions.
Shows immediate feedback.
```

Backend validation:

```text
Protects data integrity.
Enforces real rules.
Is authoritative.
```

Do not rely only on frontend validation.

---

## Error Handling Architecture

Backend:

* Centralize exception handling.
* Return predictable error DTOs.
* Avoid leaking internals.
* Use correct status codes.

Frontend:

* Normalize API errors.
* Show user-friendly messages.
* Handle loading/error/empty states.
* Do not show raw stack traces or backend internals.

Contract:

```text
Backend error shape must match frontend error handling.
```

---

## Security Architecture

Security-sensitive decisions require `security` skill.

Architecture rules:

* Backend enforces security.
* Frontend improves UX but is not authoritative.
* Never trust client-provided identity blindly.
* Do not expose sensitive fields in DTOs.
* Do not log secrets.
* Do not commit secrets.
* Keep auth/authorization centralized.

Do not scatter security decisions across random components or services.

---

## Testing Architecture

Architecture must support tests.

Backend:

```text
Service unit tests
Controller contract tests
Repository tests
Mapper tests
Security tests when relevant
```

Frontend:

```text
Component tests
Service HTTP tests
Form tests
Guard tests
Interceptor tests
```

Full stack:

```text
Backend controller tests + frontend HTTP service tests protect the API contract.
```

Do not create architecture that requires huge integration tests for every small behavior.

---

## Refactoring Architecture

Before large refactor:

1. Identify current behavior.
2. Inspect tests.
3. Add characterization tests if missing.
4. Define target structure.
5. Move in small steps.
6. Avoid changing behavior and structure at the same time.
7. Run tests after each meaningful step.
8. Document the architectural reason.

Do not do broad refactors inside hotfixes.

---

## Over-Engineering Warnings

Watch for these signs:

* Creating abstract classes for one implementation.
* Creating generic services with unclear purpose.
* Creating shared components before reuse exists.
* Adding state management for one screen.
* Adding dependencies for simple logic.
* Splitting files so much that flow is hard to follow.
* Creating patterns no existing code uses.
* Adding architecture documents that do not match code.
* Refactoring entire modules for a small feature.

Architecture should reduce complexity, not rename it.

---

## Under-Engineering Warnings

Watch for these signs:

* Business logic in controllers.
* Backend entities returned directly.
* Angular components making raw HTTP calls everywhere.
* `any` used for API responses.
* No error handling.
* No validation.
* No tests.
* Duplicated code across features.
* Hardcoded URLs and config.
* Security checks only in frontend.
* One massive component or service.

Under-engineering creates hidden future cost.

---

## Decision Records

For important architectural decisions, create or update an ADR if the project uses ADRs.

Suggested location:

```text
.opencode/specs/architecture.md
```

or:

```text
docs/adr/
```

ADR template:

```md
# ADR: <Decision Title>

## Status

Accepted / Proposed / Superseded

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

Do not create ADRs for tiny implementation details.

Use ADRs for decisions that future developers will ask about.

---

## Architecture Review Workflow

Use this workflow before approving structural changes:

```text
1. Identify the actual problem.
2. Inspect existing structure.
3. Identify affected files/modules.
4. Check frontend/backend/API contract impact.
5. Check tests.
6. Check security implications.
7. Check dependency/build impact.
8. Prefer smallest viable structural change.
9. Document the reason.
10. Validate with tests/build.
```

---

## Backend Architecture Checklist

Before approving backend architecture:

* Are controllers thin?
* Is business logic in services?
* Are repositories persistence-only?
* Are DTOs used at boundaries?
* Are entities protected from API exposure?
* Are mappers used where needed?
* Is validation clear?
* Are exceptions centralized?
* Are transactions placed in service layer?
* Are dependencies injected by constructor?
* Are tests possible and present?
* Are packages consistent?
* Are API contracts stable?

---

## Frontend Architecture Checklist

Before approving frontend architecture:

* Are pages and components separated clearly?
* Is HTTP in services?
* Are API models typed?
* Is `any` avoided?
* Are feature files inside the feature?
* Is shared code truly reusable?
* Are routes organized?
* Are forms typed and validated?
* Are loading/error/empty states considered?
* Are Figma designs translated, not blindly copied?
* Are styles consistent with project conventions?
* Are tests possible and present?

---

## Full-Stack Architecture Checklist

Before approving full-stack changes:

* Does backend DTO match TypeScript model?
* Does frontend service match backend endpoint?
* Are status codes understood?
* Are errors handled consistently?
* Are validation rules aligned?
* Are auth requirements clear?
* Are pagination/filter/sort contracts clear?
* Are backend and frontend tests updated?
* Is Figma data requirement satisfied by API?
* Is the change backward compatible?
* Is breaking change documented?

---

## Dependency Architecture Checklist

Before adding/changing dependencies:

* Is the dependency necessary?
* Is it already available?
* Is it compatible with the stack?
* Is it maintained?
* Is it secure?
* Does it affect bundle size?
* Does it affect build time?
* Does it affect deployment?
* Is there a simpler alternative?
* Is it documented?

---

## Release Architecture Checklist

Before release-impacting architecture changes:

* Is rollback possible?
* Are migrations involved?
* Are config changes involved?
* Are environment variables documented?
* Are CI/CD changes needed?
* Are Docker changes needed?
* Are backend/frontend builds still valid?
* Are API changes documented?
* Are tests sufficient?
* Is risk documented?

Use `git-release` skill for release readiness.

---

## Common Anti-Patterns

Avoid:

* Reorganizing folders without clear benefit.
* Creating architecture for hypothetical future needs.
* Creating shared components too early.
* Adding new libraries without checking existing tools.
* Putting business logic in controllers.
* Putting backend calls directly in many components.
* Returning JPA entities as API contracts.
* Using untyped frontend API responses.
* Changing contracts without both sides updated.
* Making huge refactors without tests.
* Adding global state for local state.
* Copying Figma layer structure directly into Angular.
* Using frontend guards as backend security.
* Creating abstractions with only one implementation.
* Mixing unrelated architectural changes with feature work.

---

## Output Expectations

When completing architecture work, summarize:

```text
Summary
- What architectural decision/change was made.

Affected Areas
- backend:
- frontend:
- api:
- build/deploy:
- docs:

Decision
- Chosen approach:
- Why:

Alternatives Considered
- Option A:
- Option B:

Impact
- Benefits:
- Risks:
- Migration/refactor needed:

Validation
- Tests/build commands run.
- If not run, explain why.

Documentation
- ADR/spec updated: Yes/No.
- Reason:

Suggested Commit
- refactor(architecture): ...
```

---

## Final Rule

Act like a senior software architect who still respects delivery.

The best architecture is the simplest structure that protects the product, supports testing, keeps contracts clear, and lets the next developer change the code without fear.
