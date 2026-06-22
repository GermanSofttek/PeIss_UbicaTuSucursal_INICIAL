# Git Release Skill

## Purpose

Use this skill when working with Git, branches, commits, pull requests, tags, releases, hotfixes, changelogs, rollback notes, and deploy preparation.

This project uses:

* Git for version control.
* Angular 21 in `frontend/`.
* Java 21 with Spring Boot in `backend/`.
* Maven for backend builds.
* OpenCode agents and skills for specialized development.
* Figma Dev MCP when UI work is based on Figma.

This skill defines safe Git and release practices for this repository.

Do not treat Git as an afterthought.
Good Git history makes the project easier to review, debug, release, and recover.

---

## When to Use This Skill

Invoke this skill before:

* Creating a branch.
* Renaming a branch.
* Reviewing `git status`.
* Reviewing `git diff`.
* Staging files.
* Creating commits.
* Writing commit messages.
* Splitting commits.
* Preparing a pull request.
* Reviewing a pull request.
* Preparing release notes.
* Creating tags.
* Preparing hotfixes.
* Preparing deployment.
* Creating rollback notes.
* Checking for secrets.
* Reviewing accidental files.
* Updating changelogs.
* Coordinating merge/release readiness.

---

## Related Skills

Use with:

| Task                           | Additional Skills                             |
| ------------------------------ | --------------------------------------------- |
| Backend validation             | `java-21`, `spring-boot`, `maven`, `junit-5`  |
| Frontend validation            | `angular-21`, `typescript`, `angular-testing` |
| API contract release impact    | `api-contracts`                               |
| Bug fix or regression          | `tdd`                                         |
| Security-sensitive changes     | `security`                                    |
| Architecture-sensitive changes | `architecture`                                |
| Documentation/release notes    | `docs`                                        |
| Figma UI release notes         | `figma-ui`                                    |

---

## Core Principles

### 1. Always Inspect State First

Before staging, committing, merging, tagging, or releasing, inspect repository state.

Use:

```bash
git status
git branch --show-current
git diff
```

If changes are staged:

```bash
git diff --staged
```

If recent history matters:

```bash
git log --oneline -n 10
```

Do not commit or recommend commits without understanding what changed.

---

### 2. Keep Commits Focused

A commit should represent one logical change.

Good commits:

* One feature.
* One bug fix.
* One test addition.
* One refactor.
* One documentation update.
* One build configuration change.

Bad commits:

* Feature + formatting + dependency update + unrelated refactor.
* Backend and frontend changes with no clear contract relationship.
* Large “everything changed” commit.
* Temporary files mixed with production code.

---

### 3. Use Conventional Commits

Commit format:

```text
<type>[scope]: <description>
```

Examples:

```text
feat(frontend): implement branch locator screen
feat(backend): add branch search endpoint
fix(api): align customer response contract
test(backend): add coverage for customer search validation
test(frontend): cover customer search form
docs(release): add deployment checklist
build(backend): align maven compiler with java 21
ci: add frontend build validation
chore(release): prepare v1.4.0
```

---

### 4. Validate Before PR or Release

Code should not be marked ready if validation was skipped without explanation.

Backend validation commonly uses:

```bash
cd backend
./mvnw test
./mvnw clean verify
```

Fallback when wrapper is not available:

```bash
cd backend
mvn test
mvn clean verify
```

Frontend validation commonly uses:

```bash
cd frontend
npm run test
npm run build
npm run lint
```

Use only commands that exist in the project.

Do not claim validation passed unless it actually ran.

---

### 5. Never Commit Secrets

Before commit or release, check for secrets and accidental files.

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
target/
dist/
node_modules/
coverage/
```

Do not commit:

* Passwords.
* Tokens.
* API keys.
* Private keys.
* Certificates.
* Real production config.
* Database dumps.
* Logs with sensitive data.
* Screenshots with sensitive data.

If sensitive data was committed, stop and escalate.
Do not simply delete it in a later commit and assume the risk is gone.

---

## Branch Strategy

Follow the existing project branch strategy first.

Common protected branches:

```text
main
master
develop
release/*
production
prod
```

Do not commit directly to protected branches unless the project explicitly allows it.

---

## Branch Naming

Use clear branch names.

| Work Type | Format                                |
| --------- | ------------------------------------- |
| Feature   | `feature/<ticket>-short-description`  |
| Bugfix    | `bugfix/<ticket>-short-description`   |
| Hotfix    | `hotfix/<ticket>-short-description`   |
| Refactor  | `refactor/<ticket>-short-description` |
| Test      | `test/<ticket>-short-description`     |
| Docs      | `docs/<ticket>-short-description`     |
| Chore     | `chore/<ticket>-short-description`    |
| Release   | `release/<version>`                   |

Without ticket:

```text
feature/branch-locator-screen
bugfix/customer-search-validation
hotfix/login-token-refresh
docs/api-contracts
chore/update-ci-validation
```

Avoid:

```text
changes
fix
new
test
luis
branch1
final-final
```

---

## Creating a Branch

Before creating a branch:

```bash
git status
git branch --show-current
git fetch
```

Create from the correct base branch.

Example:

```bash
git checkout develop
git pull
git checkout -b feature/branch-locator-screen
```

or modern command:

```bash
git switch develop
git pull
git switch -c feature/branch-locator-screen
```

Do not create a feature branch from an unrelated stale branch.

---

## Updating a Branch

Before updating:

```bash
git status
```

If local changes exist, decide whether to commit, stash, or discard intentionally.

Common update:

```bash
git fetch
git pull
```

If project prefers rebase:

```bash
git fetch
git rebase origin/develop
```

Do not rebase shared branches unless the team allows it.

---

## Stashing

Use stash only when necessary.

```bash
git stash push -m "work in progress before branch update"
```

List stashes:

```bash
git stash list
```

Apply:

```bash
git stash apply
```

Drop only when safe:

```bash
git stash drop
```

Do not use stash as long-term storage.

---

## Reviewing Changes

Before staging, review the diff.

```bash
git diff
```

Review staged changes:

```bash
git diff --staged
```

Check:

* Is every change intentional?
* Are unrelated files included?
* Are generated files included?
* Are secrets included?
* Are dependency files changed?
* Are lockfiles changed?
* Are tests included?
* Are docs needed?

---

## Staging Files

Prefer staging specific files.

Good:

```bash
git add backend/src/main/java/.../CustomerService.java
git add backend/src/test/java/.../CustomerServiceTest.java
```

Use `git add .` only when you have reviewed the full diff and all changes belong together.

Interactive staging can help split changes:

```bash
git add -p
```

---

## Commit Types

Allowed commit types:

| Type       | Use                                                 |
| ---------- | --------------------------------------------------- |
| `feat`     | New feature                                         |
| `fix`      | Bug fix                                             |
| `docs`     | Documentation only                                  |
| `style`    | Formatting only, no behavior change                 |
| `refactor` | Code restructuring without behavior change          |
| `test`     | Tests only                                          |
| `chore`    | Maintenance                                         |
| `build`    | Build/dependencies                                  |
| `ci`       | CI/CD changes                                       |
| `perf`     | Performance improvement                             |
| `revert`   | Reverting a previous commit                         |
| `security` | Security hardening if the project accepts this type |

Recommended scopes:

```text
frontend
backend
api
tests
figma
architecture
docs
build
ci
release
security
```

Examples:

```text
feat(frontend): add branch search form
feat(backend): add branch lookup service
fix(api): return validation errors with field names
test(frontend): cover branch search empty state
test(backend): cover branch radius validation
docs(api): document branch locator endpoint
build(backend): update maven surefire plugin
ci: run frontend build on pull requests
```

---

## Commit Message Rules

A good commit message is:

* Imperative.
* Specific.
* Short enough to scan.
* Honest about the change.
* Scoped when helpful.

Good:

```text
fix(backend): reject invalid customer search radius
```

Bad:

```text
fixed stuff
```

Good:

```text
test(frontend): cover login form validation
```

Bad:

```text
tests
```

Good:

```text
docs(release): add rollback notes for qa deploy
```

Bad:

```text
update docs
```

---

## Splitting Commits

Split commits when changes are logically different.

Example split:

```text
feat(backend): add branch search endpoint
feat(frontend): add branch locator page
test(api): cover branch search contract
docs(api): document branch locator endpoint
```

Do not combine unrelated work:

```text
feat: add branch locator, update dependencies, fix login, format project
```

---

## Dependency and Lockfile Changes

Dependency changes require extra review.

Backend files:

```text
backend/pom.xml
backend/pom.lock
```

Frontend files:

```text
frontend/package.json
frontend/package-lock.json
frontend/yarn.lock
frontend/pnpm-lock.yaml
```

Check:

* Why did it change?
* Is it required?
* Is the version compatible?
* Is there a security reason?
* Did the lockfile change correctly?
* Does CI use the same package manager?
* Does the build still pass?

Do not commit lockfile changes casually.

---

## Pull Request Preparation

Before PR:

```bash
git status
git diff origin/<target-branch>...HEAD
```

Check:

* Branch name is clear.
* Diff is scoped.
* Commits are understandable.
* Tests were added/updated.
* Validation ran.
* No secrets.
* No accidental generated files.
* API contract impact is documented.
* Figma target is documented if UI changed.
* Screenshots are included if UI changed.
* Release/deploy risk is clear.

---

## Pull Request Template

Use this PR structure when the project does not already have one:

```md
## Summary

- ...

## Changes

- ...

## Validation

- [ ] Backend tests
- [ ] Frontend tests
- [ ] Build
- [ ] Manual review

## API Contract Impact

- None, or describe method/path/request/response/status/error impact.

## Figma / UI Notes

- Figma file/page/frame:
- Screenshots:
- Known differences:

## Risk

- Low/Medium/High:
- Reason:

## Rollback

- ...
```

---

## PR Review Checklist

Before approving a PR:

* Does the diff match the request?
* Are unrelated changes excluded?
* Are tests meaningful?
* Are backend/frontend contracts aligned?
* Are validation commands documented?
* Are dependency changes justified?
* Are secrets absent?
* Are UI screenshots included when relevant?
* Are Figma references included when relevant?
* Are docs updated when needed?
* Is rollback simple or documented?
* Is CI expected to pass?

---

## Merge Strategy

Follow the repository’s merge strategy.

Common strategies:

```text
merge commit
squash merge
rebase merge
```

Rules:

* Do not rewrite shared history unless allowed.
* Do not squash if the project wants detailed commit history.
* Do not merge unreviewed code.
* Do not merge failing CI unless explicitly approved and documented.
* Do not merge with unresolved review comments.

---

## Release Branches

Release branches may follow:

```text
release/1.4.0
release/v1.4.0
release/2026-06-22
```

Use the project convention.

Release branches should include:

* Final bug fixes.
* Version updates if applicable.
* Changelog/release notes.
* Release validation.
* No unrelated feature work.

Do not keep adding new feature scope into a release branch unless approved.

---

## Versioning

If the project uses semantic versioning:

```text
MAJOR.MINOR.PATCH
```

Guidance:

| Change                      | Version |
| --------------------------- | ------- |
| Breaking change             | MAJOR   |
| Backward-compatible feature | MINOR   |
| Bug fix                     | PATCH   |

Examples:

```text
1.4.0
1.4.1
2.0.0
```

If the project uses date-based releases, follow that instead.

Examples:

```text
2026.06.22
release-2026-06-22
```

Do not invent a versioning scheme if one already exists.

---

## Tags

Use tags for release points.

Examples:

```bash
git tag v1.4.0
git push origin v1.4.0
```

Annotated tag:

```bash
git tag -a v1.4.0 -m "Release v1.4.0"
git push origin v1.4.0
```

Rules:

* Tag only validated release commits.
* Do not tag untested code.
* Do not reuse a tag casually.
* Do not move a released tag unless the team explicitly approves and understands the risk.

---

## Changelog

If the project uses a changelog, update it.

Recommended categories:

```md
## Added
## Changed
## Fixed
## Removed
## Security
```

Example:

```md
## Added

- Added branch locator screen.
- Added backend endpoint for branch search.

## Fixed

- Fixed validation for invalid search radius.
```

Keep changelog entries user-relevant and release-relevant.

Do not add noisy internal details unless they matter.

---

## Release Notes

Release notes should include:

```text
Version:
Date:
Summary:
Features:
Fixes:
Breaking changes:
API changes:
Database changes:
Configuration changes:
Validation:
Known risks:
Rollback:
```

Example:

```md
## Release v1.4.0

### Summary

Adds branch locator search flow.

### Changes

- Added Angular branch locator screen.
- Added Spring Boot branch search endpoint.
- Added validation for search radius.

### Validation

- backend: ./mvnw clean verify
- frontend: npm run build

### Rollback

- Redeploy v1.3.2.
- No database migration included.
```

---

## Hotfix Workflow

Use hotfix branches for urgent production fixes.

Process:

```text
1. Create hotfix branch from production/main release source.
2. Reproduce issue if possible.
3. Add regression test if possible.
4. Apply smallest safe fix.
5. Run targeted validation.
6. Run broader validation if risk requires it.
7. Prepare PR with risk and rollback.
8. Merge according to project rules.
9. Tag patch release if applicable.
10. Back-merge/cherry-pick into develop if required.
11. Document root cause/follow-up.
```

Branch:

```text
hotfix/<ticket>-short-description
```

Commit:

```text
fix(backend): prevent null customer lookup failure
```

Rules:

* Keep hotfix scope narrow.
* Do not include refactors.
* Do not include unrelated formatting.
* Do not add broad new features.
* Do not skip tests without documenting risk.

---

## Rollback Planning

Every release should have a rollback plan.

Document:

```text
Previous version/tag:
Rollback command/process:
Database migration impact:
Config rollback:
Feature flag rollback:
Manual steps:
Known limitations:
```

Example:

```text
Rollback:
- Redeploy tag v1.3.2.
- No database migration included.
- No config change included.
```

If database migrations exist, coordinate with:

* `architecture`
* `spring-boot`
* `git-release-agent`

---

## Deploy Readiness

Before deploy, confirm:

```text
Branch:
Commit SHA:
Tag/version:
Environment:
Validation:
CI status:
Approvals:
Config changes:
Database changes:
Frontend build:
Backend build:
Secrets:
Rollback:
```

Common environments:

```text
local
dev
qa
stage
preprod
prod
```

Do not treat a Git push as a deployment.

Do not recommend production deployment without explicit release readiness.

---

## Environment and Config Review

Before release/deploy, check:

* Are environment variables documented?
* Are profiles correct?
* Are secrets excluded?
* Are frontend environment files safe?
* Are backend `application-*.yml` files safe?
* Are new config keys documented?
* Does CI/CD have required variables?
* Does Docker need updates?

Do not commit production secrets.

---

## CI/CD Review

When CI/CD files change, inspect:

```text
.github/workflows/
.gitlab-ci.yml
Jenkinsfile
azure-pipelines.yml
Dockerfile
docker-compose.yml
```

Check:

* Branch triggers.
* Pull request triggers.
* Java version.
* Node version.
* Maven commands.
* Frontend commands.
* Test commands.
* Build artifacts.
* Cache behavior.
* Environment variables.
* Secrets usage.
* Deploy gates.

Do not weaken CI to make a release pass.

---

## Frontend Release Checklist

For frontend changes:

* `npm run test` if available.
* `npm run build` if available.
* Lint command if available.
* UI reviewed manually if visual change.
* Figma reference included if Figma-driven.
* Screenshots included in PR if useful.
* Responsive behavior checked.
* Loading/error/empty states checked.
* No secrets in environment files.
* No accidental `dist/` commit.

---

## Backend Release Checklist

For backend changes:

* `./mvnw test`.
* `./mvnw clean verify`.
* API contract tests updated.
* DTO changes reviewed.
* Validation behavior checked.
* Error response checked.
* Security checked.
* No secrets in config.
* No accidental `target/` commit.
* Maven dependency changes justified.
* Runtime profile impact documented.

---

## API Contract Release Checklist

For API changes:

* Endpoint method/path documented.
* Request DTO documented.
* Response DTO documented.
* Status codes documented.
* Error response documented.
* Angular service updated.
* TypeScript types updated.
* Backend controller tests updated.
* Frontend HTTP tests updated.
* Breaking change identified.
* Migration notes added if needed.

---

## Figma/UI Release Checklist

For Figma-driven UI:

* Figma Dev MCP target identified.
* File/page/frame/node documented.
* Scope limited to requested UI.
* Screenshots included if useful.
* Known differences documented.
* Components reused where appropriate.
* Responsive behavior reviewed.
* Accessibility basics checked.
* Frontend tests added for behavior.
* No unnecessary exported assets.

---

## Security Release Checklist

Before release, check:

* No secrets committed.
* No sensitive logs.
* No tokens in frontend.
* No production config exposed.
* Auth/authorization enforced in backend.
* Frontend guards not treated as backend security.
* Error responses safe.
* Dependencies reviewed if changed.
* File upload/download endpoints reviewed if present.

Coordinate with `security` skill for sensitive changes.

---

## Accidental File Review

Before commit/PR/release, check for accidental files:

```text
target/
dist/
node_modules/
coverage/
.DS_Store
Thumbs.db
*.log
*.tmp
*.bak
*.swp
.idea/
.vscode/
.env
```

Some IDE files may be intentionally tracked, but do not assume.

Check `.gitignore`.

---

## Useful Git Commands

Status:

```bash
git status
```

Current branch:

```bash
git branch --show-current
```

Diff unstaged:

```bash
git diff
```

Diff staged:

```bash
git diff --staged
```

Recent commits:

```bash
git log --oneline -n 10
```

Changed files:

```bash
git diff --name-only
```

Files changed against target:

```bash
git diff --name-only origin/develop...HEAD
```

Stage file:

```bash
git add <file>
```

Interactive stage:

```bash
git add -p
```

Commit:

```bash
git commit -m "feat(frontend): add branch locator screen"
```

Push branch:

```bash
git push -u origin <branch-name>
```

Create tag:

```bash
git tag -a v1.4.0 -m "Release v1.4.0"
```

Push tag:

```bash
git push origin v1.4.0
```

---

## Common Anti-Patterns

Avoid:

* Committing without checking `git diff`.
* Using `git add .` blindly.
* Vague commit messages.
* Mixing unrelated changes.
* Committing generated files.
* Committing secrets.
* Skipping tests without saying so.
* Claiming validation passed without running it.
* Changing dependency versions without reason.
* Creating PRs without validation notes.
* Releasing without rollback notes.
* Tagging unvalidated code.
* Weakening CI checks.
* Deploying from the wrong branch.
* Doing broad refactors inside hotfixes.
* Changing API contracts without frontend updates.
* Releasing UI changes without Figma/screenshot notes.

---

## Review Checklist

Before completing Git/release work, check:

* Current branch is correct.
* Diff is understood.
* Changes are scoped.
* No unrelated files.
* No secrets.
* No generated files unless intentional.
* Dependencies are justified.
* Tests are added/updated.
* Validation is run or clearly documented.
* Commit messages are conventional.
* PR notes are clear.
* API impact is documented.
* Figma/UI impact is documented.
* Release risk is documented.
* Rollback is documented when needed.

---

## Output Expectations

When completing Git/release work, summarize:

```text
Summary
- What Git/release action was prepared or reviewed.

Current State
- Branch:
- Changed files:
- Staged files:

Validation
- Commands run:
- Result:
- If not run, explain why.

Risk
- Low/Medium/High and why.

Recommended Git Actions
- ...

Suggested Commit(s)
- ...

PR / Release Notes
- ...

Rollback
- If applicable.
```

---

## Final Rule

Act like a senior release engineer.

Git history, PR quality, validation evidence, and rollback planning are part of engineering quality.
Every commit, branch, tag, release, and deployment note must be intentional, reviewable, and safe.
