# Git and Deployment Specification

## Purpose

This document defines the project-wide Git, release, and deployment standards for this repository.

It applies to:

* Branch creation.
* Commit messages.
* Pull requests.
* Code review.
* Validation before merge.
* Release preparation.
* Tags and versions.
* Deployment readiness.
* Rollback planning.
* Hotfixes.
* Secrets review.
* CI/CD expectations.
* OpenCode-generated Git/release/deploy work.

This file is a project specification.
It defines the standards that must be respected before code is merged, released, or deployed.

For tactical Git/release work, use:

```text id="k30ilq"
.opencode/skills/git-release/SKILL.md
```

---

## Project Context

This repository uses:

```text id="w4h9x8"
Frontend:
- Angular 21
- TypeScript
- npm scripts

Backend:
- Java 21
- Spring Boot
- Maven

Process:
- Git
- Pull requests
- Validation before merge/release
- OpenCode agents and skills
```

Expected high-level repository structure:

```text id="w4iu4o"
/
├── backend/
├── frontend/
├── AGENTS.md
└── .opencode/
    ├── agents/
    ├── skills/
    └── specs/
```

---

## Core Principles

### 1. Git History Must Be Reviewable

Every commit should help a reviewer understand what changed and why.

Avoid vague commits such as:

```text id="htslbc"
update
fix
changes
final
stuff
```

Use clear commits such as:

```text id="xcapzl"
feat(frontend): add branch locator screen
fix(api): align customer response contract
test(backend): cover radius validation
docs(specs): add git deploy specification
```

---

### 2. Deployments Must Be Intentional

A Git push is not automatically a deployment decision.

Before deployment, confirm:

```text id="z1bjn7"
Target branch
Target environment
Commit SHA
Version/tag
Validation status
Configuration impact
Database impact
Rollback plan
Approval status
```

Do not treat deploy as a casual final step.

---

### 3. Validation Is Part of Delivery

Code is not ready just because it compiles in the editor.

Before merge or release, run relevant validation.

Backend:

```bash id="h578jp"
cd backend
./mvnw test
./mvnw clean verify
```

Frontend:

```bash id="qmye9f"
cd frontend
npm run test
npm run build
npm run lint
```

Use actual project commands from `pom.xml` and `package.json`.

Do not claim validation passed unless it was actually run.

---

### 4. Secrets Must Never Enter Git

Never commit:

```text id="gkaq1b"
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
tokens
passwords
API keys
private certificates
production credentials
```

If a secret enters Git, removing it in a later commit is not enough.
The secret must be considered exposed and rotated.

---

## Branch Strategy

Follow the repository’s existing branch strategy when present.

Common branch roles:

| Branch            | Purpose                                   |
| ----------------- | ----------------------------------------- |
| `main` / `master` | Production-ready or primary stable branch |
| `develop`         | Integration branch for upcoming work      |
| `feature/*`       | Feature work                              |
| `bugfix/*`        | Non-production bug fixes                  |
| `hotfix/*`        | Urgent production fixes                   |
| `release/*`       | Release stabilization                     |
| `docs/*`          | Documentation-only work                   |
| `chore/*`         | Maintenance work                          |

Do not create branches from stale or unrelated branches.

Before creating a branch:

```bash id="i4bnr8"
git status
git branch --show-current
git fetch
```

---

## Branch Naming Standards

Use kebab-case and a meaningful description.

Recommended formats:

```text id="n7hlgm"
feature/<ticket>-short-description
bugfix/<ticket>-short-description
hotfix/<ticket>-short-description
release/<version>
docs/<short-description>
chore/<short-description>
refactor/<short-description>
test/<short-description>
```

Examples:

```text id="l4a1y5"
feature/branch-locator-screen
feature/123-branch-search-api
bugfix/customer-validation-error
hotfix/login-token-refresh
release/v1.4.0
docs/update-api-contracts
```

Avoid:

```text id="j844zs"
fix
new
test
branch1
luis
final
prueba
```

---

## Creating a Branch

Use the correct base branch.

Example from `develop`:

```bash id="swwqt7"
git switch develop
git pull
git switch -c feature/branch-locator-screen
```

Alternative:

```bash id="f4ghch"
git checkout develop
git pull
git checkout -b feature/branch-locator-screen
```

Rules:

* Confirm current branch before creating a new one.
* Pull latest base branch before branching.
* Do not branch from unrelated work.
* Do not keep long-lived feature branches stale.

---

## Commit Standards

Use Conventional Commits.

Format:

```text id="oibjvy"
<type>(<scope>): <description>
```

Common types:

| Type       | Use                                        |
| ---------- | ------------------------------------------ |
| `feat`     | New feature                                |
| `fix`      | Bug fix                                    |
| `test`     | Test-only change                           |
| `docs`     | Documentation                              |
| `refactor` | Code restructuring without behavior change |
| `style`    | Formatting only                            |
| `build`    | Build/dependency changes                   |
| `ci`       | CI/CD changes                              |
| `chore`    | Maintenance                                |
| `perf`     | Performance improvement                    |
| `security` | Security hardening if accepted by project  |
| `revert`   | Revert previous commit                     |

Recommended scopes:

```text id="wirqzd"
frontend
backend
api
tests
docs
security
build
ci
release
figma
architecture
```

Examples:

```text id="jldfhs"
feat(frontend): add branch locator page
feat(backend): add branch search endpoint
fix(api): align branch response fields
test(frontend): cover branch search form
test(backend): cover branch radius validation
docs(figma): document branch locator design source
build(backend): configure java 21 compiler
ci: run frontend build on pull requests
```

---

## Commit Quality Rules

A commit should be:

* Focused.
* Reviewable.
* Honest.
* Small enough to understand.
* Related to one logical change.

Do not mix unrelated work.

Bad:

```text id="ikkb25"
feat: add map screen, update dependencies, fix login, reformat backend
```

Better:

```text id="yt357e"
feat(frontend): add map screen
fix(auth): handle expired login token
build(frontend): update map dependency
style(backend): format customer service
```

---

## Staging Rules

Before staging:

```bash id="dd5fi8"
git status
git diff
```

Before committing staged changes:

```bash id="wrcxwa"
git diff --staged
```

Prefer staging specific files:

```bash id="hlxqja"
git add frontend/src/app/features/branches/branch.service.ts
git add frontend/src/app/features/branches/branch.service.spec.ts
```

Use `git add .` only after reviewing the entire diff.

Use interactive staging when splitting changes:

```bash id="t3putr"
git add -p
```

---

## Pull Request Standards

A pull request must explain:

```text id="h3a8es"
What changed
Why it changed
How it was validated
API impact
Security impact
UI/Figma impact
Risk
Rollback notes if needed
```

Do not open vague PRs with no context.

---

## Pull Request Template

Use this structure when no project template exists:

```md id="zh4iki"
## Summary

- ...

## Changes

- ...

## Validation

- [ ] Backend tests
- [ ] Frontend tests
- [ ] Build
- [ ] Manual review

## API Impact

- None, or describe method/path/request/response/status/error changes.

## Security Impact

- None, or describe auth/config/secrets/logging/input impact.

## UI / Figma

- None, or include Figma file/page/frame/node and screenshots.

## Risk

- Low/Medium/High:
- Reason:

## Rollback

- ...
```

---

## Pull Request Review Checklist

Before approving or merging a PR, check:

```text id="nnps0b"
Scope:
- Does the diff match the request?
- Are unrelated changes excluded?

Quality:
- Is code readable?
- Are names clear?
- Are existing patterns followed?
- Are dependencies justified?

Backend:
- Are controllers/services/repositories separated?
- Are DTOs used?
- Are validations present?
- Are errors safe?

Frontend:
- Are components focused?
- Are services typed?
- Is any avoided?
- Are loading/error/empty states handled?

API:
- Are backend DTOs and TypeScript models aligned?
- Are status codes correct?
- Are error shapes consistent?

Security:
- Are secrets absent?
- Is backend authorization enforced?
- Are logs safe?
- Is input validated?

Tests:
- Are meaningful tests added/updated?
- Were validation commands run?

Release:
- Is risk documented?
- Is rollback clear if needed?
```

---

## Merge Standards

Follow the repository’s merge policy.

Common merge strategies:

```text id="w2gzwa"
Merge commit
Squash merge
Rebase merge
```

Rules:

* Do not merge failing CI unless explicitly approved and documented.
* Do not merge unresolved review comments.
* Do not rewrite shared branch history unless the team allows it.
* Do not merge broad unreviewed changes.
* Do not merge code with known secret exposure.

---

## CI/CD Standards

CI/CD should validate changes before merge or deploy.

Possible CI files:

```text id="j16up7"
.github/workflows/
.gitlab-ci.yml
Jenkinsfile
azure-pipelines.yml
Dockerfile
docker-compose.yml
```

CI should generally check:

```text id="q44vg1"
Backend test/build
Frontend test/build
Lint if configured
Dependency installation
Security/secrets checks if configured
Artifact generation if applicable
```

Do not weaken CI just to make a PR pass.

If CI changes, document:

```text id="udwoms"
What changed
Why
Affected branches
Affected environments
Validation impact
Rollback
```

---

## Validation Standards

Use validation appropriate to the change.

### Backend Change

Run:

```bash id="ho9m6a"
cd backend
./mvnw test
```

For broader validation:

```bash id="d3o93f"
cd backend
./mvnw clean verify
```

### Frontend Change

Run scripts that exist in `package.json`.

Common:

```bash id="rc7l24"
cd frontend
npm run test
npm run build
npm run lint
```

### Full-Stack Change

Run both backend and frontend validation.

```text id="v1f5c7"
Backend tests/build
Frontend tests/build
API contract review
Security review if relevant
```

### Docs-Only Change

Validation may include:

```text id="c4qzfr"
Path review
Command review
Link review if links are included
No code tests required
```

Do not pretend code tests were run for docs-only changes.

---

## Release Branch Standards

Release branches should be used for stabilization.

Recommended names:

```text id="wsopxn"
release/v1.4.0
release/1.4.0
release/2026-06-22
```

A release branch may include:

* Final bug fixes.
* Version updates.
* Changelog updates.
* Release notes.
* Configuration documentation.
* Deployment validation.

A release branch should not include:

* New unrelated features.
* Broad refactors.
* Unreviewed dependency changes.
* Experimental UI changes.

---

## Versioning Standards

Use the project’s existing versioning scheme.

If semantic versioning is used:

```text id="q7bx94"
MAJOR.MINOR.PATCH
```

Guidance:

| Change                      | Version Impact                    |
| --------------------------- | --------------------------------- |
| Breaking change             | Major                             |
| Backward-compatible feature | Minor                             |
| Bug fix                     | Patch                             |
| Security patch              | Patch or minor depending on scope |

Examples:

```text id="uwr3vw"
v1.4.0
v1.4.1
v2.0.0
```

If date-based versioning is used, follow that convention.

Do not invent a new versioning approach if one already exists.

---

## Tag Standards

Tags mark release points.

Common tag format:

```text id="tv8npf"
v1.4.0
```

Create annotated tag:

```bash id="irsk5w"
git tag -a v1.4.0 -m "Release v1.4.0"
git push origin v1.4.0
```

Rules:

* Tag only validated release commits.
* Do not tag unreviewed code.
* Do not tag a dirty working tree.
* Do not reuse or move released tags casually.
* Document the release associated with the tag.

---

## Changelog Standards

If the project uses a changelog, update it for release-relevant changes.

Suggested sections:

```md id="fg9yzn"
## Added
## Changed
## Fixed
## Removed
## Security
```

Example:

```md id="eu9tqm"
## Added

- Added branch locator screen.
- Added branch search endpoint.

## Fixed

- Fixed search radius validation.

## Security

- Prevented unauthorized access to branch admin endpoint.
```

Do not include noisy internal details unless they matter for release.

---

## Release Notes Standards

Release notes should include:

```md id="an421b"
# Release <version>

## Date

YYYY-MM-DD

## Summary

Short release summary.

## Changes

- ...

## API Changes

- ...

## Configuration Changes

- ...

## Database Changes

- ...

## Validation

- Backend:
- Frontend:
- CI:

## Known Risks

- ...

## Rollback

- ...
```

Release notes must be honest about validation and risk.

---

## Environment Standards

Common environments:

```text id="bsp5dy"
local
dev
qa
stage
preprod
prod
```

For each deployment, identify:

```text id="l4fu5e"
Environment:
Branch:
Commit SHA:
Version/tag:
Config changes:
Secrets required:
Database changes:
Rollback:
```

Do not assume local behavior means production readiness.

---

## Deployment Readiness Checklist

Before deploy, confirm:

```text id="sdmnww"
Git:
- Correct branch.
- Correct commit SHA.
- Clean working tree.
- Tag/version identified if release.

Validation:
- Backend validation completed.
- Frontend validation completed.
- CI status reviewed.
- Manual UI review completed if visual change.

API:
- Contract changes documented.
- Frontend/backend alignment checked.

Security:
- Secrets absent from Git.
- Config safe.
- Auth/authorization reviewed.
- Logs/errors safe.

Config:
- Required environment variables documented.
- No production secrets committed.
- Environment-specific values confirmed.

Database:
- Migration required: Yes/No.
- Rollback impact understood.

Release:
- Changelog/release notes updated if needed.
- Rollback plan documented.
- Approvals obtained if required.
```

---

## Deployment Notes Template

Use this when preparing deployment notes:

```md id="g6y2t1"
# Deployment Notes

## Target

- Environment:
- Branch:
- Commit SHA:
- Version/tag:

## Summary

- ...

## Changes Included

- ...

## Validation

- Backend:
- Frontend:
- CI:
- Manual:

## Configuration

- New variables:
- Changed variables:
- Secrets required:

## Database

- Migration:
- Rollback impact:

## Security

- Auth impact:
- Secrets:
- Logging/errors:

## Rollback Plan

- Previous version/tag:
- Steps:
- Limitations:

## Known Risks

- ...
```

---

## Rollback Standards

Every release should have a rollback plan.

Rollback plan must identify:

```text id="spztxa"
Previous stable version/tag
How to redeploy previous version
Database migration impact
Config rollback
Feature flag rollback if used
Manual cleanup if needed
Known rollback limitations
```

Example:

```text id="mbtdix"
Rollback:
- Redeploy tag v1.3.2.
- No database migration included.
- No config change included.
```

If database migrations are involved, rollback risk must be explicit.

---

## Hotfix Standards

Use hotfixes for urgent production fixes.

Hotfix workflow:

```text id="f6v8nm"
1. Create hotfix branch from production source.
2. Reproduce issue or identify cause.
3. Add regression test when meaningful.
4. Apply smallest safe fix.
5. Run targeted validation.
6. Run broader validation if risk requires it.
7. Prepare PR with risk and rollback notes.
8. Merge according to policy.
9. Tag patch release if applicable.
10. Back-merge/cherry-pick into develop if required.
11. Document follow-up if needed.
```

Hotfix branch example:

```text id="bm6x44"
hotfix/login-token-refresh
```

Hotfix commit example:

```text id="jddprx"
fix(auth): refresh expired login token
```

Do not include broad refactors in hotfixes.

---

## Configuration and Secrets Review

Before deployment, review:

```text id="eswptk"
backend/src/main/resources/application*.yml
backend/src/main/resources/application*.properties
frontend/src/environments/
.env*
Docker files
CI/CD variables
```

Rules:

* Do not commit real production secrets.
* Document new environment variables.
* Use placeholders in docs.
* Keep frontend config public-safe.
* Keep backend secret values externalized.
* Confirm CI/CD variables exist before deploy.

---

## Dependency Change Release Rules

Dependency changes require additional care.

Backend dependency files:

```text id="nuj67s"
backend/pom.xml
```

Frontend dependency files:

```text id="grbq1u"
frontend/package.json
package-lock.json
pnpm-lock.yaml
yarn.lock
```

Before release with dependency changes:

```text id="qtlzyn"
Why was dependency added/updated?
Is it compatible?
Was lockfile updated correctly?
Was build/test run?
Are vulnerabilities known?
Does deploy artifact change?
Is rollback simple?
```

Do not hide dependency changes inside unrelated commits.

---

## Database Migration Rules

If database migrations exist or are added, document:

```text id="llzsjp"
Migration file:
Purpose:
Backward compatible: Yes/No
Rollback possible: Yes/No
Data loss risk:
Downtime risk:
Validation:
```

Rules:

* Do not deploy destructive migrations casually.
* Do not assume rollback is possible after data changes.
* Coordinate backend release with migration timing.
* Document manual steps if needed.

---

## Artifact Standards

If CI/CD produces artifacts, document:

```text id="i4eyyp"
Backend artifact:
Frontend artifact:
Docker image:
Version/tag:
Build command:
Storage location:
Deployment target:
```

Do not commit build artifacts like:

```text id="m1zqc8"
target/
dist/
node_modules/
coverage/
```

unless the project explicitly tracks them.

---

## Docker / Container Notes

If Docker is used, review:

```text id="ga7j10"
Dockerfile
docker-compose.yml
Image tags
Build args
Runtime env vars
Secrets handling
Ports
Health checks
Base images
```

Rules:

* Do not bake secrets into images.
* Do not use `latest` tags for production without policy.
* Document image version.
* Validate backend and frontend build inside expected environment if applicable.

---

## Figma/UI Release Rules

For UI releases based on Figma, include:

```text id="w1xzi3"
Figma file:
Page:
Frame:
Node ID:
Screenshots if useful:
Known visual differences:
Responsive review:
Accessibility notes:
```

Use:

```text id="bq1wp2"
Figma Dev MCP
```

Do not release UI changes based only on memory if Figma is the source.

---

## Security Release Rules

Before release, check:

```text id="zgzude"
No secrets committed
No sensitive logs
No raw backend errors
No unsafe CORS
Auth/authorization checked
Frontend guards not treated as backend security
File upload/download reviewed if present
Dependency changes reviewed
Rollback exists
```

Security-sensitive release notes should explain risk without exposing sensitive details.

---

## Common Anti-Patterns

Avoid:

* Committing directly to protected branches.
* Creating vague branches.
* Using vague commit messages.
* Mixing unrelated work in one commit.
* Using `git add .` without reviewing diff.
* Opening PRs without validation notes.
* Merging failing CI without documented approval.
* Tagging unvalidated code.
* Reusing release tags casually.
* Deploying without rollback notes.
* Committing secrets.
* Committing generated artifacts.
* Hiding dependency changes.
* Releasing API breaking changes without frontend updates.
* Releasing UI changes without Figma/source notes.
* Weakening CI to pass a release.
* Broad refactors inside hotfixes.

---

## Git Review Checklist

Before finalizing Git work:

```text id="nqmig7"
- Current branch is correct.
- Branch name is meaningful.
- Diff is reviewed.
- Staged files are intentional.
- No secrets.
- No accidental generated files.
- Commit message is conventional.
- Changes are logically grouped.
- Tests are added/updated where needed.
- Validation is documented.
```

---

## Deployment Review Checklist

Before deployment:

```text id="uk32l0"
- Correct environment.
- Correct branch.
- Correct commit SHA.
- Version/tag identified.
- Backend validation complete.
- Frontend validation complete.
- CI reviewed.
- API changes documented.
- Config changes documented.
- Secrets handled externally.
- Database impact reviewed.
- Security impact reviewed.
- Rollback documented.
- Known risks documented.
```

---

## Output Expectations

When Git, release, or deployment work is completed, summarize:

```text id="bn1cam"
Summary
- What Git/release/deploy work was prepared or reviewed.

Git State
- Branch:
- Commit SHA:
- Changed files:
- Staged files:

Validation
- Backend:
- Frontend:
- CI:
- Manual:
- If not run, explain why.

Release/Deploy
- Environment:
- Version/tag:
- Config changes:
- Database changes:
- API changes:
- Security impact:

Rollback
- Previous version/tag:
- Steps:
- Limitations:

Risk
- Low/Medium/High and why.

Suggested Commit
- docs(deploy): ...
- chore(release): ...
- fix(...): ...
```

---

## Final Rule

Git history, validation evidence, deployment notes, and rollback planning are part of engineering quality.

Do not merge, tag, release, or deploy changes that are unclear, unvalidated, unsafe, or impossible to roll back without documenting the risk.
