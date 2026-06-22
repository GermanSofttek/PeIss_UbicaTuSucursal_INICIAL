# JUnit 5 Skill

## Purpose

Use this skill when writing, reviewing, refactoring, or troubleshooting backend tests in this repository.

This project uses:

* Java 21.
* Spring Boot.
* Maven.
* JUnit 5.
* Mockito.
* Spring Boot Test.
* Angular 21 as frontend consumer of backend APIs.

This skill defines how backend tests should be written: clear, focused, deterministic, meaningful, and aligned with the Spring Boot architecture.

Do not write tests only to increase coverage.
Write tests to prove behavior, prevent regressions, and make future changes safer.

---

## When to Use This Skill

Invoke this skill before:

* Writing service tests.
* Writing controller tests.
* Writing repository tests.
* Writing mapper tests.
* Writing validator tests.
* Writing exception handler tests.
* Writing regression tests.
* Refactoring backend tests.
* Reviewing backend test quality.
* Troubleshooting Maven test failures.
* Adding Mockito mocks.
* Adding Spring Boot test annotations.
* Deciding between unit tests and integration tests.
* Preparing backend validation before PR/release.

---

## Related Skills

Use with:

| Task                             | Additional Skills |
| -------------------------------- | ----------------- |
| Java code under test             | `java-21`         |
| Spring Boot tests                | `spring-boot`     |
| Maven test/build commands        | `maven`           |
| API contract tests               | `api-contracts`   |
| Bug fix with regression test     | `tdd`             |
| Security-sensitive backend tests | `security`        |
| Architecture-sensitive tests     | `architecture`    |
| Documentation                    | `docs`            |

---

## Core Principles

### 1. Test Behavior, Not Implementation Noise

A good test proves what the code should do.

Test:

* Business rules.
* Validation.
* Error paths.
* Edge cases.
* API status codes.
* Response shapes.
* Repository queries.
* Mapping behavior.
* Regression scenarios.

Avoid tests that only verify private implementation details.

---

### 2. Keep Tests Deterministic

Tests must behave the same every time.

Avoid:

* Real time without control.
* Random data without seed.
* Test ordering dependency.
* Shared mutable state.
* External network calls.
* Real production services.
* Environment-specific assumptions.
* Database state leakage.

---

### 3. Prefer Fast Unit Tests for Business Logic

Use unit tests for:

* Services.
* Mappers.
* Validators.
* Utility classes.
* Pure business rules.
* Exception behavior.

Use Spring Boot integration tests only when Spring context is necessary.

Do not load the full Spring context for simple service logic.

---

### 4. Add Regression Tests for Bugs

When fixing a bug:

1. Reproduce the bug with a failing test.
2. Fix the code.
3. Confirm the test passes.
4. Keep the test as regression coverage.

Do not fix production bugs without adding a test unless the reason is clearly documented.

---

## Test Types

### Unit Tests

Use unit tests for isolated logic.

Examples:

```text
CustomerServiceTest
CustomerMapperTest
CustomerValidatorTest
CustomerStatusCalculatorTest
```

Unit tests usually use:

* JUnit 5.
* Mockito.
* AssertJ if project uses it.

They should not require Spring Boot context.

---

### Controller Tests

Use controller tests for HTTP behavior.

Test:

* Request method.
* Path.
* Path variables.
* Query params.
* Request body.
* Validation.
* Status code.
* Response body.
* Error response.
* Security behavior if relevant.

Possible tools:

* `@WebMvcTest`
* `MockMvc`
* `@SpringBootTest` when full context is needed.

---

### Repository Tests

Use repository tests for persistence behavior.

Test:

* Custom queries.
* Method query correctness.
* Pagination.
* Sorting.
* Filtering.
* Joins.
* Native queries.
* Constraints.

Possible tools:

* `@DataJpaTest`
* Test database configured by project.
* Testcontainers if the project already uses it or explicitly requires real database behavior.

---

### Integration Tests

Use integration tests when testing interaction between layers.

Test:

* Full request to response flow.
* Spring wiring.
* Transaction behavior.
* Database integration.
* Security filters.
* Serialization/deserialization.
* External integration adapters with mocked external systems.

Do not use integration tests for every small branch of business logic.

---

## Test Naming

Use descriptive test names.

Preferred style:

```java
@Test
void shouldCreateCustomerWhenEmailIsAvailable() {
}
```

Good:

```java
shouldReturnCustomerWhenIdExists
shouldThrowNotFoundWhenCustomerDoesNotExist
shouldRejectRequestWhenEmailIsInvalid
shouldReturnBadRequestWhenNameIsBlank
shouldMapEntityToResponse
```

Avoid:

```java
test1
testCreate
customerTest
shouldWork
ok
```

Test names should explain the expected behavior.

---

## Test Structure

Use Arrange / Act / Assert.

```java
@Test
void shouldReturnCustomerWhenIdExists() {
    // arrange
    Long customerId = 1L;
    Customer customer = createCustomer(customerId);
    when(customerRepository.findById(customerId)).thenReturn(Optional.of(customer));

    // act
    CustomerResponse response = customerService.findById(customerId);

    // assert
    assertThat(response.id()).isEqualTo(customerId);
    assertThat(response.name()).isEqualTo(customer.getName());
}
```

Alternative naming is acceptable:

```java
// given
// when
// then
```

Use one style consistently within the test class.

---

## Assertions

Use clear assertions.

If the project uses AssertJ, prefer:

```java
assertThat(response.id()).isEqualTo(1L);
assertThat(response.name()).isEqualTo("Luis");
assertThat(response.active()).isTrue();
```

For exceptions:

```java
assertThatThrownBy(() -> customerService.findById(99L))
    .isInstanceOf(CustomerNotFoundException.class)
    .hasMessageContaining("99");
```

JUnit assertions are also acceptable if that is the project convention:

```java
assertEquals(1L, response.id());
assertTrue(response.active());
```

Do not write weak assertions.

Bad:

```java
assertNotNull(response);
```

Better:

```java
assertThat(response)
    .extracting(CustomerResponse::id, CustomerResponse::name)
    .containsExactly(1L, "Luis");
```

---

## Mockito

Use Mockito for mocking dependencies in unit tests.

Example:

```java
@ExtendWith(MockitoExtension.class)
class CustomerServiceTest {

    @Mock
    private CustomerRepository customerRepository;

    @Mock
    private CustomerMapper customerMapper;

    @InjectMocks
    private CustomerService customerService;

    @Test
    void shouldReturnCustomerWhenIdExists() {
        Long customerId = 1L;
        Customer customer = createCustomer(customerId);
        CustomerResponse response = new CustomerResponse(customerId, "Luis", "luis@example.com");

        when(customerRepository.findById(customerId)).thenReturn(Optional.of(customer));
        when(customerMapper.toResponse(customer)).thenReturn(response);

        CustomerResponse result = customerService.findById(customerId);

        assertThat(result).isEqualTo(response);
    }
}
```

Rules:

* Mock external dependencies.
* Do not mock the class under test.
* Avoid excessive mocks.
* Avoid verifying every internal call.
* Verify interactions only when behavior depends on them.
* Prefer real mappers if mapping is simple and part of the behavior being tested.

---

## Mockito Verification

Use `verify` when interaction matters.

Good:

```java
verify(customerRepository).save(customer);
```

For no interaction:

```java
verify(customerRepository, never()).save(any());
```

Avoid verifying implementation details that make tests brittle.

Bad:

```java
verify(customerRepository, times(1)).findById(id);
verify(customerMapper, times(1)).toResponse(customer);
verifyNoMoreInteractions(customerRepository, customerMapper);
```

This can be too strict unless the interaction itself is the behavior being protected.

---

## Argument Matchers

Use argument matchers carefully.

Good:

```java
when(customerRepository.existsByEmail(eq("luis@example.com")))
    .thenReturn(false);
```

For captured values:

```java
ArgumentCaptor<Customer> captor = ArgumentCaptor.forClass(Customer.class);

verify(customerRepository).save(captor.capture());

Customer savedCustomer = captor.getValue();
assertThat(savedCustomer.getEmail()).isEqualTo("luis@example.com");
```

Avoid mixing raw values and matchers incorrectly.

Bad:

```java
when(service.find(any(), "ACTIVE")).thenReturn(result);
```

Use:

```java
when(service.find(any(), eq("ACTIVE"))).thenReturn(result);
```

---

## Test Data Builders

Use builders or factory methods to reduce duplication.

Example:

```java
private Customer createCustomer(Long id) {
    Customer customer = new Customer();
    customer.setId(id);
    customer.setName("Luis");
    customer.setEmail("luis@example.com");
    customer.setActive(true);
    return customer;
}
```

For flexible test data:

```java
private Customer createCustomer(
    Long id,
    String email,
    boolean active
) {
    Customer customer = new Customer();
    customer.setId(id);
    customer.setName("Luis");
    customer.setEmail(email);
    customer.setActive(active);
    return customer;
}
```

Avoid massive setup blocks inside every test.

---

## Parameterized Tests

Use parameterized tests when the same behavior should be verified for multiple inputs.

Example:

```java
@ParameterizedTest
@ValueSource(strings = {"", " ", "\t"})
void shouldRejectBlankName(String name) {
    CreateCustomerRequest request = new CreateCustomerRequest(name, "luis@example.com");

    Set<ConstraintViolation<CreateCustomerRequest>> violations =
        validator.validate(request);

    assertThat(violations).isNotEmpty();
}
```

Use for:

* Validation cases.
* Status mappings.
* Enum mappings.
* Boundary values.
* Input normalization.
* Error message variations.

Do not use parameterized tests if it makes the test harder to read.

---

## Nested Tests

Use `@Nested` to organize related scenarios.

Example:

```java
class CustomerServiceTest {

    @Nested
    class FindById {

        @Test
        void shouldReturnCustomerWhenExists() {
        }

        @Test
        void shouldThrowNotFoundWhenMissing() {
        }
    }

    @Nested
    class Create {

        @Test
        void shouldCreateWhenEmailIsAvailable() {
        }

        @Test
        void shouldThrowConflictWhenEmailAlreadyExists() {
        }
    }
}
```

Use nested tests for readability, not as mandatory structure.

---

## Display Names

`@DisplayName` can be useful for readable test reports.

Example:

```java
@DisplayName("should reject customer creation when email already exists")
@Test
void shouldRejectDuplicateEmail() {
}
```

Use it only when it adds value.
Do not add noisy display names that repeat the method name.

---

## Service Test Guidelines

Services should be tested for business behavior.

Test:

* Successful use case.
* Not found.
* Conflict.
* Validation/business rule failure.
* Repository coordination.
* Mapping result.
* Transactional behavior when meaningful.
* Edge cases.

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

Do not test Spring annotations in simple unit tests unless there is a specific reason.

---

## Controller Test Guidelines

Use controller tests to verify HTTP contract.

Example with `MockMvc`:

```java
@WebMvcTest(CustomerController.class)
class CustomerControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockBean
    private CustomerService customerService;

    @Test
    void shouldReturnCustomerWhenIdExists() throws Exception {
        CustomerResponse response = new CustomerResponse(
            1L,
            "Luis",
            "luis@example.com"
        );

        when(customerService.findById(1L)).thenReturn(response);

        mockMvc.perform(get("/api/customers/{id}", 1L))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.id").value(1L))
            .andExpect(jsonPath("$.name").value("Luis"))
            .andExpect(jsonPath("$.email").value("luis@example.com"));
    }
}
```

Test validation:

```java
@Test
void shouldReturnBadRequestWhenEmailIsInvalid() throws Exception {
    String body = """
        {
          "name": "Luis",
          "email": "not-valid"
        }
        """;

    mockMvc.perform(post("/api/customers")
            .contentType(MediaType.APPLICATION_JSON)
            .content(body))
        .andExpect(status().isBadRequest());
}
```

---

## Exception Handler Tests

If the project uses `@RestControllerAdvice`, test error responses.

Test:

* Exception type.
* HTTP status.
* Error code.
* Message.
* Field errors if validation.
* No internal details leaked.

Example checks:

```java
.andExpect(status().isNotFound())
.andExpect(jsonPath("$.code").value("CUSTOMER_NOT_FOUND"))
.andExpect(jsonPath("$.message").exists());
```

Do not expose stack traces in API tests.

---

## Repository Test Guidelines

Use repository tests for query behavior.

Example:

```java
@DataJpaTest
class CustomerRepositoryTest {

    @Autowired
    private CustomerRepository customerRepository;

    @Test
    void shouldFindByEmail() {
        Customer customer = new Customer();
        customer.setName("Luis");
        customer.setEmail("luis@example.com");
        customerRepository.save(customer);

        Optional<Customer> result =
            customerRepository.findByEmail("luis@example.com");

        assertThat(result).isPresent();
        assertThat(result.get().getName()).isEqualTo("Luis");
    }
}
```

Rules:

* Keep test data minimal.
* Test custom queries.
* Test boundary filters.
* Test sorting/pagination if implemented.
* Avoid relying on test execution order.
* Clean state through test framework conventions.

---

## Mapper Test Guidelines

Mappers should be tested when mapping has logic.

Test:

* Field mapping.
* Null handling if allowed.
* Derived fields.
* Formatting.
* Enum/status mapping.
* Sensitive field omission.

Example:

```java
@Test
void shouldMapCustomerToResponse() {
    Customer customer = createCustomer(1L);

    CustomerResponse response = customerMapper.toResponse(customer);

    assertThat(response.id()).isEqualTo(1L);
    assertThat(response.email()).isEqualTo("luis@example.com");
}
```

Simple one-to-one mapping may not need exhaustive tests unless it protects API contract.

---

## Validator Test Guidelines

Validation tests should cover:

* Valid input.
* Required fields.
* Invalid formats.
* Min/max boundaries.
* Business-specific constraints.

For Bean Validation:

```java
private Validator validator;

@BeforeEach
void setUp() {
    validator = Validation.buildDefaultValidatorFactory().getValidator();
}
```

Example:

```java
@Test
void shouldRejectInvalidEmail() {
    CreateCustomerRequest request =
        new CreateCustomerRequest("Luis", "invalid-email");

    Set<ConstraintViolation<CreateCustomerRequest>> violations =
        validator.validate(request);

    assertThat(violations).isNotEmpty();
}
```

---

## Security Test Guidelines

For security-sensitive backend endpoints, test:

* Unauthenticated request.
* Authenticated request.
* Forbidden role.
* Allowed role.
* Ownership rules.
* Sensitive fields not returned.
* Error messages do not leak internal details.

Do not rely only on frontend guards.
Backend security tests matter.

Coordinate with `security` skill.

---

## API Contract Test Guidelines

When backend APIs are consumed by Angular, controller tests should protect contract.

Check:

* Path.
* Method.
* Request shape.
* Response shape.
* Status code.
* Error shape.
* Pagination shape.
* Field names.

If Java DTO changes, update tests and coordinate with `api-contracts` and `typescript`.

---

## Test Slices

Use Spring test slices when appropriate.

Common slices:

```java
@WebMvcTest
@DataJpaTest
@JsonTest
@SpringBootTest
```

Guidance:

| Annotation        | Use                                 |
| ----------------- | ----------------------------------- |
| `@WebMvcTest`     | Controller/web layer tests          |
| `@DataJpaTest`    | Repository/JPA tests                |
| `@JsonTest`       | Serialization/deserialization tests |
| `@SpringBootTest` | Full context integration tests      |

Do not use `@SpringBootTest` just because it is easy.

Full context tests are slower and more fragile.

---

## SpringBootTest

Use `@SpringBootTest` when you need:

* Full Spring context.
* Real bean wiring.
* Multiple layers working together.
* Application configuration behavior.
* Integration with database/test containers.
* Security filter chain behavior.

Avoid it for simple service unit tests.

---

## MockBean / MockitoBean

In Spring Boot tests, use project-supported mock bean mechanism.

Common pattern:

```java
@MockBean
private CustomerService customerService;
```

If the Spring Boot version and project convention use another annotation, follow the existing project pattern.

Do not mix test styles without reason.

---

## Test Profiles

Use test profiles when the project requires separate test configuration.

Example:

```java
@ActiveProfiles("test")
```

Rules:

* Keep test config safe.
* Do not use production services.
* Do not use production credentials.
* Do not depend on developer-local paths.
* Keep test profile documented.

---

## Database Tests

For database tests:

* Use test database.
* Use migrations if project requires them.
* Keep data minimal.
* Avoid test order dependence.
* Avoid production-like credentials.
* Confirm dialect differences if query is database-specific.

If using H2 for tests, be careful: H2 may behave differently from production databases.

For database-specific behavior, prefer Testcontainers if the project uses it or approves it.

---

## Testcontainers

Use Testcontainers only when needed.

Good for:

* Database-specific SQL.
* Real integration tests.
* Messaging systems.
* External service emulators.

Avoid Testcontainers for simple unit tests.

Rules:

* Keep containers reusable where project convention allows.
* Keep tests not too slow.
* Document Docker requirement.
* Avoid adding Testcontainers dependency without reason.

---

## Time in Tests

Do not depend on actual current time.

Bad:

```java
Instant now = Instant.now();
```

Better:

```java
Clock fixedClock = Clock.fixed(
    Instant.parse("2026-01-01T00:00:00Z"),
    ZoneOffset.UTC
);
```

Inject `Clock` if production code needs current time.

This makes tests deterministic.

---

## Randomness in Tests

Avoid uncontrolled randomness.

Bad:

```java
String email = UUID.randomUUID() + "@example.com";
```

Acceptable only when uniqueness is needed and behavior does not depend on the exact value.

Prefer clear fixed values.

---

## Test Data Privacy

Do not use real personal data, real credentials, real tokens, or production-like secrets in tests.

Use safe fake data:

```text
luis@example.com
customer@example.com
test-token
```

Never commit real secrets in test resources.

---

## Assertions for Collections

Use precise collection assertions.

Good:

```java
assertThat(customers)
    .hasSize(2)
    .extracting(CustomerResponse::name)
    .containsExactly("Luis", "Ana");
```

For order-insensitive results:

```java
assertThat(customers)
    .extracting(CustomerResponse::name)
    .containsExactlyInAnyOrder("Luis", "Ana");
```

Do not use broad assertions when order matters.

---

## Exception Assertions

Use exception assertions to prove failure behavior.

```java
assertThatThrownBy(() -> service.create(request))
    .isInstanceOf(CustomerAlreadyExistsException.class)
    .hasMessageContaining("luis@example.com");
```

If using JUnit assertions:

```java
CustomerAlreadyExistsException exception = assertThrows(
    CustomerAlreadyExistsException.class,
    () -> service.create(request)
);

assertEquals("luis@example.com", exception.getEmail());
```

---

## Testing Private Methods

Do not test private methods directly.

Private methods are implementation details.

Test through public behavior.

If private logic is too complex to test through public methods, consider extracting it into a focused class with public behavior.

---

## Test Visibility

Test classes and methods can be package-private.

Example:

```java
class CustomerServiceTest {

    @Test
    void shouldCreateCustomer() {
    }
}
```

No need to mark every test class/method as `public`.

---

## Maven Test Commands

From `backend/`:

```bash
./mvnw test
```

Full validation:

```bash
./mvnw clean verify
```

Run a single test class:

```bash
./mvnw -Dtest=CustomerServiceTest test
```

Run a single test method:

```bash
./mvnw -Dtest=CustomerServiceTest#shouldCreateCustomer test
```

Fallback if wrapper is unavailable:

```bash
mvn test
mvn clean verify
```

Do not claim tests passed unless they were actually run.

---

## Troubleshooting Test Failures

When a test fails, inspect:

```text
Failing test class
Failing test method
Exact assertion failure
Stack trace first meaningful cause
Recent production code changes
Recent test changes
Spring context errors
Dependency changes
Profile/config changes
```

Do not immediately weaken or delete the test.

First ask:

```text
Did the behavior intentionally change?
Is the test protecting valid behavior?
Is the test too brittle?
Is setup wrong?
Is the production code wrong?
```

---

## Common Spring Test Failures

### ApplicationContext Fails to Load

Check:

* Missing bean.
* Wrong test slice.
* Missing `@MockBean`.
* Profile/config issue.
* Security config.
* Database config.
* Component scan assumptions.

### Mock Not Used

Check:

* Mocked wrong type.
* Bean not injected.
* New instance created manually.
* Test uses full context unexpectedly.
* Multiple beans of same type.

### 400 Instead of 200

Check:

* Request validation.
* JSON shape.
* Content type.
* Missing field.
* Wrong enum value.
* Date format.
* Path/query param mismatch.

### 404 in Controller Test

Check:

* Wrong path.
* Missing class in `@WebMvcTest`.
* Controller base path.
* Method mapping.
* Context path.

---

## Coverage

Coverage is useful, but it is not the goal by itself.

Good coverage proves behavior.

Bad coverage executes code without meaningful assertions.

Do not write meaningless tests just to raise coverage.

Prioritize:

* Business critical flows.
* Error paths.
* Contract boundaries.
* Bug regressions.
* Security-sensitive paths.

---

## Test Review Checklist

Before finishing backend test work, check:

* Does each test have a clear purpose?
* Is the test name descriptive?
* Is Arrange/Act/Assert clear?
* Are assertions meaningful?
* Are mocks necessary and not excessive?
* Is the test deterministic?
* Does it avoid real external services?
* Does it avoid production secrets/data?
* Are edge cases covered?
* Are error paths covered?
* Are API contracts protected?
* Are tests fast enough for their type?
* Does Maven test command pass?
* Are no tests disabled without reason?

---

## Common Anti-Patterns

Avoid:

* Tests that only assert `not null`.
* Tests that only assert `toBeTruthy` equivalent.
* Over-mocking everything.
* Mocking the class under test.
* Testing private methods.
* Depending on test order.
* Using real external services.
* Using real production data.
* Loading full Spring context for simple unit tests.
* Disabling tests instead of fixing them.
* Deleting tests because they fail.
* Verifying every internal method call.
* Writing brittle tests tied to implementation noise.
* Using random or current time without control.
* Hiding failures by skipping tests.
* Claiming validation without running tests.

---

## Output Expectations

When completing JUnit 5 test work, summarize:

```text
Summary
- What behavior was tested.

Files Changed
- backend/src/test/...: purpose.

Test Coverage
- Happy path:
- Error path:
- Edge cases:
- Regression:

Validation
- Commands run.
- Result.
- If not run, explain why.

Risk
- Remaining untested areas, if any.

Suggested Commit
- test(backend): add coverage for customer validation
```

---

## Final Rule

Act like a senior backend test engineer.

Tests are not decoration.
They are executable proof that the backend behaves correctly.

Write tests that are clear, focused, deterministic, and valuable for future changes.
