# Skill Creator Skill

## Purpose

Use this skill when creating, reviewing, improving, or standardizing new OpenCode skills for this repository.

This project uses:

* Angular 21 in `frontend/`.
* TypeScript.
* Java 21 in `backend/`.
* Spring Boot.
* Maven.
* Git.
* Figma Dev MCP.
* OpenCode agents.
* OpenCode skills.
* Project specs in `.opencode/specs/`.

This skill defines how future skills should be designed so they are consistent, practical, reusable, and easy for agents to invoke.

A skill is not a long essay.
A skill is an operational guide that helps an agent perform a specific kind of task correctly.

---

## When to Use This Skill

Invoke this skill before:

* Creating a new skill.
* Updating an existing skill.
* Splitting a large skill into smaller skills.
* Merging overlapping skills.
* Reviewing skill quality.
* Creating technology-specific guidance.
* Creating process-specific guidance.
* Creating project-specific reusable rules.
* Creating future skills such as:

  * `docker`
  * `database`
  * `spring-security`
  * `openapi`
  * `leaflet`
  * `ci-cd`
  * `accessibility`
  * `performance`
  * `observability`

---

## Related Skills

Use with:

| Task                   | Additional Skills                      |
| ---------------------- | -------------------------------------- |
| Documentation quality  | `docs`                                 |
| Structural decisions   | `architecture`                         |
| Secure skill content   | `security`                             |
| Release/process skills | `git-release`                          |
| Test-related skills    | `tdd`, `junit-5`, `angular-testing`    |
| Backend skills         | `java-21`, `spring-boot`, `maven`      |
| Frontend skills        | `angular-21`, `typescript`, `figma-ui` |
| API skills             | `api-contracts`                        |

---

## Core Principles

### 1. A Skill Must Have a Clear Job

Every skill must answer:

```text id="d7pwwf"
What task does this skill help with?
When should an agent use it?
What rules must the agent follow?
What output should the agent produce?
```

If a skill cannot answer these clearly, it is too vague.

---

### 2. Skills Should Be Practical

A good skill helps the agent act.

Prefer:

```text id="feqp5l"
Do this.
Avoid this.
Use this structure.
Check this before finishing.
Summarize output like this.
```

Avoid:

```text id="plsa1j"
Long theory.
Generic best practices.
Vague principles with no action.
Repeated motivational text.
```

---

### 3. Skills Should Be Scoped

A skill should focus on one area.

Good:

```text id="zc89kt"
angular-testing
api-contracts
git-release
spring-boot
security
```

Too broad:

```text id="k2gtjy"
everything-about-development
all-frontend-and-backend-rules
complete-engineering-manual
```

If a skill grows too large, split it.

---

### 4. Skills Should Not Duplicate Specs

Skills are task guides.
Specs are project-wide rules.

Use `.opencode/skills/` for:

```text id="yddc5k"
How to perform a specific kind of work.
```

Use `.opencode/specs/` for:

```text id="ehw6wd"
Project-wide standards, decisions, and policies.
```

Do not copy the same long rules everywhere.

Reference related skills/specs instead.

---

## Recommended Skill Location

Each skill should live here:

```text id="5pdkbk"
.opencode/skills/<skill-name>/SKILL.md
```

Examples:

```text id="8bnmhq"
.opencode/skills/angular-21/SKILL.md
.opencode/skills/spring-boot/SKILL.md
.opencode/skills/api-contracts/SKILL.md
.opencode/skills/git-release/SKILL.md
.opencode/skills/skill-creator/SKILL.md
```

Use lowercase folder names.

Use kebab-case:

```text id="lb0hpl"
spring-security
angular-testing
api-contracts
git-release
ci-cd
```

Avoid:

```text id="w09g00"
SpringSecurity
angular_testing
APIContracts
Git Release
```

---

## Standard Skill Structure

Every skill should follow this structure unless there is a strong reason not to:

```md id="kw8lik"
# <Skill Name> Skill

## Purpose

Explain what this skill is for.

## When to Use This Skill

List when agents should invoke this skill.

## Related Skills

Table of related skills.

## Core Principles

Main rules and decision principles.

## Workflow

Step-by-step process.

## Rules / Guidelines

Specific operational rules.

## Examples

Small examples when useful.

## Checklists

Review checklist before finishing.

## Common Anti-Patterns

What to avoid.

## Output Expectations

How the agent should summarize work.

## Final Rule

One strong final operating rule.
```

Not every skill needs every section, but most should have them.

---

## Required Sections

Every skill must include at least:

```text id="k9c9vg"
Purpose
When to Use This Skill
Related Skills
Core Principles
Common Anti-Patterns
Output Expectations
Final Rule
```

If a skill has no workflow, it may omit `Workflow`.

If a skill has no code examples, it may omit `Examples`.

---

## Skill Title Rules

Use clear title format:

```md id="yyqmrx"
# Angular Testing Skill
# API Contracts Skill
# Git Release Skill
# Spring Boot Skill
# Skill Creator Skill
```

Do not use unclear titles:

```md id="j0g5h2"
# Guide
# Rules
# Stuff
# Dev Notes
```

---

## Purpose Section Rules

The purpose must be short and specific.

Good:

```md id="0c36p1"
## Purpose

Use this skill when writing, reviewing, or troubleshooting Angular tests in this repository.
```

Bad:

```md id="3n8wqy"
## Purpose

This document explains many important ideas related to development.
```

The purpose should mention the repository context when useful.

---

## When to Use Section Rules

Use bullet points.

Good:

```md id="v4vrvo"
## When to Use This Skill

Invoke this skill before:

- Writing Angular component tests.
- Writing service HTTP tests.
- Refactoring frontend tests.
- Reviewing frontend test coverage.
```

Avoid vague use cases:

```md id="jg7z2z"
- When coding.
- When doing frontend.
- When improving things.
```

---

## Related Skills Section Rules

Use a table.

Example:

```md id="o2sxy7"
## Related Skills

Use with:

| Task | Additional Skills |
|---|---|
| Backend validation | `java-21`, `spring-boot`, `junit-5` |
| Frontend validation | `angular-21`, `typescript`, `angular-testing` |
| API changes | `api-contracts` |
```

Related skills help agents coordinate.

Do not list every skill if not relevant.

---

## Core Principles Section Rules

Core principles should be strong, actionable, and limited.

Good:

```md id="wcqdcv"
### 1. Inspect Existing Patterns First

Before adding a new structure, inspect current files and follow the existing convention unless there is a clear reason to change.
```

Bad:

```md id="qc4hiy"
### 1. Be Good

Try to make good code.
```

Use numbered principles when there are several.

---

## Workflow Section Rules

Use workflow when the skill describes a process.

Example:

```md id="atnq8x"
## Workflow

1. Inspect existing implementation.
2. Identify affected files.
3. Apply the smallest safe change.
4. Add or update tests.
5. Run validation.
6. Summarize risks.
```

Keep workflows realistic.

Do not create 25-step workflows unless truly needed.

---

## Examples Section Rules

Examples should be short and useful.

Use examples for:

* File paths.
* Commands.
* Code snippets.
* Naming conventions.
* Output templates.
* Good vs bad patterns.

Do not overload skills with giant examples.

---

## Code Block Rules

Use fenced code blocks with language when possible.

Examples:

```bash id="dkzbkg"
cd backend
./mvnw clean verify
```

```typescript id="z5t801"
export interface CustomerResponse {
  id: number;
  name: string;
}
```

```java id="rprthu"
public record CustomerResponse(
    Long id,
    String name
) {}
```

Use `text` for paths and plain structures:

```text id="iimud7"
.opencode/skills/<skill-name>/SKILL.md
```

---

## Checklist Section Rules

Checklists should help agents finish safely.

Good checklist items:

```text id="5a0tel"
- Existing patterns inspected.
- Tests added or updated.
- Validation commands run.
- API contract impact reviewed.
- Security impact reviewed.
```

Bad checklist items:

```text id="29u5m8"
- Code is good.
- Everything is fine.
```

---

## Common Anti-Patterns Section Rules

Every skill should include what to avoid.

Examples:

```md id="s6ko4k"
## Common Anti-Patterns

Avoid:

- Creating generic abstractions before reuse exists.
- Claiming tests passed without running them.
- Changing backend DTOs without frontend types.
- Committing secrets.
```

Anti-patterns should be specific to the skill.

---

## Output Expectations Section Rules

Every skill should define how the agent reports completion.

Example:

````md id="ku1k3d"
## Output Expectations

When completing this work, summarize:

```text
Summary
- What changed.

Files Changed
- path: purpose.

Validation
- Commands run.
- If not run, explain why.

Risk
- Low/Medium/High and why.

Suggested Commit
- ...
````

````

This keeps agent responses consistent.

---

## Final Rule Section Rules

End with one direct operating rule.

Example:

```md id="is90bp"
## Final Rule

Act like a senior engineer: keep the solution simple, tested, secure, and consistent with the project.
````

Avoid weak endings:

```md id="8ucn4w"
## Final Rule

Do your best.
```

---

## Skill Quality Checklist

Before finalizing a new skill, check:

* Does the title clearly identify the skill?
* Is the purpose specific?
* Are use cases clear?
* Are related skills included?
* Are principles actionable?
* Is the workflow practical?
* Are examples short and useful?
* Are anti-patterns specific?
* Are output expectations included?
* Does it avoid duplicating other skills?
* Does it avoid duplicating specs?
* Does it match this repository’s stack?
* Does it mention `Figma Dev MCP` if UI/Figma-related?
* Does it mention validation if implementation-related?
* Does it mention security if security-sensitive?
* Is it written in direct language?
* Can an agent actually use it?

---

## Skill Size Guidance

A skill should be long enough to guide work, but not so long that the agent ignores it.

Recommended:

```text id="w313xh"
Small skill: 80–150 lines
Normal skill: 150–350 lines
Large skill: 350–600 lines
```

Avoid creating huge skills unless necessary.

If a skill exceeds reasonable size, consider splitting it.

Example split:

```text id="8sqsc1"
security
spring-security
frontend-security
dependency-security
```

Only split when the distinction is useful.

---

## Naming New Skills

Use descriptive names.

Good:

```text id="59s1o0"
spring-security
database
docker
openapi
leaflet
ci-cd
accessibility
performance
observability
```

Avoid:

```text id="nx06is"
misc
helpers
general
stuff
advanced
new-skill
```

A skill name should tell the agent when to use it.

---

## Deciding Whether a New Skill Is Needed

Create a new skill when:

* The task is recurring.
* Existing skills are too broad.
* Specialized rules matter.
* The work has common mistakes.
* The work requires a repeatable workflow.
* Multiple agents may need the same guidance.

Do not create a new skill when:

* It is a one-time note.
* It belongs in a project spec.
* It is only a small example.
* It duplicates an existing skill.
* It is just a checklist for one feature.

---

## Skill vs Agent vs Spec

Use this distinction:

### Skill

A reusable technical or process guide.

Example:

```text id="iacq7y"
.opencode/skills/angular-testing/SKILL.md
```

### Agent

A specialist role that decides and acts.

Example:

```text id="vxahng"
.opencode/agents/frontend-agent.md
```

### Spec

A project-wide rule or long-term standard.

Example:

```text id="lza8wp"
.opencode/specs/code-guidelines.md
```

Do not confuse them.

---

## Creating a New Skill Workflow

When creating a new skill:

```text id="qmzi6n"
1. Identify the recurring task.
2. Check if an existing skill already covers it.
3. Define the exact purpose.
4. Define when to use it.
5. List related skills.
6. Write actionable principles.
7. Add workflow if useful.
8. Add examples only where helpful.
9. Add review checklist.
10. Add common anti-patterns.
11. Add output expectations.
12. Add one strong final rule.
13. Review for duplication.
14. Review for project stack alignment.
```

---

## Updating an Existing Skill Workflow

When updating a skill:

```text id="n1mqzm"
1. Read the existing skill.
2. Identify what is missing or outdated.
3. Check related skills to avoid duplication.
4. Add the smallest useful improvement.
5. Preserve existing style.
6. Remove contradictions.
7. Update output expectations if needed.
8. Keep examples current.
```

Do not rewrite an entire skill if a targeted update is enough.

---

## Splitting a Skill Workflow

Split a skill when:

* It covers multiple unrelated tasks.
* It is too long to use effectively.
* Different agents need only one part.
* It mixes process, technology, and project policy too heavily.

Example:

```text id="65t0d6"
security
-> spring-security
-> frontend-security
-> dependency-security
```

Do not split just to create more files.

---

## Merging Skills Workflow

Merge skills when:

* Two skills overlap heavily.
* Agents cannot tell which one to use.
* One skill is too small to justify itself.
* Maintaining both creates contradictions.

Before merging:

* Preserve useful unique rules.
* Remove duplicates.
* Update related skills.
* Update references in agents/specs.

---

## Skill Review Checklist

When reviewing a skill, evaluate:

```text id="yu6m77"
Clarity:
- Can an agent understand the purpose quickly?

Scope:
- Is the skill focused?

Actionability:
- Does it tell the agent what to do?

Consistency:
- Does it match existing skills?

Non-duplication:
- Does it avoid repeating entire sections from other skills?

Stack alignment:
- Does it match Angular 21, Java 21, Spring Boot, Maven, Git, and Figma Dev MCP where relevant?

Safety:
- Does it mention tests/security/release risks when relevant?

Output:
- Does it define how to summarize completion?
```

---

## Common Anti-Patterns

Avoid:

* Creating a skill for every tiny task.
* Duplicating entire sections from other skills.
* Writing vague principles.
* Writing long theory.
* Omitting output expectations.
* Omitting anti-patterns.
* Forgetting related skills.
* Mixing agent role instructions with skill guidance.
* Putting project-wide specs inside a skill.
* Creating skills that contradict `AGENTS.md`.
* Creating skills that ignore the project stack.
* Adding outdated commands.
* Mentioning tools the project does not use.
* Creating skills with unclear names.
* Making a skill so long it becomes unusable.

---

## Output Expectations

When creating or updating a skill, summarize:

```text id="pk4ebn"
Summary
- What skill was created or updated.

Path
- .opencode/skills/<skill-name>/SKILL.md

Purpose
- What recurring task it supports.

Related Skills
- ...

Key Rules
- ...

Validation
- Checked for duplication: Yes/No.
- Checked against project stack: Yes/No.
- Commands verified if applicable: Yes/No.

Risk
- Any assumptions or gaps.

Suggested Commit
- docs(skill): add <skill-name> skill
```

---

## Final Rule

Act like a senior prompt architect and software lead.

A good skill should make future agents more reliable, not more verbose.
Keep it focused, useful, consistent, and grounded in the actual project.
