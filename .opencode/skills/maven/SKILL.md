# Maven Skill

## Purpose

Use this skill when writing, reviewing, refactoring, or troubleshooting Maven configuration in this repository.

This project uses:

* Java 21.
* Spring Boot.
* Maven.
* Maven Wrapper when available.
* JUnit 5.
* Mockito.
* Spring Boot Test.
* Angular 21 frontend consuming backend APIs.

This skill defines how Maven should be used in the backend: predictable builds, clean dependency management, Java 21 compatibility, safe plugin configuration, test execution, profiles, and release readiness.

Do not modify `pom.xml` casually.
Every Maven change can affect compilation, testing, packaging, CI/CD, and deployment.

---

## When to Use This Skill

Invoke this skill before:

* Editing `pom.xml`.
* Adding dependencies.
* Removing dependencies.
* Updating dependency versions.
* Changing Java version.
* Changing Spring Boot version.
* Adding Maven plugins.
* Updating Maven plugins.
* Configuring Maven profiles.
* Troubleshooting build failures.
* Troubleshooting test execution.
* Troubleshooting dependency conflicts.
* Reviewing backend build configuration.
* Preparing release builds.
* Creating backend validation commands.

---

## Related Skills

Use with:

| Task                              | Additional Skills |
| --------------------------------- | ----------------- |
| Java version or compiler settings | `java-21`         |
| Spring Boot dependencies/build    | `spring-boot`     |
| Backend tests                     | `junit-5`         |
| Security dependency review        | `security`        |
| Release preparation               | `git-release`     |
| Architecture impact               | `architecture`    |
| Documentation                     | `docs`            |

---

## Core Principles

### 1. Prefer Maven Wrapper

If the project includes Maven Wrapper, use it.

From `backend/`:

```bash
./mvnw test
./mvnw clean verify
./mvnw spring-boot:run
```

On Windows:

```bash
mvnw.cmd test
mvnw.cmd clean verify
mvnw.cmd spring-boot:run
```

Fallback only when wrapper is not available:

```bash
mvn test
mvn clean verify
mvn spring-boot:run
```

Do not assume global Maven is installed or has the correct version.

---

### 2. Keep Builds Reproducible

Maven configuration should produce the same result across:

* Local development.
* CI.
* QA.
* Preproduction.
* Production release builds.

Avoid:

* Unpinned plugin versions.
* Uncontrolled dependency versions.
* Snapshot dependencies in production code.
* Local file system dependencies.
* Machine-specific paths.
* Environment-specific hacks in the main build.

---

### 3. Do Not Add Dependencies Without Need

Before adding a dependency, check:

* Is it already present?
* Is it provided by Spring Boot starter?
* Is it transitively available?
* Is it actually needed?
* Is it maintained?
* Is it compatible with Java 21?
* Is it compatible with the Spring Boot version?
* Does it introduce security risk?
* Does it increase complexity unnecessarily?

Avoid adding a new library for simple logic that can be implemented clearly in Java.

---

### 4. Respect Spring Boot Dependency Management

If the project uses Spring Boot parent or BOM, prefer managed dependency versions.

Do not hardcode versions for Spring-managed dependencies unless there is a clear reason.

Example with Spring Boot parent:

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>${spring-boot.version}</version>
    <relativePath/>
</parent>
```

For Spring Boot starters, normally avoid explicit versions:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

Do not override Spring-managed versions casually.

---

## Expected Backend Location

Maven backend is expected here:

```text
backend/
├── pom.xml
├── mvnw
├── mvnw.cmd
├── .mvn/
│   └── wrapper/
└── src/
    ├── main/
    └── test/
```

If the project uses a multi-module layout, inspect the root `pom.xml` and module `pom.xml` files before changing anything.

---

## Java 21 Configuration

This project targets Java 21.

Use one of the existing project conventions.

Common option:

```xml
<properties>
    <java.version>21</java.version>
</properties>
```

Alternative:

```xml
<properties>
    <maven.compiler.release>21</maven.compiler.release>
</properties>
```

If explicit compiler plugin configuration is needed:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <configuration>
        <release>21</release>
    </configuration>
</plugin>
```

Rules:

* Do not downgrade Java version.
* Do not add preview features casually.
* Do not add compiler flags without documenting why.
* Coordinate Java version changes with `java-21`, `spring-boot`, and `git-release`.

---

## Preview Features

Do not enable Java preview features unless explicitly approved.

Avoid adding:

```xml
<compilerArgs>
    <arg>--enable-preview</arg>
</compilerArgs>
```

Preview features affect:

* Local build.
* CI build.
* Test execution.
* Runtime.
* Deployment.
* IDE configuration.

If preview features are required, document:

```text
Reason:
Affected modules:
Compiler configuration:
Surefire/Failsafe configuration:
Runtime flags:
Validation:
Release risk:
```

---

## Dependency Scopes

Use correct Maven scopes.

| Scope             | Use                                         |
| ----------------- | ------------------------------------------- |
| default / compile | Needed to compile and run application       |
| `provided`        | Provided by runtime/container, not packaged |
| `runtime`         | Needed only at runtime                      |
| `test`            | Needed only for tests                       |
| `import`          | BOM dependency management                   |

Examples:

Test dependency:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
```

Runtime dependency:

```xml
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>runtime</scope>
</dependency>
```

Do not leave test-only libraries in compile scope.

---

## Dependency Management

Use `<dependencyManagement>` for centralized version control, especially in multi-module builds.

Example:

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-dependencies</artifactId>
            <version>${spring-boot.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

Rules:

* Keep versions centralized when repeated.
* Avoid duplicate version declarations.
* Avoid dependency version drift across modules.
* Use properties for versions that are intentionally controlled.
* Do not override Spring Boot BOM versions without a reason.

---

## Dependency Naming and Ordering

Keep `pom.xml` readable.

Recommended dependency grouping:

```text
Spring Boot starters
Persistence/database
Validation
Security
API documentation
Mapping
Utilities
Runtime-only dependencies
Test dependencies
```

Do not randomly scatter dependencies.

When adding a dependency, add a short comment only if the reason is not obvious.

---

## Spring Boot Starters

Prefer Spring Boot starters when they match the need.

Common starters:

```xml
spring-boot-starter-web
spring-boot-starter-validation
spring-boot-starter-data-jpa
spring-boot-starter-security
spring-boot-starter-test
spring-boot-starter-actuator
```

Do not add low-level Spring dependencies directly if a starter already provides the intended stack.

---

## Build Plugins

Plugins affect compilation, testing, packaging, and release behavior.

Common plugins:

```text
spring-boot-maven-plugin
maven-compiler-plugin
maven-surefire-plugin
maven-failsafe-plugin
maven-enforcer-plugin
jacoco-maven-plugin
maven-checkstyle-plugin
spotbugs-maven-plugin
```

Do not add plugins unless they serve a clear build need.

---

## Plugin Management

For multi-module projects, define plugin versions centrally in `<pluginManagement>`.

Example:

```xml
<build>
    <pluginManagement>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>${maven-compiler-plugin.version}</version>
            </plugin>
        </plugins>
    </pluginManagement>
</build>
```

For single-module projects, keep plugin configuration simple and consistent.

---

## Spring Boot Maven Plugin

Spring Boot applications normally use:

```xml
<plugin>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-maven-plugin</artifactId>
</plugin>
```

Use it for:

* Packaging executable jars.
* Running the application.
* Repackaging Spring Boot artifacts.

Avoid unnecessary custom configuration unless the deployment process requires it.

---

## Test Plugins

### Surefire

Use Surefire for unit tests.

Typical naming:

```text
*Test.java
*Tests.java
```

Command:

```bash
./mvnw test
```

### Failsafe

Use Failsafe for integration tests if the project separates them.

Typical naming:

```text
*IT.java
*ITCase.java
```

Commands:

```bash
./mvnw verify
```

Do not mix integration tests into unit test phase unless the project already does.

---

## Build Lifecycle

Understand the common Maven lifecycle phases:

| Phase      | Meaning                              |
| ---------- | ------------------------------------ |
| `validate` | Validate project structure           |
| `compile`  | Compile main code                    |
| `test`     | Run unit tests                       |
| `package`  | Package artifact                     |
| `verify`   | Run checks/integration tests         |
| `install`  | Install artifact in local Maven repo |
| `deploy`   | Deploy artifact to remote repository |

Common commands:

```bash
./mvnw clean
./mvnw compile
./mvnw test
./mvnw clean package
./mvnw clean verify
./mvnw spring-boot:run
```

Preferred validation before PR/release:

```bash
./mvnw clean verify
```

---

## Skipping Tests

Do not skip tests casually.

Avoid:

```bash
./mvnw clean package -DskipTests
```

Only skip tests when:

* The user explicitly asks.
* The task is not related to backend behavior.
* CI will run tests later.
* There is a documented temporary reason.
* The risk is clearly stated.

If tests are skipped, report it clearly:

```text
Tests were not run because...
Risk:
Recommended next validation:
```

Never claim the build is validated if tests were skipped.

---

## Profiles

Use Maven profiles for build-time differences.

Example:

```xml
<profiles>
    <profile>
        <id>local</id>
        <properties>
            <spring.profiles.active>local</spring.profiles.active>
        </properties>
    </profile>
</profiles>
```

Rules:

* Keep profiles simple.
* Do not hide production behavior behind local profiles.
* Avoid secrets in profiles.
* Do not duplicate large blocks across profiles.
* Document profile usage.
* Prefer Spring profiles for runtime behavior.
* Prefer Maven profiles for build-time behavior.

Common command:

```bash
./mvnw clean verify -P local
```

---

## Properties

Use Maven properties to centralize versions or repeated values.

Example:

```xml
<properties>
    <java.version>21</java.version>
    <spring-boot.version>3.4.5</spring-boot.version>
</properties>
```

Rules:

* Use properties for intentional version control.
* Avoid too many one-off properties.
* Keep property names clear.
* Do not duplicate the same version in many places.

---

## Version Updates

Before updating a version, check:

```text
What is changing?
Why is it changing?
Is it compatible with Java 21?
Is it compatible with Spring Boot?
Does it affect runtime?
Does it affect tests?
Does it affect CI/CD?
Are transitive dependencies changed?
Is there a security reason?
```

After version updates, run:

```bash
./mvnw clean verify
```

If relevant, also run the application:

```bash
./mvnw spring-boot:run
```

---

## Dependency Conflict Review

When troubleshooting dependency conflicts, use:

```bash
./mvnw dependency:tree
```

For a specific dependency:

```bash
./mvnw dependency:tree -Dincludes=groupId:artifactId
```

Check:

* Duplicate versions.
* Unwanted transitive dependencies.
* Conflicting logging dependencies.
* Old vulnerable libraries.
* Spring Boot BOM overrides.
* Test dependencies leaking into runtime.

Do not fix dependency conflicts by randomly excluding transitive dependencies.

Document exclusions.

Example:

```xml
<exclusions>
    <exclusion>
        <groupId>...</groupId>
        <artifactId>...</artifactId>
    </exclusion>
</exclusions>
```

Only exclude when the reason is clear.

---

## Security Review

For dependency changes, check security impact.

Watch for:

* Old vulnerable libraries.
* Unmaintained dependencies.
* Transitive dependency risk.
* Logging libraries.
* Serialization libraries.
* XML parsers.
* Security frameworks.
* Authentication libraries.
* File upload libraries.

Do not add dependencies that weaken security.

Coordinate with `security` skill.

---

## Repository Configuration

Avoid adding repositories unless necessary.

Be careful with:

```xml
<repositories>
    ...
</repositories>
```

Rules:

* Prefer Maven Central or approved internal repositories.
* Do not add random public repositories.
* Do not add HTTP repositories.
* Do not add personal/private machine repositories.
* Document any repository addition.
* Ensure CI can access it.

---

## Generated Sources

If Maven generates sources, ensure:

* The generation plugin is necessary.
* Generated source directory is configured correctly.
* Generated files are not committed unless project convention requires it.
* IDE and CI both work.
* Clean build works.

Do not commit generated artifacts accidentally.

---

## Packaging

Spring Boot backend usually packages as a jar unless project uses war.

Check current packaging:

```xml
<packaging>jar</packaging>
```

or:

```xml
<packaging>war</packaging>
```

Do not change packaging without release/deployment review.

Packaging affects:

* Runtime.
* Deployment.
* CI/CD.
* Docker images.
* Server/container expectations.

---

## Multi-Module Maven Projects

If the project has modules, inspect the parent POM first.

Typical structure:

```text
backend/
├── pom.xml
├── module-a/
│   └── pom.xml
└── module-b/
    └── pom.xml
```

Parent POM should manage:

* Common properties.
* Dependency management.
* Plugin management.
* Modules.

Child POM should declare:

* Module-specific dependencies.
* Module-specific plugin config only when needed.

Do not duplicate configuration in every module.

---

## Maven Wrapper

If Maven Wrapper does not exist and the project expects reproducible builds, propose adding it before assuming global Maven.

Files:

```text
mvnw
mvnw.cmd
.mvn/wrapper/
```

Do not regenerate wrapper files unnecessarily.

Do not modify wrapper jar/properties unless updating wrapper version intentionally.

---

## CI/CD Compatibility

Maven changes must work in CI/CD.

Check:

* Java version in CI.
* Maven version or wrapper usage.
* Environment variables.
* Profiles.
* Test commands.
* Packaging commands.
* Dockerfile if present.
* Build artifacts.
* Cache paths.
* Release commands.

Do not make local-only Maven changes.

---

## Docker Compatibility

If backend is containerized, Maven changes may affect Docker.

Check:

```text
Dockerfile
docker-compose.yml
CI pipeline
target/*.jar naming
finalName
packaging
profiles
```

Do not change artifact names or packaging without checking Docker/deploy scripts.

---

## Common Backend Validation Commands

From `backend/`:

```bash
./mvnw test
```

Full verification:

```bash
./mvnw clean verify
```

Package only:

```bash
./mvnw clean package
```

Run app:

```bash
./mvnw spring-boot:run
```

Inspect dependencies:

```bash
./mvnw dependency:tree
```

Effective POM:

```bash
./mvnw help:effective-pom
```

Effective settings:

```bash
./mvnw help:effective-settings
```

---

## Troubleshooting Build Failures

When Maven build fails, inspect:

```text
Exact command run
Current directory
Java version
Maven version
Active profile
Error phase
First meaningful error
Recent pom.xml changes
Dependency changes
Plugin changes
Test failures
```

Do not focus only on the last error line.
The first meaningful error is usually more useful.

Useful commands:

```bash
./mvnw -v
java -version
./mvnw clean test -e
./mvnw clean test -X
```

Use `-X` only when detailed debug output is needed.

---

## Test Failure Review

If Maven fails during tests:

1. Identify failing test class.
2. Identify failing test method.
3. Read assertion failure.
4. Check if failure is from code change or test setup.
5. Do not skip tests to hide failure.
6. Coordinate with `junit-5` and `test-agent`.

Common files:

```text
target/surefire-reports/
target/failsafe-reports/
```

---

## Build Output

Do not commit build output unless project convention says otherwise.

Usually avoid committing:

```text
target/
*.class
*.jar
*.war
*.log
```

Make sure `.gitignore` covers Maven outputs.

---

## Dependency Add Request Format

When adding a dependency, document:

```text
Dependency:
- groupId:
- artifactId:
- version:
- scope:

Reason:
- ...

Alternatives considered:
- ...

Risk:
- ...

Validation:
- ./mvnw clean verify
```

For Spring-managed dependencies, version may be omitted intentionally.

---

## Recommended POM Review Checklist

Before finalizing a Maven change, check:

* Is Java version still 21?
* Does the Spring Boot version remain compatible?
* Are dependency versions managed correctly?
* Are scopes correct?
* Are test dependencies scoped as `test`?
* Are new dependencies truly needed?
* Are plugins necessary?
* Are plugin versions controlled?
* Are profiles safe?
* Are no secrets included?
* Are no random repositories added?
* Does `./mvnw clean verify` pass?
* Does CI/CD still use the correct command?
* Does packaging still match deployment?

---

## Common Anti-Patterns

Avoid:

* Adding dependencies without checking existing libraries.
* Hardcoding versions already managed by Spring Boot.
* Using `system` scope.
* Adding local jar dependencies.
* Adding random repositories.
* Skipping tests to pass builds.
* Downgrading Java version.
* Enabling preview features casually.
* Changing packaging without deployment review.
* Duplicating plugin configuration across modules.
* Adding exclusions without documenting why.
* Overriding Spring Boot BOM versions randomly.
* Committing `target/`.
* Claiming validation without running Maven.

---

## Output Expectations

When completing Maven work, summarize:

```text
Summary
- What Maven/build configuration changed.

Files Changed
- backend/pom.xml: purpose.
- backend/.mvn/...: purpose, if changed.

Dependency Notes
- Added/removed/updated dependencies.
- Version/scope reason.

Plugin/Profile Notes
- Added/changed plugins or profiles.

Validation
- Commands run.
- Result.
- If not run, explain why.

Risk
- Low/Medium/High and reason.

Suggested Commit
- build(backend): ...
```

---

## Final Rule

Act like a senior build engineer.

A Maven change is not “just configuration.”
It can affect compilation, tests, runtime behavior, CI/CD, Docker, deployment, and release safety.

Keep the build minimal, reproducible, Java 21 compatible, Spring Boot aligned, and easy for the next developer or OpenCode agent to understand.
