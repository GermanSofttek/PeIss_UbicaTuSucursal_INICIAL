# TDD Skill

## Purpose

Use this skill when creating, fixing, refactoring, or reviewing code through a test-driven or test-supported workflow.

This project uses:

* Java 21.
* Spring Boot.
* Maven.
* JUnit 5.
* Mockito.
* Angular 21.
* TypeScript.
* Angular testing tools.
* Spring Boot backend APIs consumed by Angular frontend.
* Figma-driven UI when applicable.

This skill defines how agents should approach changes safely: understand expected behavior, inspect existing tests, add or update tests, implement the smallest correct change, run validation, and refactor only when behavior is protected.

TDD here does not mean every task must strictly start with a failing test.
It means every meaningful behavior change should be protected by appropriate tests.

---

## When to Use This Skill

Invoke this skill before:

* Fixing bugs.
* Adding backend features.
* Adding frontend features.
* Refactoring existing code.
* Changing business logic.
* Changing API contracts.
* Changing validation behavior.
* Changing error handling.
* Changing forms.
* Changing services.
* Changing route guards.
* Changing interceptors.
* Changing mappers.
* Changing repository queries.
* Reviewing untested changes.
* Preparing PR/release validation.

---

## Related Skills

Use with:

| Task                            | Additional Skills                             |
| ------------------------------- | --------------------------------------------- |
| Java backend logic              | `java-21`, `spring-boot`, `junit-5`           |
| Angular frontend logic          | `angular-21`, `typescript`, `angular-testing` |
| API contract changes            | `api-contracts`                               |
| Maven validation                | `maven`                                       |
| Figma-driven UI                 | `figma-ui`, `angular-testing`                 |
| Security-sensitive changes      | `security`                                    |
| Architecture-sensitive refactor | `architecture`                                |
| Release readiness               | `git-release`                                 |
| Documentation                   | `docs`                                        |

---

## Core Principles

### 1. Protect Behavior Before Changing It

Before changing code, understand what behavior exists and what behavior should change.

Check:

* User request.
* Existing implementation.
* Existing tests.
* API contract.
* Figma design if UI is involved.
* Edge cases.
* Error behavior.
* Validation rules.
* Security impact.

Do not change code blindly.

---

### 2. Add or Update Tests for Meaningful Behavior

A meaningful behavior change should usually include a test.

Examples:

* New service rule.
* New endpoint.
* New form validation.
* New error state.
* New mapper behavior.
* New API field.
* New route guard behavior.
* Bug fix.
* Regression fix.
* Query/filter/sort change.

A test may be skipped only when the change is truly trivial, such as a text-only copy change, and the reason should be stated.

---

### 3. Red, Green, Refactor

Use this cycle when practical:

```text
Red:
- Write or update a test that fails for the current behavior.

Green:
- Make the smallest correct code change to pass the test.

Refactor:
- Improve structure without changing behavior.
- Keep tests passing.
```

Do not refactor first if the behavior is not protected.

---

### 4. Test the Right Layer

Choose the smallest useful test.

| Change                       | Preferred Test                                         |
| ---------------------------- | ------------------------------------------------------ |
| Pure Java method             | Unit test                                              |
| Spring service business rule | Service unit test                                      |
| REST controller contract     | Controller test                                        |
| Repository query             | Repository test                                        |
| API request/response shape   | Backend controller test + frontend HTTP test           |
| Angular component UI state   | Component test                                         |
| Angular service HTTP call    | HTTP service test                                      |
| Angular form behavior        | Component/form test                                    |
| Route guard                  | Guard test                                             |
| Interceptor                  | Interceptor/HTTP test                                  |
| Figma UI behavior            | Component test + manual fidelity review                |
| Security behavior            | Backend security test, plus frontend UX test if needed |

Do not use full integration tests where a unit test would be clearer and faster.

---

## TDD Workflow

Use this workflow for feature work, bug fixes, and refactors.

### Step 1: Understand the Task

Identify:

```text
Requested behavior:
Current behavior:
Expected change:
Affected area:
- backend
- frontend
- full stack
- tests
- docs

Risk:
- low
- medium
- high
```

Do not assume the intended behavior if the code already defines it.

---

### Step 2: Inspect Existing Tests

Before writing new tests, search for existing ones.

Backend:

```text
backend/src/test/
```

Frontend:

```text
frontend/src/**/*.spec.ts
```

Check:

* Similar tests.
* Existing patterns.
* Test utilities.
* Test data builders.
* Mock styles.
* Naming conventions.
* Validation commands.
* Test framework.

Follow existing test style.

---

### Step 3: Decide Test Scope

Pick the right test type.

Backend examples:

```text
Service business rule -> JUnit 5 unit test
Controller endpoint contract -> MockMvc/WebMvc test
Repository query -> DataJpa test
Mapper logic -> mapper unit test
Validation rule -> validator test
```

Frontend examples:

```text
Component rendering -> component test
Form validation -> component/form test
HTTP service -> HttpTestingController test
Guard -> guard test
Interceptor -> HTTP/interceptor test
Pure utility -> direct unit test
```

---

### Step 4: Write or Update the Test

Test expected behavior clearly.

A good test has:

* Clear name.
* Simple setup.
* One main behavior.
* Meaningful assertions.
* No real external services.
* Typed data.
* Deterministic inputs.

Do not write tests that only prove the component/class exists.

Bad:

```typescript
expect(component).toBeTruthy();
```

Better:

```typescript
expect(fixture.nativeElement.textContent).toContain('No results found');
```

Bad:

```java
assertNotNull(response);
```

Better:

```java
assertThat(response.name()).isEqualTo("Luis");
assertThat(response.email()).isEqualTo("luis@example.com");
```

---

### Step 5: Confirm Failure When Practical

If fixing a bug or adding behavior, the new test should fail before the fix.

This confirms the test is meaningful.

If you cannot run the test, say so clearly.

Do not pretend the test failed or passed.

---

### Step 6: Implement the Smallest Correct Change

After the test exists, change only what is needed.

Rules:

* Keep scope tight.
* Avoid unrelated formatting.
* Avoid broad refactors.
* Avoid changing public contracts accidentally.
* Avoid adding dependencies without need.
* Avoid weakening existing tests.
* Avoid deleting failing tests to pass.

---

### Step 7: Run Relevant Tests

Run the smallest relevant test first.

Backend:

```bash
cd backend
./mvnw -Dtest=CustomerServiceTest test
```

Then broader validation:

```bash
cd backend
./mvnw test
./mvnw clean verify
```

Frontend:

```bash
cd frontend
npm run test
npm run build
```

Use only commands that exist in the project.

Do not claim validation passed unless it was actually run.

---

### Step 8: Refactor Safely

Refactor only after tests pass.

Refactor for:

* Readability.
* Naming.
* Duplication.
* Smaller methods.
* Better typing.
* Better layer boundaries.
* Simpler tests.
* Clearer mapping.

Do not change behavior during refactor unless the test is updated and the behavior change is intentional.

---

### Step 9: Re-run Tests

After refactoring, run the relevant tests again.

A refactor is not complete until tests still pass.

---

### Step 10: Summarize

Every TDD-supported change should summarize:

```text
Summary:
- What behavior changed.

Tests:
- Added/updated:
- Commands run:
- Result:

Implementation:
- Files changed:
- Why:

Risk:
- Remaining concerns:

Suggested commit:
- ...
```

---

## Backend TDD Guidelines

### Service Logic

For Spring Boot services, test business rules with JUnit 5 and Mockito.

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

Use service tests for:

* Business rules.
* Not found.
* Conflict.
* Validation logic.
* Transaction-sensitive behavior when meaningful.
* Repository coordination.
* Regression bugs.

---

### Controller Contracts

For REST endpoints, test the HTTP contract.

Test:

* Method.
* Path.
* Request body.
* Query params.
* Status code.
* Response body.
* Error response.
* Validation.
* Auth behavior if relevant.

Example:

```java
mockMvc.perform(post("/api/customers")
        .contentType(MediaType.APPLICATION_JSON)
        .content("""
            {
              "name": "Luis",
              "email": "luis@example.com"
            }
            """))
    .andExpect(status().isCreated())
    .andExpect(jsonPath("$.name").value("Luis"))
    .andExpect(jsonPath("$.email").value("luis@example.com"));
```

---

### Repository Queries

For custom repository queries, add repository tests.

Test:

* Matching records.
* No results.
* Filters.
* Sorting.
* Pagination.
* Edge cases.
* Native query behavior if present.

Do not rely only on service tests for complex custom queries.

---

### Mappers

Test mappers when mapping has logic.

Test:

* Field mapping.
* Renamed fields.
* Derived fields.
* Null handling.
* Enum conversion.
* Sensitive field omission.

Simple one-to-one mappers may not need exhaustive tests unless the API contract is important.

---

### Backend Validation

When validation changes, test both:

* DTO Bean Validation.
* Controller bad request behavior.

Backend validation is authoritative.
Angular validation is only UX support.

---

## Frontend TDD Guidelines

### Component Behavior

Test UI behavior that users rely on.

Examples:

* Shows loading state.
* Shows empty state.
* Shows error state.
* Displays API data.
* Emits event on click.
* Navigates after success.
* Disables button while saving.
* Shows validation messages.

Example:

```typescript
it('should show empty state when customers list is empty', () => {
  component.customers.set([]);

  fixture.detectChanges();

  expect(fixture.nativeElement.textContent).toContain('No customers found');
});
```

---

### Form Behavior

Test forms thoroughly.

Test:

* Initial invalid state.
* Required fields.
* Format validation.
* Submit disabled state.
* Invalid submit does not call service.
* Valid submit calls service with typed request.
* Backend field errors map to controls.
* Loading/saving state.

Example:

```typescript
it('should not submit invalid form', () => {
  component.form.setValue({
    name: '',
    email: 'invalid',
  });

  component.submit();

  expect(customerService.createCustomer).not.toHaveBeenCalled();
});
```

---

### HTTP Services

For Angular services, test the API contract.

Test:

* HTTP method.
* URL.
* Query params.
* Body.
* Response shape.
* Error behavior.

Example:

```typescript
it('should create customer', () => {
  const requestBody: CreateCustomerRequest = {
    name: 'Luis',
    email: 'luis@example.com',
  };

  service.createCustomer(requestBody).subscribe();

  const request = httpMock.expectOne('/api/customers');

  expect(request.request.method).toBe('POST');
  expect(request.request.body).toEqual(requestBody);

  request.flush(createCustomerResponse());
});
```

Always verify no unexpected HTTP calls remain.

---

### Signals and State

For signal-based UI, test state transitions.

Example:

```typescript
it('should compute hasCustomers when customer list changes', () => {
  component.customers.set([]);

  expect(component.hasCustomers()).toBeFalse();

  component.customers.set([createCustomerResponse()]);

  expect(component.hasCustomers()).toBeTrue();
});
```

Test what the state means, not Angular internals.

---

### Guards and Interceptors

For guards, test decisions:

* Authenticated user allowed.
* Unauthenticated user redirected.
* Missing role rejected.
* Valid role accepted.

For interceptors, test through HTTP:

* Auth header added.
* No token logged.
* 401 handled if applicable.
* Request not corrupted.

---

## Full Stack Contract TDD

When backend and frontend communicate, protect both sides.

### Backend

Add or update controller tests for:

```text
Method
Path
Request body
Query params
Response body
Status codes
Error response
Validation
```

### Frontend

Add or update HTTP service tests for:

```text
Method
URL
Request body
Query params
Response typing
Error handling
```

### Contract Check

Confirm:

```text
Backend DTO field names match TypeScript interfaces.
Backend validation matches frontend forms.
Backend error shape matches frontend error handling.
Pagination shapes match.
Enum/status values match exactly.
Auth behavior is understood.
```

Do not update only one side of the contract.

---

## Bug Fix Workflow

When fixing a bug, follow this sequence:

```text
1. Reproduce the bug manually or from existing test failure.
2. Write a regression test that captures the bug.
3. Confirm the test fails if possible.
4. Fix the smallest amount of code.
5. Confirm the regression test passes.
6. Run nearby tests.
7. Run broader validation if risk is medium/high.
8. Summarize the bug, fix, and test.
```

Do not fix a bug silently without a regression test unless it is genuinely impractical.

---

## Refactor Workflow

When refactoring:

```text
1. Identify behavior that must stay the same.
2. Check current tests.
3. Add characterization tests if coverage is missing.
4. Refactor in small steps.
5. Run tests after each meaningful step.
6. Avoid public contract changes.
7. Avoid unrelated formatting.
8. Summarize why the refactor is safe.
```

Do not combine large refactor with new feature work unless explicitly requested.

---

## Characterization Tests

Use characterization tests when legacy code lacks tests and you need to refactor.

A characterization test captures current behavior, even if imperfect.

Example:

```text
Current behavior:
- Empty query returns all customers.
- Null active filter is ignored.
- Invalid page size returns bad request.

Add tests for these behaviors before refactoring.
```

Then refactor safely.

If current behavior is wrong and needs to change, write tests for the new expected behavior and state the change clearly.

---

## Test Data Builders

Use typed test data builders to keep tests readable.

Backend:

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

Frontend:

```typescript
export function createCustomerResponse(
  override: Partial<CustomerResponse> = {}
): CustomerResponse {
  return {
    id: 1,
    name: 'Luis',
    email: 'luis@example.com',
    active: true,
    ...override,
  };
}
```

Do not repeat large object setup in every test.

---

## Meaningful Assertions

Tests must assert meaningful behavior.

Weak:

```java
assertNotNull(result);
```

Strong:

```java
assertThat(result.id()).isEqualTo(1L);
assertThat(result.name()).isEqualTo("Luis");
```

Weak:

```typescript
expect(component).toBeTruthy();
```

Strong:

```typescript
expect(fixture.nativeElement.textContent).toContain('Luis');
```

Weak tests create false confidence.

---

## Avoid Over-Mocking

Mocks are useful, but over-mocking creates brittle tests.

Good mocking:

* Mock repository in service unit test.
* Mock service in controller test.
* Mock HTTP backend in Angular service test.
* Mock auth service in guard test.

Bad mocking:

* Mocking the class under test.
* Mocking every small helper.
* Verifying every internal method call.
* Making test depend on implementation sequence instead of output.

---

## Error Path Testing

Always consider error paths.

Backend error paths:

* Not found.
* Validation error.
* Conflict.
* Unauthorized.
* Forbidden.
* External service failure.
* Repository empty result.

Frontend error paths:

* API failure.
* Validation failure.
* Empty response.
* Unauthorized response.
* Network error.
* Invalid route param.
* Permission denial.
* Geolocation denial if map/location feature.

Happy path only is usually not enough.

---

## Edge Case Testing

Consider:

* Empty lists.
* Null/optional fields.
* Invalid IDs.
* Blank strings.
* Boundary numbers.
* Large page size.
* Unknown enum/status.
* Duplicate records.
* Missing auth.
* Slow/loading state.
* Backend field validation error.
* Mobile/responsive behavior for critical UI.

Test the edge cases that matter for the feature.

---

## Security-Sensitive Testing

For security-sensitive changes, tests are not optional.

Backend security tests may need to cover:

* Unauthenticated request.
* Unauthorized role.
* Ownership checks.
* Sensitive fields not returned.
* Error response does not leak details.
* Input validation blocks malicious values.

Frontend security-related tests may cover:

* Guard redirects.
* Sensitive UI hidden when not authorized.
* Tokens not logged.
* Error messages normalized.

But remember:

```text
Backend enforces security.
Frontend improves UX.
```

---

## Figma-Driven UI Testing

For Figma-driven UI, tests should not be pixel-perfect.

Test:

* Key copy appears.
* Expected controls exist.
* User interactions work.
* Required states render.
* Form validation works.
* Component variants produce correct semantic output.
* Accessibility-critical labels exist.

Figma fidelity should be reviewed through `figma-ui` and `reviewer-agent`.

---

## Validation Commands

Use commands that exist in the project.

Backend:

```bash
cd backend
./mvnw test
./mvnw clean verify
```

Frontend:

```bash
cd frontend
npm run test
npm run build
```

Targeted backend test:

```bash
cd backend
./mvnw -Dtest=CustomerServiceTest test
```

Targeted frontend tests depend on project setup. Inspect `package.json`.

Do not claim a command passed unless actually run.

---

## When Tests Are Not Added

If no test is added, explain why.

Acceptable reasons may include:

* Text-only documentation change.
* Pure static copy change.
* Existing tests already cover behavior.
* Change is configuration-only and validated by build.
* Task is exploratory.
* Test framework not present and adding one is out of scope.

Unacceptable reasons:

* It would take too long.
* It is probably fine.
* The change looks simple but affects behavior.
* Existing tests fail so they were skipped.
* The agent did not check.

---

## Definition of Done for TDD Work

A TDD-supported change is done when:

* Expected behavior is clear.
* Existing tests were inspected.
* Relevant tests were added or updated.
* Implementation is minimal and scoped.
* Relevant tests pass or failure is documented.
* API contracts are aligned if full stack.
* No unrelated refactor is mixed in.
* Risk is documented.
* Suggested commit is provided.

---

## Common Anti-Patterns

Avoid:

* Writing code first and never adding tests.
* Deleting failing tests.
* Weakening assertions to pass.
* Over-mocking implementation details.
* Testing private methods.
* Only testing happy paths.
* Skipping error states.
* Skipping backend validation tests.
* Skipping frontend HTTP contract tests.
* Refactoring without test coverage.
* Combining feature, refactor, and formatting changes.
* Claiming tests passed without running them.
* Adding tests that do not assert meaningful behavior.
* Using `any` in frontend tests.
* Using real external services in tests.
* Making tests depend on current time or random data.

---

## Review Checklist

Before finishing TDD-related work, check:

* Was expected behavior identified?
* Were existing tests inspected?
* Was the right test layer selected?
* Are tests meaningful?
* Are tests deterministic?
* Are tests typed?
* Are edge/error cases covered?
* Does the implementation satisfy only the requested scope?
* Were relevant tests run?
* Were failures addressed?
* Does backend/frontend contract still match?
* Is remaining risk documented?
* Is the suggested commit clear?

---

## Output Expectations

When completing a TDD task, summarize:

```text
Summary
- What behavior was added, fixed, or protected.

Tests Added/Updated
- backend/src/test/...:
- frontend/src/app/...:

TDD Notes
- Failing test created: Yes/No.
- Reason if no failing test was created:

Implementation
- Files changed:
- Scope:

Validation
- Commands run:
- Result:
- If not run, explain why.

Contract Impact
- None, or describe backend/frontend contract impact.

Risk
- Low/Medium/High and why.

Suggested Commit
- test(...): ...
- fix(...): ...
- feat(...): ...
```

---

## Final Rule

Act like a senior engineer who refuses to trade short-term speed for long-term fragility.

The goal is not dogmatic TDD.
The goal is safe change.

Every important behavior should be protected by tests, every test should prove something real, and every refactor should be backed by confidence.
