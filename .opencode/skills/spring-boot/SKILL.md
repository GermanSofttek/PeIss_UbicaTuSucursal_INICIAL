# Spring Boot Skill

## Purpose

Use this skill when writing, reviewing, refactoring, or testing Spring Boot code in this repository.

This project uses:

* Java 21.
* Spring Boot.
* Maven.
* JUnit 5.
* Mockito.
* Spring Boot Test.
* Angular 21 as frontend consumer of backend APIs.

This skill defines how Spring Boot should be used in this project: clean layers, stable API contracts, predictable validation, centralized error handling, safe configuration, and testable backend logic.

Do not write Spring Boot code as isolated examples.
Every change must fit the existing `backend/` structure and remain compatible with the Angular frontend.

---

## When to Use This Skill

Invoke this skill before:

* Creating or modifying REST controllers.
* Creating or modifying services.
* Creating or modifying repositories.
* Creating or modifying DTOs, requests, or responses.
* Creating validation rules.
* Creating exception handlers.
* Modifying application configuration.
* Adding Spring beans.
* Adding security-related backend logic.
* Creating integration tests.
* Refactoring backend layers.
* Reviewing Spring Boot code.
* Changing backend API contracts consumed by Angular.

---

## Related Skills

Use with:

| Task                               | Additional Skills          |
| ---------------------------------- | -------------------------- |
| Java code                          | `java-21`                  |
| REST API contracts                 | `api-contracts`            |
| Maven dependency/build changes     | `maven`                    |
| Backend unit/integration tests     | `junit-5`                  |
| Bug fix or refactor                | `tdd`                      |
| Security-sensitive backend changes | `security`                 |
| Structural decisions               | `architecture`             |
| Documentation                      | `docs`                     |
| Frontend contract impact           | `angular-21`, `typescript` |

---

## Core Principles

### 1. Keep Layers Clean

Use clear Spring Boot layers:

```text
controller
service
repository
dto
mapper
exception
validation
config
security
```

Each layer must have a clear responsibility.

Do not mix responsibilities just to finish faster.

---

### 2. Controllers Are Thin

Controllers expose HTTP behavior.

Controllers should:

* Define endpoints.
* Receive path/query/body inputs.
* Apply request validation.
* Delegate business logic to services.
* Return correct HTTP status codes.
* Return DTOs, not entities.

Controllers should not:

* Contain business rules.
* Call repositories directly.
* Build complex queries.
* Perform heavy mapping.
* Handle every exception manually.
* Return raw internal exceptions.

---

### 3. Services Own Business Logic

Services should:

* Apply business rules.
* Coordinate repositories.
* Control transactions.
* Use mappers.
* Validate domain conditions.
* Throw domain/business exceptions.
* Keep code testable.

Services should not:

* Return `ResponseEntity` unless the project already uses that pattern.
* Know Angular details.
* Manipulate HTTP request/response directly.
* Become catch-all god classes.

---

### 4. Repositories Only Access Data

Repositories should:

* Encapsulate persistence.
* Use Spring Data conventions where possible.
* Define custom queries only when needed.
* Return entities, projections, or repository-specific results.

Repositories should not:

* Apply business rules.
* Decide HTTP behavior.
* Return controller DTOs unless the project deliberately uses projections for read models.
* Contain unrelated query logic.

---

### 5. DTOs Protect API Contracts

Do not expose JPA entities directly through public API responses unless the existing project explicitly does that.

Preferred flow:

```text
Request DTO -> Service -> Entity/Domain -> Mapper -> Response DTO
```

A DTO change can break Angular.
When changing DTOs, coordinate with `api-contracts`, `frontend-agent`, and `test-agent`.

---

## Backend Structure

Expected backend structure:

```text
backend/
├── AGENTS.md
├── pom.xml
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── <base-package>/
│   │   │       ├── config/
│   │   │       ├── controller/
│   │   │       ├── service/
│   │   │       ├── repository/
│   │   │       ├── domain/
│   │   │       ├── entity/
│   │   │       ├── dto/
│   │   │       ├── mapper/
│   │   │       ├── exception/
│   │   │       ├── validation/
│   │   │       └── security/
│   │   └── resources/
│   │       ├── application.yml
│   │       ├── application-local.yml
│   │       ├── application-dev.yml
│   │       └── application-prod.yml
│   └── test/
│       └── java/
│           └── <base-package>/
```

If the repository uses a different structure, follow the existing structure.

Do not reorganize packages unless the task requires it and the architecture agent approves it.

---

## Controller Guidelines

### Basic Controller Pattern

```java
@RestController
@RequestMapping("/api/customers")
public class CustomerController {

    private final CustomerService customerService;

    public CustomerController(CustomerService customerService) {
        this.customerService = customerService;
    }

    @PostMapping
    public ResponseEntity<CustomerResponse> create(
        @Valid @RequestBody CreateCustomerRequest request
    ) {
        CustomerResponse response = customerService.create(request);
        return ResponseEntity.status(HttpStatus.CREATED).body(response);
    }

    @GetMapping("/{id}")
    public ResponseEntity<CustomerResponse> findById(@PathVariable Long id) {
        CustomerResponse response = customerService.findById(id);
        return ResponseEntity.ok(response);
    }
}
```

### Controller Rules

Use:

* `@RestController`
* `@RequestMapping`
* `@GetMapping`
* `@PostMapping`
* `@PutMapping`
* `@PatchMapping`
* `@DeleteMapping`
* `@Valid`
* `@RequestBody`
* `@PathVariable`
* `@RequestParam`

Avoid:

* `Map<String, Object>` as a default request/response.
* Returning entities directly.
* Catching business exceptions inside every endpoint.
* Doing repository calls in controllers.
* Mixing multiple unrelated resources in one controller.

---

## Service Guidelines

### Basic Service Pattern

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

    @Transactional
    public CustomerResponse create(CreateCustomerRequest request) {
        validateEmailIsAvailable(request.email());

        Customer customer = customerMapper.toEntity(request);
        Customer savedCustomer = customerRepository.save(customer);

        return customerMapper.toResponse(savedCustomer);
    }

    @Transactional(readOnly = true)
    public CustomerResponse findById(Long id) {
        Customer customer = customerRepository.findById(id)
            .orElseThrow(() -> new CustomerNotFoundException(id));

        return customerMapper.toResponse(customer);
    }

    private void validateEmailIsAvailable(String email) {
        if (customerRepository.existsByEmail(email)) {
            throw new CustomerAlreadyExistsException(email);
        }
    }
}
```

### Service Rules

Use services for:

* Business rules.
* Transactions.
* Entity lookup.
* Business validation.
* Domain exceptions.
* Coordination between repositories.
* Mapping orchestration.

Avoid:

* `ResponseEntity` in service.
* HTTP status codes in service.
* Raw servlet request handling in service.
* Large generic services.
* Public methods that do unrelated things.
* Catching exceptions only to throw generic exceptions.

---

## Repository Guidelines

### Basic Repository Pattern

```java
@Repository
public interface CustomerRepository extends JpaRepository<Customer, Long> {

    boolean existsByEmail(String email);

    Optional<Customer> findByEmail(String email);
}
```

### Repository Rules

Prefer Spring Data method names for simple queries:

```java
findByEmail
existsByEmail
findByActiveTrue
findByStatusOrderByCreatedAtDesc
```

Use `@Query` when:

* Query logic is complex.
* Method name becomes unreadable.
* Joins or projections are needed.
* Performance requires explicit control.

Avoid native queries unless:

* JPQL is insufficient.
* Database-specific features are required.
* The performance reason is clear.
* Tests cover the query.

Repositories should not contain business decisions.

---

## DTO Guidelines

### Request DTO

Prefer Java records for immutable request DTOs when compatible.

```java
public record CreateCustomerRequest(
    @NotBlank String name,
    @Email @NotBlank String email
) {}
```

### Response DTO

```java
public record CustomerResponse(
    Long id,
    String name,
    String email,
    boolean active
) {}
```

### DTO Naming

Use clear names:

```text
Create<Resource>Request
Update<Resource>Request
<Resource>Response
<Resource>DetailResponse
<Resource>SummaryResponse
```

Examples:

```text
CreateCustomerRequest
UpdateCustomerRequest
CustomerResponse
CustomerDetailResponse
CustomerSummaryResponse
```

Avoid:

```text
CustomerDTO
CustomerData
GenericResponse
ResultObject
ResponseMap
```

unless the project already has those conventions.

---

## Mapper Guidelines

Use mappers to keep transformations out of controllers and services.

```java
@Component
public class CustomerMapper {

    public Customer toEntity(CreateCustomerRequest request) {
        Customer customer = new Customer();
        customer.setName(request.name());
        customer.setEmail(request.email());
        return customer;
    }

    public CustomerResponse toResponse(Customer customer) {
        return new CustomerResponse(
            customer.getId(),
            customer.getName(),
            customer.getEmail(),
            customer.isActive()
        );
    }
}
```

If the project uses MapStruct, follow the existing MapStruct convention.

Mapper rules:

* Mapping logic belongs in mapper classes.
* Business rules do not belong in mappers.
* Controllers should not contain mapping logic.
* Complex mapping should be tested.
* Avoid exposing internal entity fields accidentally.

---

## Dependency Injection

Use constructor injection.

Preferred:

```java
@Service
public class OrderService {

    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }
}
```

Avoid field injection:

```java
@Autowired
private OrderRepository orderRepository;
```

Constructor injection makes dependencies explicit, final, and easier to test.

---

## Transaction Management

Use `@Transactional` in the service layer.

Write operation:

```java
@Transactional
public OrderResponse create(CreateOrderRequest request) {
    // write logic
}
```

Read operation:

```java
@Transactional(readOnly = true)
public OrderResponse findById(Long id) {
    // read logic
}
```

Rules:

* Do not place transactions in controllers.
* Keep transaction scope as small as reasonable.
* Avoid external network calls inside transactions when possible.
* Use read-only transactions for queries.
* Be careful with lazy loading outside transaction boundaries.

---

## Validation

### Request Validation

Use Bean Validation in request DTOs.

Common annotations:

```java
@NotNull
@NotBlank
@NotEmpty
@Email
@Size
@Min
@Max
@Positive
@PositiveOrZero
@Past
@PastOrPresent
@Future
@FutureOrPresent
@Pattern
```

Example:

```java
public record SearchRequest(
    @NotBlank String query,
    @Positive Integer page,
    @Positive Integer size
) {}
```

Controller:

```java
@PostMapping("/search")
public ResponseEntity<SearchResponse> search(
    @Valid @RequestBody SearchRequest request
) {
    return ResponseEntity.ok(searchService.search(request));
}
```

### Business Validation

Use service-level validation for business rules.

```java
if (orderRepository.existsActiveOrderForCustomer(customerId)) {
    throw new ActiveOrderAlreadyExistsException(customerId);
}
```

Do not rely only on frontend validation.

---

## Exception Handling

Use centralized exception handling.

Preferred pattern:

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(CustomerNotFoundException.class)
    public ResponseEntity<ApiErrorResponse> handleCustomerNotFound(
        CustomerNotFoundException exception
    ) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
            .body(ApiErrorResponse.of("CUSTOMER_NOT_FOUND", exception.getMessage()));
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ApiErrorResponse> handleValidation(
        MethodArgumentNotValidException exception
    ) {
        return ResponseEntity.badRequest()
            .body(ApiErrorResponse.fromValidation(exception));
    }
}
```

### Error Response Rules

Error responses should be:

* Predictable.
* Safe.
* Typed.
* Frontend-friendly.
* Free of stack traces.
* Free of internal infrastructure details.

Avoid:

```java
return Map.of("error", exception.toString());
```

unless the project already has this pattern.

### Recommended Error Shape

If no project standard exists, propose one before broad implementation.

Example:

```java
public record ApiErrorResponse(
    String code,
    String message,
    List<FieldErrorResponse> fieldErrors
) {}
```

```java
public record FieldErrorResponse(
    String field,
    String message
) {}
```

---

## REST API Guidelines

### Resource Naming

Prefer resource nouns:

```text
/api/customers
/api/customers/{id}
/api/customers/{id}/addresses
```

Avoid verb-style endpoints:

```text
/api/getCustomers
/api/createCustomer
/api/deleteCustomer
```

Use action endpoints only for meaningful domain actions:

```text
POST /api/orders/{id}/cancel
POST /api/users/{id}/activate
```

### HTTP Methods

| Operation            | Method   |
| -------------------- | -------- |
| Create               | `POST`   |
| Read collection      | `GET`    |
| Read single resource | `GET`    |
| Full update          | `PUT`    |
| Partial update       | `PATCH`  |
| Delete               | `DELETE` |

### HTTP Status Codes

| Case                           | Status                      |
| ------------------------------ | --------------------------- |
| Successful query               | `200 OK`                    |
| Successful creation            | `201 Created`               |
| Successful update with body    | `200 OK`                    |
| Successful update without body | `204 No Content`            |
| Successful delete              | `204 No Content`            |
| Validation error               | `400 Bad Request`           |
| Unauthorized                   | `401 Unauthorized`          |
| Forbidden                      | `403 Forbidden`             |
| Not found                      | `404 Not Found`             |
| Conflict                       | `409 Conflict`              |
| Internal error                 | `500 Internal Server Error` |

---

## Pagination, Filtering, and Sorting

When listing data, define pagination/filter/sort contracts explicitly.

Example:

```text
GET /api/customers?page=0&size=20&sort=name,asc&active=true
```

Rules:

* Use consistent pagination parameters.
* Validate page and size.
* Define max page size if needed.
* Keep response shape stable.
* Document filters.
* Test filtering and sorting behavior.

Example response:

```java
public record PageResponse<T>(
    List<T> content,
    int page,
    int size,
    long totalElements,
    int totalPages
) {}
```

Use Spring `Page<T>` internally if appropriate, but expose a frontend-friendly DTO if the project standard requires it.

---

## Configuration

Use configuration files and environment variables correctly.

Common files:

```text
application.yml
application-local.yml
application-dev.yml
application-qa.yml
application-prod.yml
```

Rules:

* Do not hardcode environment-specific values.
* Do not commit secrets.
* Use environment variables for secrets.
* Keep profiles clear.
* Avoid duplicating config.
* Document new configuration properties.

Use `@ConfigurationProperties` for grouped configuration.

Example:

```java
@ConfigurationProperties(prefix = "app.integration")
public record IntegrationProperties(
    String baseUrl,
    Duration timeout
) {}
```

Register according to the project convention.

---

## Profiles

Use Spring profiles for environment-specific behavior.

Rules:

* Avoid profile-specific business logic when possible.
* Keep production defaults safe.
* Do not make local behavior hide production issues.
* Avoid committing real production secrets.
* Document required environment variables.

Common profiles:

```text
local
dev
qa
stage
prod
```

---

## Security Guidelines

Security must be enforced in backend.

Frontend guards are not enough.

Check:

* Authentication.
* Authorization.
* Ownership.
* Role checks.
* Input validation.
* Sensitive fields in responses.
* Error message safety.
* Logs.
* CORS.
* CSRF if applicable.
* Token handling.
* Password handling.

Avoid:

* Returning passwords, tokens, or secrets.
* Logging Authorization headers.
* Trusting user IDs sent from frontend without verification.
* Exposing internal exception details.
* Disabling security globally for convenience.

Coordinate with `security` skill for security-sensitive changes.

---

## Logging

Use structured and safe logging.

Good:

```java
log.info("Customer created with id={}", customer.getId());
```

Avoid:

```java
log.info("Request body: {}", request);
```

if request may contain sensitive data.

Rules:

* Do not log passwords.
* Do not log tokens.
* Do not log secrets.
* Do not log full sensitive request bodies.
* Log enough context to debug safely.
* Use appropriate levels: `debug`, `info`, `warn`, `error`.

---

## External Integrations

When calling external services:

* Use configured base URLs.
* Use timeouts.
* Handle errors.
* Avoid hardcoded credentials.
* Avoid calls inside long transactions.
* Map external errors to internal errors.
* Test error behavior.
* Document configuration.

Do not let external provider DTOs leak into public API contracts unless intentional.

---

## Scheduling and Async Work

Use scheduled or async processing only when needed.

Before adding:

* Confirm business need.
* Confirm transaction behavior.
* Confirm retry behavior.
* Confirm failure handling.
* Confirm observability/logging.
* Confirm test strategy.
* Confirm deployment impact.

Do not add `@Async` or `@Scheduled` casually.

---

## Caching

Use caching only when there is a clear reason.

Before adding cache:

* Identify data freshness requirements.
* Define invalidation.
* Define TTL if applicable.
* Consider concurrency.
* Consider memory impact.
* Add tests.
* Document behavior.

Do not cache sensitive data casually.

---

## Testing Guidelines

### Unit Tests

Use unit tests for:

* Services.
* Mappers.
* Validators.
* Utility logic.
* Business rules.

Use:

* JUnit 5.
* Mockito.
* AssertJ if already present.

Example:

```java
@Test
void shouldThrowNotFoundWhenCustomerDoesNotExist() {
    Long customerId = 99L;

    when(customerRepository.findById(customerId)).thenReturn(Optional.empty());

    assertThatThrownBy(() -> customerService.findById(customerId))
        .isInstanceOf(CustomerNotFoundException.class);
}
```

### Controller Tests

Use controller tests for:

* HTTP methods.
* Paths.
* Request validation.
* Status codes.
* Response body.
* Error body.
* Authorization behavior when relevant.

Use the project’s existing pattern:

* `@WebMvcTest`
* `MockMvc`
* `@SpringBootTest`
* Test slices

Do not invent a new test style if one already exists.

### Repository Tests

Use repository tests for:

* Custom queries.
* Joins.
* Filtering.
* Sorting.
* Pagination.
* Native queries.
* Database constraints.

Follow existing database test configuration.

---

## Build and Run Commands

Use Maven Wrapper when available.

From `backend/`:

```bash
./mvnw test
./mvnw clean verify
./mvnw spring-boot:run
```

Fallback:

```bash
mvn test
mvn clean verify
mvn spring-boot:run
```

Do not claim tests passed unless they were actually run.

---

## API Compatibility With Angular

Before changing backend contracts, inspect Angular usage.

Search frontend:

```text
frontend/src/app/**/*.service.ts
frontend/src/app/**/*.model.ts
frontend/src/app/**/*.interface.ts
frontend/src/app/features/
frontend/src/app/core/services/
```

Check:

* Request field names.
* Response field names.
* Required vs optional fields.
* Error format.
* Status code handling.
* Pagination format.
* Authentication behavior.

Coordinate with `frontend-agent`.

---

## Common Anti-Patterns

Avoid:

* Business logic in controllers.
* Repository calls from controllers.
* Returning JPA entities directly.
* `Map<String, Object>` everywhere.
* Generic `RuntimeException`.
* Field injection.
* Missing validation.
* Inconsistent error responses.
* Hardcoded URLs or secrets.
* Ignoring transactions.
* Huge services.
* New dependencies without need.
* Changing API contracts without frontend update.
* Logging sensitive data.
* Disabling security for convenience.
* Deleting tests instead of fixing behavior.

---

## Code Review Checklist

Before finishing Spring Boot work, check:

* Are controllers thin?
* Is business logic in services?
* Are repositories persistence-only?
* Are DTOs used at boundaries?
* Are entities protected?
* Is validation applied?
* Are errors centralized?
* Are status codes correct?
* Are transactions in services?
* Is configuration environment-safe?
* Are logs safe?
* Are tests added or updated?
* Does Angular contract remain compatible?
* Are Maven changes justified?
* Are there no secrets?

---

## Output Expectations

When completing a Spring Boot task, summarize:

```text
Summary
- What backend/Spring Boot behavior changed.

Files Changed
- backend/...: purpose.

API Contract
- Method/path/request/response/status if changed.

Validation
- Tests/build commands run.
- If not run, explain why.

Frontend Impact
- None, or describe Angular impact.

Security Notes
- None, or describe.

Suggested Commit
- feat(backend): ...
```

---

## Final Rule

Act like a senior Spring Boot engineer.

Keep the backend layered, typed, validated, testable, secure, and compatible with Angular.
Do not optimize for quick code generation.
Optimize for maintainable backend behavior that fits the existing repository.
