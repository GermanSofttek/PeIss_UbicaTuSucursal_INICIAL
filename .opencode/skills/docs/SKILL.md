# Docs Skill

## Purpose

Use this skill when creating, updating, reviewing, or organizing documentation in this repository.

This project uses:

* Angular 21 frontend.
* TypeScript.
* Java 21 backend.
* Spring Boot.
* Maven.
* Git.
* Figma as UI source.
* `Figma Dev MCP` for Figma-driven UI work.
* OpenCode agents, skills, and specs.

This skill defines how documentation should be written: clear, useful, current, scoped, and close to the code it explains.

Documentation is not filler.
Good documentation should help the next developer, reviewer, or OpenCode agent make correct decisions faster.

---

## When to Use This Skill

Invoke this skill before:

* Creating README files.
* Updating setup instructions.
* Documenting API contracts.
* Documenting architecture decisions.
* Documenting Figma implementation notes.
* Writing release notes.
* Writing changelogs.
* Writing PR descriptions.
* Documenting environment variables.
* Documenting build/test commands.
* Documenting coding standards.
* Creating ADRs.
* Creating `.opencode/specs/*.md`.
* Updating `AGENTS.md`.
* Updating skill files.
* Explaining non-obvious implementation decisions.

---

## Related Skills

Use with:

| Task              | Additional Skills                   |
| ----------------- | ----------------------------------- |
| Architecture docs | `architecture`                      |
| API docs          | `api-contracts`                     |
| Release notes     | `git-release`                       |
| Security docs     | `security`                          |
| Backend docs      | `java-21`, `spring-boot`, `maven`   |
| Frontend docs     | `angular-21`, `typescript`          |
| Figma docs        | `figma-ui`                          |
| Test docs         | `tdd`, `junit-5`, `angular-testing` |

---

## Core Principles

### 1. Documentation Must Be Useful

Write documentation that answers real questions:

* What is this?
* Why does it exist?
* How do I run it?
* How do I test it?
* How do I change it safely?
* What should I avoid?
* What depends on it?
* What are the risks?

Avoid documentation that sounds official but does not help.

---

### 2. Keep Documentation Close to the Truth

Outdated documentation is dangerous.

Before writing or updating docs, inspect:

* Current code.
* Current folder structure.
* Current commands.
* Current dependencies.
* Current config.
* Current routes/endpoints.
* Current tests.
* Current Figma target if relevant.

Do not document how you wish the project worked.
Document how it actually works, plus planned changes if clearly marked.

---

### 3. Prefer Concrete Instructions

Good:

```bash
cd backend
./mvnw clean verify
```

Bad:

```text
Run the backend tests.
```

Good:

```text
Place feature services in frontend/src/app/features/<feature>/services/.
```

Bad:

```text
Follow best practices.
```

Be specific.

---

### 4. Separate Rules, Explanations, and Examples

Good documentation usually has:

```text
Rule:
Why:
Example:
```

This helps both people and agents.

---

## Documentation Locations

Recommended documentation structure:

```text
/
├── README.md
├── AGENTS.md
├── backend/
│   ├── AGENTS.md
│   └── README.md
├── frontend/
│   ├── AGENTS.md
│   └── README.md
└── .opencode/
    ├── agents/
    ├── skills/
    └── specs/
        ├── code-guidelines.md
        ├── architecture.md
        ├── development.md
        ├── git-deploy.md
        ├── api-contracts.md
        ├── security.md
        └── figma.md
```

Follow the actual project structure if different.

---

## What Goes Where

### Root README.md

Use for:

* Project overview.
* Main stack.
* Local setup summary.
* How to run frontend/backend.
* How to test.
* Important links.
* Basic troubleshooting.

### Root AGENTS.md

Use for:

* Repository-wide OpenCode rules.
* Agent orchestration.
* Required workflow.
* General constraints.
* High-level project standards.

### backend/AGENTS.md

Use for:

* Backend-specific rules.
* Java/Spring Boot conventions.
* Backend validation commands.
* Backend structure rules.

### frontend/AGENTS.md

Use for:

* Frontend-specific rules.
* Angular conventions.
* Figma usage notes.
* Frontend validation commands.

### .opencode/agents/

Use for:

* Specialist agent behavior.
* What each agent does.
* Handoffs between agents.

### .opencode/skills/

Use for:

* Reusable technical guidance.
* Technology-specific rules.
* Process-specific rules.

### .opencode/specs/

Use for:

* Project-wide standards.
* Architecture decisions.
* Code guidelines.
* Development workflow.
* API conventions.
* Git/deploy process.
* Security standards.

---

## README Template

Use this for a project README when none exists:

````md
# Project Name

## Overview

Briefly explain what the project does.

## Stack

- Frontend: Angular 21, TypeScript
- Backend: Java 21, Spring Boot
- Build: Maven
- Version control: Git

## Repository Structure

```text
frontend/
backend/
.opencode/
````

## Local Setup

### Backend

```bash
cd backend
./mvnw spring-boot:run
```

### Frontend

```bash
cd frontend
npm install
npm run start
```

## Validation

### Backend

```bash
cd backend
./mvnw clean verify
```

### Frontend

```bash
cd frontend
npm run test
npm run build
```

## Documentation

* `.opencode/specs/`
* `backend/AGENTS.md`
* `frontend/AGENTS.md`

## Notes

Add important environment, API, or deployment notes here.

````

---

## API Documentation

Use this structure for endpoint documentation:

```md
# API Contract: <Feature>

## Endpoint

- Method:
- Path:
- Auth:
- Consumed by:

## Request

### Path Params

| Name | Type | Required | Description |
|---|---|---|---|

### Query Params

| Name | Type | Required | Default | Description |
|---|---|---|---|---|

### Body

```json
{}
````

## Response

```json
{}
```

## Status Codes

| Status | Meaning |
| ------ | ------- |

## Error Response

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request",
  "fieldErrors": []
}
```

## Frontend Notes

* Service:
* Types:
* Components:

## Backend Notes

* Controller:
* DTOs:
* Tests:

````

Document API changes when:

- Endpoint is new.
- Request changes.
- Response changes.
- Error format changes.
- Validation changes.
- Auth changes.
- Pagination/filter/sort changes.

---

## Architecture Documentation

Use architecture docs for decisions that affect structure.

Document:

- Why a structure exists.
- Where code should go.
- What should not be done.
- What alternatives were considered.
- What tradeoffs exist.

Do not create architecture docs for tiny local decisions.

---

## ADR Template

Use ADRs for meaningful architectural decisions.

```md
# ADR: <Decision Title>

## Status

Proposed / Accepted / Superseded

## Context

What problem are we solving?

## Decision

What did we decide?

## Consequences

What gets better?
What gets harder?
What must be watched?

## Alternatives Considered

### Option A

Pros:
Cons:

### Option B

Pros:
Cons:
````

Good ADR topics:

* State management decision.
* API error format.
* Folder structure.
* Authentication approach.
* Map library choice.
* Figma-to-Angular workflow.
* Testing framework choice.

Bad ADR topics:

* One variable name.
* One button style.
* One temporary fix.

---

## Figma Documentation

For Figma-driven work, document:

```text
Figma file:
Page:
Frame:
Node ID:
Component:
Variant:
MCP used: Figma Dev MCP
Implemented scope:
Known differences:
Responsive assumptions:
Missing assets:
```

This helps reviewers verify that the UI was based on the correct design.

Do not say “based on Figma” without identifying the exact source.

---

## Security Documentation

Document security-sensitive changes.

Include:

```text
What changed:
Why:
Auth impact:
Authorization impact:
Validation impact:
Secrets/config impact:
Logging impact:
Risk:
Rollback:
```

Never document real secrets.

Use placeholders:

```text
JWT_SECRET=<set-in-environment>
DATABASE_PASSWORD=<set-in-secret-manager>
```

---

## Environment Documentation

When adding config/env variables, document:

```text
Name:
Required:
Environment:
Example:
Secret: Yes/No
Description:
```

Example:

```md
| Name | Required | Secret | Example | Description |
|---|---|---|---|---|
| `API_BASE_URL` | Yes | No | `http://localhost:8080/api` | Backend API base URL |
| `JWT_SECRET` | Yes | Yes | `<set-in-environment>` | JWT signing secret |
```

Do not include real production values.

---

## Build and Test Documentation

Document commands exactly.

Backend:

```bash
cd backend
./mvnw test
./mvnw clean verify
./mvnw spring-boot:run
```

Frontend:

```bash
cd frontend
npm run test
npm run build
npm run start
```

Only document commands that exist.

If unsure, inspect:

```text
backend/pom.xml
frontend/package.json
```

---

## Release Notes

Use release notes for deployable changes.

Template:

```md
# Release <version>

## Date

YYYY-MM-DD

## Summary

Short release summary.

## Added

- ...

## Changed

- ...

## Fixed

- ...

## Removed

- ...

## API Changes

- ...

## Config Changes

- ...

## Validation

- Backend:
- Frontend:
- CI:

## Risk

Low / Medium / High

## Rollback

- ...
```

Use `git-release` skill for release readiness.

---

## Changelog

If the project uses `CHANGELOG.md`, keep entries concise and user-relevant.

Suggested categories:

```md
## Added
## Changed
## Fixed
## Removed
## Security
```

Do not include every internal refactor unless it matters to users or release risk.

---

## PR Description Documentation

A good PR description should include:

```md
## Summary

- ...

## Changes

- ...

## Validation

- ...

## API Impact

- None, or describe.

## UI / Figma

- None, or Figma file/page/frame.

## Risk

- Low/Medium/High.

## Rollback

- ...
```

This is especially important for full-stack, API, security, or release-sensitive changes.

---

## Inline Comments

Use comments sparingly.

Good comments explain why:

```typescript
// Required because backend returns distance in meters, but UI displays kilometers.
```

Bad comments repeat what code says:

```typescript
// Increment i by 1
i++;
```

Add comments when:

* Business rule is not obvious.
* Security reason exists.
* Legal/regulatory reason exists.
* Workaround exists.
* External system constraint exists.
* Future developer might “simplify” incorrectly.

---

## Code Examples in Docs

Code examples should be:

* Short.
* Correct.
* Current.
* Copy-paste safe when possible.
* Clearly marked as examples.
* Free of secrets.
* Consistent with project style.

Do not include giant code blocks when a short example explains the rule.

---

## Writing Style

Use direct language.

Prefer:

```text
Use constructor injection.
```

Avoid:

```text
It may generally be considered a good idea to possibly use constructor injection.
```

Use:

* Clear headings.
* Short paragraphs.
* Bullets when helpful.
* Tables for structured config.
* Code blocks for commands.
* Examples for rules.

Avoid:

* Long vague paragraphs.
* Marketing language.
* Unnecessary theory.
* Unexplained acronyms.
* Contradictory rules.

---

## Updating Existing Docs

Before updating docs:

1. Read the current file.
2. Check nearby documentation.
3. Avoid duplicating content.
4. Update stale instructions.
5. Keep style consistent.
6. Remove contradictions.
7. Verify commands/paths.
8. Add examples if useful.

Do not add another doc if updating an existing one is better.

---

## Documentation Review Checklist

Before finishing documentation work, check:

* Is it accurate?
* Is it current?
* Is it specific?
* Is it useful?
* Are paths correct?
* Are commands correct?
* Are examples safe?
* Are secrets excluded?
* Is the target audience clear?
* Does it duplicate another doc?
* Does it contradict another doc?
* Is it close to the code it describes?
* Does it explain important risks or assumptions?

---

## Common Anti-Patterns

Avoid:

* Outdated commands.
* Fake examples that do not match project structure.
* Vague “best practices” with no action.
* Duplicating the same rule in many places.
* Contradicting `AGENTS.md`.
* Putting agent behavior inside code docs.
* Putting project specs inside individual agents.
* Including real secrets.
* Documenting features that do not exist.
* Writing long docs nobody can scan.
* Creating ADRs for tiny choices.
* Saying “based on Figma” without file/page/frame/node.
* Saying “tests pass” without command evidence.

---

## Output Expectations

When completing documentation work, summarize:

```text
Summary
- What documentation was created or updated.

Files Changed
- path: purpose.

Key Content
- Setup:
- API:
- Architecture:
- Security:
- Figma:
- Release:

Validation
- Commands or paths verified.
- If not verified, explain why.

Risk
- Any stale/unknown assumptions.

Suggested Commit
- docs(...): ...
```

---

## Final Rule

Act like a senior technical writer who understands the code.

Documentation should reduce confusion, prevent mistakes, and help the next person or agent work faster without guessing.
