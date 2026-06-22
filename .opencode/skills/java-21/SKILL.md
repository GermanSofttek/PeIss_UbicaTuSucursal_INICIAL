# Java 21 Skill

## Purpose

Use this skill when writing, reviewing, refactoring, or testing Java 21 code in this repository.

This project uses:

* Java 21.
* Spring Boot.
* Maven.
* JUnit 5.
* Mockito.
* Angular 21 as frontend consumer of backend APIs.

This skill defines how Java 21 should be used in this project: clearly, safely, and consistently with the backend architecture.

Do not use Java 21 features just because they exist.
Use them when they improve readability, type safety, maintainability, or correctness.

---

## When to Use This Skill

Invoke this skill before:

* Creating or modifying Java classes.
* Creating DTOs, requests, or responses.
* Creating services.
* Creating mappers.
* Creating validators.
* Creating exceptions.
* Refactoring Java code.
* Reviewing Java code.
* Writing backend tests.
* Updating Java language or compiler settings.
* Deciding whether to use Java 21 features such as records, pattern matching, switch expressions, sealed types, sequenced collections, or virtual threads.

---

## Related Skills

Use with:

| Task                                    | Additional Skills |
| --------------------------------------- | ----------------- |
| Spring Boot endpoint/service/repository | `spring-boot`     |
| DTO/API contract work                   | `api-contracts`   |
| Maven compiler/dependency changes       | `maven`           |
| Backend tests                           | `junit-5`         |
| Refactor or bug fix                     | `tdd`             |
| Security-sensitive logic                | `security`        |
| Architectural change                    | `architecture`    |
| Documentation                           | `docs`            |

---

## Core Principles

### 1. Readability First

Prefer simple, obvious Java over clever code.

Good Java 21 code should be:

* Easy to read.
* Easy to test.
* Easy to debug.
* Explicit about domain meaning.
* Consistent with existing project patterns.

Avoid using new syntax if it makes the code harder for the team to understand.

---

### 2. Use Java 21 Features Selectively

Java 21 features are allowed when they reduce boilerplate or improve safety.

Useful features include:

* `record` for immutable DTOs/value carriers.
* Pattern matching for `instanceof`.
* Pattern matching for `switch`.
* Switch expressions.
* Sealed classes/interfaces for closed hierarchies.
* Sequenced collections when ordering from both ends matters.
* Virtual threads only when the runtime/framework configuration supports them and the use case is appropriate.

Do not migrate existing code to these features without a reason.

---

### 3. Respect Spring Boot Conventions

In this project, Java code usually lives inside Spring Boot architecture.

Follow layer boundaries:

```text
controller -> service -> repository
              service -> mapper
              service -> validator
controller/service -> dto/request/response
```

Do not put business logic in controllers.
Do not expose entities directly as API responses unless the project explicitly does that.

---

### 4. Keep API Contracts Stable

When changing Java DTOs or response objects, check frontend TypeScript models and Angular services.

A Java DTO change can break Angular.

Coordinate with:

* `api-contracts`
* `frontend-agent`
* `test-agent`

---

## Java Version Rules

This project targets Java 21.

### Required Maven Compiler Settings

If Maven compiler configuration is needed, prefer Java 21 configuration.

Example:

```xml
<properties>
    <java.version>21</java.version>
</properties>
```

or:

```xml
<properties>
    <maven.compiler.release>21</maven.compiler.release>
</properties>
```

Do not change compiler settings without checking the existing `pom.xml`.

### Preview Features

Do not use Java preview features unless the project explicitly enables and accepts them.

Avoid:

* Adding `--enable-preview` casually.
* Using preview syntax in production code.
* Requiring special runtime flags without documentation.

If preview features are requested, coordinate with:

* `architecture`
* `maven`
* `git-release`

---

## Naming Rules

Use clear, domain-driven names.

Good:

```java
CustomerService
CustomerRepository
CreateCustomerRequest
CustomerResponse
CustomerMapper
CustomerNotFoundException
```

Avoid vague names:

```java
Manager
Helper
Processor
Util
Data
Info
Handler
```

Use `Util` or `Helper` only when there is a real, narrow utility purpose and no better domain name exists.

---

## Package Organization

Follow the existing package structure.

Common backend package pattern:

```text
config
controller
service
repository
domain
entity
dto
mapper
exception
validation
security
```

Do not reorganize packages unless the task requires it.

When adding new files, place them near similar existing classes.

---

## Immutability

Prefer immutability for:

* DTOs.
* Request objects.
* Response objects.
* Value objects.
* Configuration properties.
* Test data.

Use mutable classes when required by:

* JPA entities.
* Serialization/deserialization constraints.
* Framework behavior.
* Existing project conventions.

---

## Records

Use `record` for simple immutable data carriers.

Recommended for:

* Request DTOs.
* Response DTOs.
* Internal value objects.
* Projection-like data.
* Simple command/query objects.

Example:

```java
public record CustomerResponse(
    Long id,
    String name,
    String email,
    boolean active
) {}
```

Request DTO example:

```java
public record CreateCustomerRequest(
    @NotBlank String name,
    @Email @NotBlank String email
) {}
```

### When Not to Use Records

Avoid records for:

* JPA entities.
* Classes requiring complex mutable lifecycle.
* Classes with many unrelated fields.
* Classes that need inheritance.
* Objects where identity/lifecycle matters more than value.
* Classes requiring framework-specific no-args constructor unless supported by project configuration.

### Record Rules

Keep records small and meaningful.

Avoid:

```java
public record GenericResponse(
    Object data,
    String message,
    boolean success,
    Map<String, Object> metadata
) {}
```

unless the project already has a standardized response wrapper.

Prefer domain-specific responses:

```java
public record CustomerSummaryResponse(
    Long id,
    String name
) {}
```

---

## Classes

Use regular classes when behavior matters.

Good candidates for classes:

* Services.
* Controllers.
* Repositories.
* Mappers.
* Validators.
* Exceptions.
* Entities.
* Configuration.
* Security components.

Example:

```java
@Service
public class CustomerService {

    private final CustomerRepository customerRepository;
    private final CustomerMapper customerMapper;

    public CustomerService(
        CustomerRepository customerRepository,
        CustomerMapper customerMapper
    ) {
        this.customerRepository = customerRepository;
        this.customerMapper = customerMapper;
    }
}
```

---

## Constructor Injection

Use constructor injection.

Preferred:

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

Constructor injection makes dependencies explicit and easier to test.

---

## Null Handling

Avoid `null` as a normal control flow.

Prefer:

* Required values validated early.
* `Optional` for repository-style absence.
* Empty collections instead of `null`.
* Domain exceptions for missing required resources.
* Clear default values only when they are semantically correct.

Avoid:

```java
if (customer == null) {
    return null;
}
```

Prefer:

```java
return customerRepository.findById(id)
    .map(customerMapper::toResponse)
    .orElseThrow(() -> new ResourceNotFoundException("Customer not found"));
```

---

## Optional

Use `Optional` carefully.

Good use:

```java
Optional<Customer> findById(Long id);
```

Good service usage:

```java
Customer customer = customerRepository.findById(id)
    .orElseThrow(() -> new ResourceNotFoundException("Customer not found"));
```

Avoid:

* `Optional` fields in entities.
* `Optional` fields in DTOs.
* `Optional` method parameters.
* Returning `Optional` from controller responses unless project convention supports it.
* Calling `.get()` without checking.

Avoid:

```java
Customer customer = customerRepository.findById(id).get();
```

---

## Collections

Prefer empty collections instead of `null`.

Good:

```java
return customers == null ? List.of() : customers;
```

Better: avoid creating `null` collections in the first place.

For immutable collections:

```java
List.of()
Set.of()
Map.of()
```

When returning collections from services, avoid exposing mutable internal collections if mutation is not expected.

---

## Sequenced Collections

Java 21 includes sequenced collection APIs.

Use them when code truly needs first/last access or predictable encounter order.

Good use case:

```java
SequencedCollection<String> names = new ArrayList<>();
String first = names.getFirst();
String last = names.getLast();
```

Use only if it improves clarity and the project runtime is Java 21.

Do not replace ordinary `List` usage with `SequencedCollection` unless the abstraction is useful.

---

## Pattern Matching for instanceof

Use pattern matching for `instanceof` when it improves clarity.

Preferred:

```java
if (value instanceof Customer customer) {
    return customer.getName();
}
```

Avoid older style:

```java
if (value instanceof Customer) {
    Customer customer = (Customer) value;
    return customer.getName();
}
```

Do not use pattern matching to hide poor type design.
If you are checking many unrelated types, consider whether the model needs better structure.

---

## Switch Expressions

Use switch expressions when they make branching concise and exhaustive.

Good:

```java
return switch (status) {
    case ACTIVE -> "Active";
    case INACTIVE -> "Inactive";
    case SUSPENDED -> "Suspended";
};
```

Use with enums when possible.

Avoid long business workflows inside switch branches.

Bad:

```java
return switch (type) {
    case A -> {
        // 40 lines of business logic
    }
    case B -> {
        // 50 lines of business logic
    }
};
```

Extract methods instead.

---

## Pattern Matching for switch

Use pattern matching for `switch` when the domain has a clear set of types.

Example:

```java
return switch (command) {
    case CreateCustomerCommand create -> customerService.create(create);
    case UpdateCustomerCommand update -> customerService.update(update);
    case DeleteCustomerCommand delete -> customerService.delete(delete);
};
```

Use carefully.

Good fit:

* Closed command hierarchies.
* Sealed interfaces.
* Domain events.
* Typed result handling.

Bad fit:

* Random `Object` handling.
* Replacing proper polymorphism with a giant switch.
* Controller logic.
* Business logic that should be in separate services.

---

## Sealed Classes and Interfaces

Use sealed types for closed domain hierarchies.

Example:

```java
public sealed interface PaymentResult
    permits PaymentApproved, PaymentRejected, PaymentPending {
}
```

```java
public record PaymentApproved(String authorizationCode) implements PaymentResult {}
public record PaymentRejected(String reason) implements PaymentResult {}
public record PaymentPending(String trackingId) implements PaymentResult {}
```

This works well with switch expressions:

```java
return switch (result) {
    case PaymentApproved approved -> "Approved: " + approved.authorizationCode();
    case PaymentRejected rejected -> "Rejected: " + rejected.reason();
    case PaymentPending pending -> "Pending: " + pending.trackingId();
};
```

Use sealed types only when the hierarchy is intentionally closed.

Do not use sealed classes for normal Spring services, controllers, or repositories.

---

## Virtual Threads

Virtual threads can be useful for high-concurrency blocking workloads.

Use them only when:

* The project runtime supports Java 21.
* Spring Boot configuration supports the intended usage.
* The workload is I/O-bound.
* There is no incompatible thread-local or blocking library concern.
* The change is tested.
* The team understands operational impact.

Do not introduce virtual threads casually.

Avoid for:

* CPU-bound workloads.
* Simple endpoints with no concurrency issue.
* Hiding slow queries or poor architecture.
* Unreviewed production changes.

If virtual threads are requested, coordinate with:

* `architecture`
* `spring-boot`
* `test-agent`
* `git-release`

Document the reason and validation.

---

## Exceptions

Use clear, domain-specific exceptions.

Good:

```java
public class CustomerNotFoundException extends RuntimeException {

    public CustomerNotFoundException(Long id) {
        super("Customer not found: " + id);
    }
}
```

Avoid:

```java
throw new RuntimeException("error");
```

Do not expose raw exception messages to API consumers if they include internal details.

Use centralized exception handling.

---

## Validation

Validate early.

Use Bean Validation for request DTOs:

```java
public record CreateCustomerRequest(
    @NotBlank String name,
    @Email @NotBlank String email
) {}
```

Use service-level validation for business rules:

```java
if (customerRepository.existsByEmail(request.email())) {
    throw new CustomerAlreadyExistsException(request.email());
}
```

Do not rely only on Angular validation.
Backend validation is mandatory for data integrity.

---

## Logging

Use logging responsibly.

Log:

* Relevant business events.
* Operational failures.
* Debug information when useful.
* Context needed to troubleshoot.

Do not log:

* Passwords.
* Tokens.
* Secrets.
* Personal sensitive data.
* Full request bodies containing sensitive values.
* Stack traces for expected business errors unless project convention allows it.

Prefer structured, concise logs.

Example:

```java
log.info("Customer created with id={}", customer.getId());
```

Avoid:

```java
log.info("Customer created: {}", customer);
```

if `customer` may contain sensitive fields.

---

## Comments

Code should be self-explanatory when possible.

Add comments when:

* The reason is not obvious.
* There is a business/legal constraint.
* There is a workaround.
* There is a non-obvious performance/security concern.
* A decision prevents future mistakes.

Avoid comments that repeat code.

Bad:

```java
// increments i by one
i++;
```

Good:

```java
// Required by external provider: status must be sent as uppercase text.
String normalizedStatus = status.name().toUpperCase(Locale.ROOT);
```

---

## Methods

Keep methods focused.

A method should do one thing at one level of abstraction.

If a method is long, consider extracting:

* validation
* mapping
* persistence
* calculation
* error handling
* external calls

Good method names:

```java
validateCustomerCanBeUpdated
findCustomerOrThrow
mapToCustomerResponse
calculateAvailableBalance
```

Avoid vague names:

```java
process
handle
execute
doStuff
validate
```

unless the surrounding type gives clear meaning.

---

## Services

Services contain business logic.

Good:

```java
@Transactional
public CustomerResponse create(CreateCustomerRequest request) {
    validateEmailIsAvailable(request.email());

    Customer customer = customerMapper.toEntity(request);
    Customer savedCustomer = customerRepository.save(customer);

    return customerMapper.toResponse(savedCustomer);
}
```

Avoid:

* Injecting controllers.
* Returning `ResponseEntity`.
* Manipulating HTTP request directly.
* Mixing unrelated use cases in one giant service.
* Swallowing exceptions silently.

---

## Controllers

Controllers should be thin.

Good:

```java
@PostMapping
public ResponseEntity<CustomerResponse> create(@Valid @RequestBody CreateCustomerRequest request) {
    CustomerResponse response = customerService.create(request);
    return ResponseEntity.status(HttpStatus.CREATED).body(response);
}
```

Avoid:

```java
@PostMapping
public ResponseEntity<?> create(@RequestBody Map<String, Object> body) {
    // validation
    // business logic
    // repository call
    // mapping
    // manual error response
}
```

---

## DTOs and API Responses

Use DTOs for API boundaries.

Good:

```java
public record CustomerResponse(
    Long id,
    String name,
    String email
) {}
```

Avoid exposing JPA entities:

```java
@GetMapping("/{id}")
public Customer getCustomer(@PathVariable Long id) {
    return customerRepository.findById(id).orElseThrow();
}
```

DTOs should be stable and frontend-friendly.

If internal entity fields change, API DTOs should not break unless contract change is intentional.

---

## Mappers

Use mappers for transformations.

Good:

```java
@Component
public class CustomerMapper {

    public CustomerResponse toResponse(Customer customer) {
        return new CustomerResponse(
            customer.getId(),
            customer.getName(),
            customer.getEmail()
        );
    }
}
```

If the project uses MapStruct or another mapper framework, follow existing convention.

Do not put large mapping logic in controllers.

---

## Equality

Use appropriate equality.

For records, value equality is automatic.

For entities, be careful with `equals` and `hashCode` because persistence identity and lifecycle matter.

Do not casually generate entity equality over all fields.

Follow existing entity conventions.

---

## Streams

Use streams for clear transformations.

Good:

```java
return customers.stream()
    .map(customerMapper::toResponse)
    .toList();
```

Avoid streams for complex branching or side effects.

Bad:

```java
customers.stream()
    .peek(customer -> customer.setActive(true))
    .map(customerRepository::save)
    .forEach(customer -> log.info("Saved {}", customer));
```

Prefer simple loops when logic is imperative or side-effect heavy.

---

## Date and Time

Use Java Time API.

Prefer:

```java
Instant
LocalDate
LocalDateTime
OffsetDateTime
ZonedDateTime
Duration
Period
```

Avoid:

```java
java.util.Date
java.util.Calendar
```

unless required by legacy code.

Be explicit about time zones.

For audit timestamps, prefer `Instant` unless the project has another standard.

---

## Money and Decimal Values

Use `BigDecimal` for money and precise decimal values.

Avoid `double` or `float` for money.

Good:

```java
private BigDecimal amount;
```

Be careful with scale and rounding.

Use explicit rounding mode when needed.

---

## Security-Sensitive Java Code

When handling security-sensitive logic:

* Validate inputs.
* Avoid string concatenation in queries.
* Avoid logging secrets.
* Avoid exposing sensitive fields in DTOs.
* Avoid returning internal error details.
* Avoid trusting frontend-only checks.
* Use constant-time comparison for sensitive tokens if applicable.
* Use framework security utilities when available.

Coordinate with `security` skill.

---

## Concurrency

Prefer simple, safe concurrency.

Do not introduce manual threads unless necessary.

Before concurrency changes, check:

* Spring lifecycle.
* Transaction boundaries.
* Thread-local usage.
* Security context.
* Request context.
* Logging context.
* Database connection pool impact.
* Testability.

Virtual threads are not a magic fix for slow database queries or poor architecture.

---

## Performance

Optimize only when there is a reason.

First inspect:

* Query count.
* Data volume.
* Mapping overhead.
* Unnecessary remote calls.
* Repeated calculations.
* Serialization cost.
* Transaction scope.

Avoid premature optimization.

Prefer clear code until performance evidence justifies complexity.

---

## Tests for Java Code

When Java logic changes, add or update tests.

Use:

* JUnit 5.
* Mockito.
* Spring Boot Test where needed.
* AssertJ if project already uses it.

Test:

* Happy path.
* Validation errors.
* Not found.
* Conflict/business rule.
* Null/empty edge cases.
* Mapping differences.
* Exception handling.

Example:

```java
@Test
void shouldThrowNotFoundWhenCustomerDoesNotExist() {
    // given
    Long customerId = 99L;
    when(customerRepository.findById(customerId)).thenReturn(Optional.empty());

    // when / then
    assertThatThrownBy(() -> customerService.findById(customerId))
        .isInstanceOf(CustomerNotFoundException.class);
}
```

---

## Refactoring Rules

Before refactoring Java code:

1. Understand current behavior.
2. Check existing tests.
3. Add characterization tests if behavior is not covered.
4. Make small changes.
5. Run tests.
6. Avoid changing behavior unless requested.

Refactor for:

* Readability.
* Testability.
* Removing duplication.
* Correct layer boundaries.
* Safer types.
* Better names.

Do not refactor unrelated code during a feature or hotfix.

---

## Code Review Checklist

Before finishing Java work, check:

* Does the code follow existing package conventions?
* Are names clear?
* Are methods focused?
* Are dependencies injected by constructor?
* Are DTOs used at API boundaries?
* Are entities protected from direct exposure?
* Is validation present?
* Are exceptions meaningful?
* Is logging safe?
* Are Java 21 features used appropriately?
* Are tests added or updated?
* Does the change affect Angular contracts?
* Are there no secrets or sensitive logs?
* Does Maven still compile with Java 21?

---

## Common Anti-Patterns

Avoid:

* Business logic in controllers.
* Direct entity exposure in API responses.
* `Map<String, Object>` as a default response model.
* `Object` parameters instead of typed DTOs.
* `RuntimeException("error")`.
* Field injection.
* Overusing static utility classes.
* Using `null` instead of clear absence handling.
* Calling `Optional.get()` blindly.
* Overusing streams for imperative logic.
* Using Java 21 features as decoration.
* Adding preview features without project approval.
* Logging sensitive data.
* Changing contracts without frontend review.
* Adding dependencies for simple code.

---

## Output Expectations

When completing a Java task, summarize:

```text
Summary
- What Java/backend logic changed.

Files Changed
- backend/...: purpose.

Java 21 Notes
- Records/switch/pattern matching/etc. used or not used, and why if relevant.

Validation
- Tests/build commands run.
- If not run, explain why.

Contract Impact
- None, or describe frontend/API impact.

Suggested Commit
- feat(backend): ...
```

---

## Final Rule

Act like a senior Java 21 engineer.

Use modern Java only when it makes the code clearer, safer, and easier to maintain.
The goal is not to show off Java 21 features.
The goal is to build reliable backend code that fits this Spring Boot project and remains compatible with the Angular frontend.
