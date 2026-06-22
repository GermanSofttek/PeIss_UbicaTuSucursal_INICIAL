# Angular Testing Skill

## Purpose

Use this skill when writing, reviewing, refactoring, or troubleshooting frontend tests in this repository.

This project uses:

* Angular 21.
* TypeScript.
* Angular components.
* Angular services.
* Angular forms.
* Angular routing.
* Angular HTTP client.
* Spring Boot backend APIs.
* Figma as UI design source.
* `Figma Dev MCP` when tests relate to Figma-driven UI.

This skill defines how Angular tests should be written: meaningful, typed, deterministic, maintainable, and aligned with the current frontend test setup.

Do not write tests only to increase coverage.
Write tests to prove user-visible behavior, prevent regressions, and protect frontend/backend contracts.

---

## When to Use This Skill

Invoke this skill before:

* Writing Angular component tests.
* Writing Angular service tests.
* Writing HTTP service tests.
* Writing form tests.
* Writing routing tests.
* Writing guard tests.
* Writing interceptor tests.
* Writing pipe tests.
* Writing directive tests.
* Writing tests for signals or computed state.
* Writing tests for Figma-driven UI behavior.
* Refactoring frontend tests.
* Reviewing Angular test quality.
* Troubleshooting frontend test failures.
* Preparing frontend validation before PR/release.

---

## Related Skills

Use with:

| Task                                | Additional Skills |
| ----------------------------------- | ----------------- |
| Angular implementation              | `angular-21`      |
| TypeScript typing                   | `typescript`      |
| Figma-driven UI                     | `figma-ui`        |
| API contract testing                | `api-contracts`   |
| Bug fix or regression test          | `tdd`             |
| Security-sensitive frontend testing | `security`        |
| Structural decisions                | `architecture`    |
| Documentation                       | `docs`            |

---

## First Rule: Inspect the Test Stack

Before writing tests, inspect the project.

Check:

```text
frontend/package.json
frontend/angular.json
frontend/vitest.config.*
frontend/karma.conf.*
frontend/jest.config.*
frontend/src/test.ts
existing *.spec.ts files
```

Do not assume the project uses Jasmine, Karma, Jest, or Vitest.

Angular projects may use:

* Vitest.
* Jasmine/Karma.
* Jest.
* Testing Library.
* Angular TestBed.
* HttpTestingController.
* Component harnesses.

Follow the existing project setup unless the task is to migrate testing tools.

---

## Core Principles

### 1. Test Behavior, Not Implementation Noise

Test what users and consuming code rely on.

Test:

* Rendered content.
* User interactions.
* Inputs.
* Outputs.
* Form validation.
* Service calls.
* HTTP method/path/body/query params.
* Loading state.
* Error state.
* Empty state.
* Navigation.
* Guard decisions.
* Interceptor behavior.
* Contract mapping.

Avoid tests that only prove Angular can instantiate a component.

Weak:

```typescript
expect(component).toBeTruthy();
```

Better:

```typescript
expect(screen.getByText('No results found')).toBeTruthy();
```

or project-equivalent DOM query.

---

### 2. Keep Tests Deterministic

Tests must pass consistently.

Avoid:

* Real backend calls.
* Real timers without control.
* Random data without reason.
* Test order dependency.
* Shared mutable state.
* Real browser storage without cleanup.
* Real geolocation without mocking.
* Real date/time without control.
* Figma or network calls during test execution.

---

### 3. Prefer Small Tests

Use the smallest useful test scope.

| Code Under Test       | Preferred Test                              |
| --------------------- | ------------------------------------------- |
| Pure function         | Direct unit test                            |
| Pipe                  | Direct pipe test                            |
| Service logic         | Service unit test                           |
| HTTP service          | HttpTestingController                       |
| Component UI behavior | Component test                              |
| Route guard           | Guard unit test                             |
| Interceptor           | HTTP/interceptor test                       |
| Full user flow        | Integration/e2e only if project supports it |

Do not use full app setup for a simple function.

---

### 4. Use Typed Test Data

Do not use `any` in tests unless unavoidable.

Bad:

```typescript
const customer: any = { id: 1 };
```

Good:

```typescript
const customer: CustomerResponse = {
  id: 1,
  name: 'Luis',
  email: 'luis@example.com',
  active: true,
};
```

Tests should reinforce type safety, not bypass it.

---

## Test File Naming

Use the project convention.

Common Angular pattern:

```text
customer-list-page.component.spec.ts
customer.service.spec.ts
auth.guard.spec.ts
auth.interceptor.spec.ts
customer.mapper.spec.ts
```

Keep tests near the code they test unless the project uses a different structure.

Example:

```text
frontend/src/app/features/customers/pages/customer-list-page/customer-list-page.component.ts
frontend/src/app/features/customers/pages/customer-list-page/customer-list-page.component.spec.ts
```

---

## Test Naming

Use clear test names.

Good:

```typescript
it('should show empty state when there are no customers', () => {});
it('should disable submit button when the form is invalid', () => {});
it('should send query params when searching customers', () => {});
it('should redirect to login when user is not authenticated', () => {});
```

Avoid:

```typescript
it('should work', () => {});
it('test 1', () => {});
it('ok', () => {});
it('component', () => {});
```

A test name should explain the expected behavior.

---

## Arrange / Act / Assert

Structure tests clearly.

```typescript
it('should emit selected customer id when card is clicked', () => {
  // arrange
  const customer = createCustomerResponse({ id: 10 });
  component.customer = customer;
  fixture.detectChanges();

  const spy = spyOn(component.selected, 'emit');

  // act
  button.click();

  // assert
  expect(spy).toHaveBeenCalledWith(10);
});
```

Equivalent `given / when / then` comments are acceptable.

Do not over-comment obvious tests, but keep complex tests readable.

---

## Component Tests

Component tests should verify how the component works with its template.

Test:

* Important rendered text.
* Inputs.
* Outputs.
* Conditional rendering.
* Button clicks.
* Form behavior.
* Loading state.
* Error state.
* Empty state.
* Disabled state.
* Accessibility-critical attributes.
* Navigation triggers when applicable.

Do not test private methods directly.

---

## Standalone Component Test Setup

For standalone components, import the component in TestBed.

Example:

```typescript
beforeEach(async () => {
  await TestBed.configureTestingModule({
    imports: [CustomerCardComponent],
  }).compileComponents();

  fixture = TestBed.createComponent(CustomerCardComponent);
  component = fixture.componentInstance;
});
```

If the component imports its own dependencies, keep the test setup minimal.

Do not import unrelated modules just to make the test pass.

---

## Component Input Tests

Test that typed inputs render correctly.

```typescript
it('should render customer name', () => {
  component.customer = createCustomerResponse({
    name: 'Luis',
  });

  fixture.detectChanges();

  expect(fixture.nativeElement.textContent).toContain('Luis');
});
```

For required inputs, provide them before `detectChanges()`.

---

## Component Output Tests

Test event emission.

```typescript
it('should emit customer id when selected', () => {
  component.customer = createCustomerResponse({ id: 7 });
  const emitSpy = spyOn(component.selected, 'emit');

  fixture.detectChanges();

  fixture.nativeElement
    .querySelector('[data-testid="select-customer"]')
    .click();

  expect(emitSpy).toHaveBeenCalledWith(7);
});
```

Use project-approved selectors.
Prefer stable test selectors over fragile CSS layout selectors when available.

---

## DOM Queries

Prefer queries that reflect user-visible behavior.

Good:

```typescript
expect(fixture.nativeElement.textContent).toContain('Customers');
```

Better if using Testing Library:

```typescript
screen.getByRole('button', { name: /search/i });
screen.getByLabelText(/email/i);
screen.getByText(/no results/i);
```

Avoid fragile selectors:

```typescript
document.querySelector('div > div:nth-child(3) > span');
```

If the project does not use Testing Library, use stable `data-testid` or semantic selectors where reasonable.

---

## Test IDs

Use test IDs only when semantic queries are not enough.

Example:

```html
<button data-testid="submit-search">Search</button>
```

Do not overuse test IDs for everything.

Prefer accessible labels and roles first.

---

## Testing Control Flow

If the component uses modern Angular control flow:

```html
@if (isLoading()) {
  <app-loading-state />
} @else if (error()) {
  <app-error-state />
} @else {
  <app-results-list />
}
```

Test each branch:

* Loading.
* Error.
* Empty.
* Content.

Do not only test the happy path.

---

## Testing Signals

For signal-based components, update signals directly or through public methods.

Example:

```typescript
it('should show loading state', () => {
  component.isLoading.set(true);

  fixture.detectChanges();

  expect(fixture.nativeElement.textContent).toContain('Loading');
});
```

For computed values:

```typescript
it('should report whether customers exist', () => {
  component.customers.set([]);

  expect(component.hasCustomers()).toBeFalse();

  component.customers.set([createCustomerResponse()]);

  expect(component.hasCustomers()).toBeTrue();
});
```

Do not test Angular internals.
Test the state behavior and rendered output.

---

## Testing Observables

For Observables:

* Mock services.
* Emit controlled values.
* Avoid real HTTP unless using HttpTestingController.
* Avoid nested timing complexity when possible.
* Clean up subscriptions if manually subscribing in tests.

If component uses `async` pipe, set up observable values and call `fixture.detectChanges()`.

Example:

```typescript
customerService.getCustomers.and.returnValue(of([createCustomerResponse()]));

fixture.detectChanges();

expect(fixture.nativeElement.textContent).toContain('Luis');
```

For errors:

```typescript
customerService.getCustomers.and.returnValue(
  throwError(() => new Error('Network error'))
);
```

---

## Service Tests

Service tests should verify service behavior in isolation.

For non-HTTP services, instantiate with mocked dependencies.

For HTTP services, use Angular HTTP testing utilities.

Test:

* Method return value.
* Mapping.
* Error handling.
* Storage behavior.
* State updates.
* Side effects that are part of the public contract.

Avoid testing private helpers directly.

---

## HTTP Service Tests

HTTP services must not call real backend APIs.

Use `HttpTestingController` or the project’s existing equivalent.

Modern provider setup:

```typescript
beforeEach(() => {
  TestBed.configureTestingModule({
    providers: [
      CustomerService,
      provideHttpClient(),
      provideHttpClientTesting(),
    ],
  });

  service = TestBed.inject(CustomerService);
  httpMock = TestBed.inject(HttpTestingController);
});

afterEach(() => {
  httpMock.verify();
});
```

Test example:

```typescript
it('should get customers', () => {
  const expectedCustomers: CustomerResponse[] = [
    createCustomerResponse({ id: 1, name: 'Luis' }),
  ];

  service.getCustomers().subscribe(customers => {
    expect(customers).toEqual(expectedCustomers);
  });

  const request = httpMock.expectOne('/api/customers');

  expect(request.request.method).toBe('GET');

  request.flush(expectedCustomers);
});
```

Always call:

```typescript
httpMock.verify();
```

after each HTTP test.

---

## HTTP Query Param Tests

Test query params explicitly.

```typescript
it('should send search query params', () => {
  service.searchCustomers({
    query: 'test',
    active: true,
    page: 0,
    size: 20,
  }).subscribe();

  const request = httpMock.expectOne(req =>
    req.url === '/api/customers'
      && req.params.get('query') === 'test'
      && req.params.get('active') === 'true'
      && req.params.get('page') === '0'
      && req.params.get('size') === '20'
  );

  expect(request.request.method).toBe('GET');

  request.flush({ content: [], page: 0, size: 20, totalElements: 0, totalPages: 0 });
});
```

Do not only assert that a request happened.
Assert the method, path, params, and body where relevant.

---

## HTTP Body Tests

For POST/PUT/PATCH, test body shape.

```typescript
it('should create customer with request body', () => {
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

This protects the Spring Boot API contract.

---

## HTTP Error Tests

Test expected error behavior.

```typescript
it('should propagate API validation error', () => {
  const apiError: ApiErrorResponse = {
    code: 'VALIDATION_ERROR',
    message: 'Invalid request',
    fieldErrors: [
      { field: 'email', message: 'Invalid email' },
    ],
  };

  service.createCustomer(createCustomerRequest()).subscribe({
    next: () => fail('Expected error'),
    error: error => {
      expect(error.status).toBe(400);
      expect(error.error).toEqual(apiError);
    },
  });

  const request = httpMock.expectOne('/api/customers');

  request.flush(apiError, {
    status: 400,
    statusText: 'Bad Request',
  });
});
```

Do not show raw error objects directly in component UI unless the component intentionally normalizes them.

---

## Form Tests

Test forms like users use them.

Test:

* Initial invalid state.
* Required validation.
* Format validation.
* Submit disabled state.
* Submit with valid values.
* Mark touched on invalid submit.
* Backend validation errors.
* Reset behavior if applicable.
* Loading/saving state.

Example:

```typescript
it('should not submit invalid form', () => {
  const submitSpy = spyOn(component, 'submit').and.callThrough();

  component.form.setValue({
    name: '',
    email: 'invalid',
  });

  component.submit();

  expect(component.form.invalid).toBeTrue();
  expect(customerService.createCustomer).not.toHaveBeenCalled();
});
```

For valid submit:

```typescript
it('should submit valid form', () => {
  customerService.createCustomer.and.returnValue(of(createCustomerResponse()));

  component.form.setValue({
    name: 'Luis',
    email: 'luis@example.com',
  });

  component.submit();

  expect(customerService.createCustomer).toHaveBeenCalledWith({
    name: 'Luis',
    email: 'luis@example.com',
  });
});
```

---

## Testing Backend Validation Errors in Forms

If backend returns field errors, test mapping to form controls.

```typescript
it('should show backend email validation error', () => {
  const apiError: ApiErrorResponse = {
    code: 'VALIDATION_ERROR',
    message: 'Invalid request',
    fieldErrors: [
      { field: 'email', message: 'Email already exists' },
    ],
  };

  customerService.createCustomer.and.returnValue(
    throwError(() => apiError)
  );

  component.form.setValue({
    name: 'Luis',
    email: 'luis@example.com',
  });

  component.submit();

  expect(component.form.controls.email.errors?.['server'])
    .toBe('Email already exists');
});
```

Use the project’s actual error-mapping pattern.

---

## Router Tests

Use router testing utilities according to project setup.

Test:

* Navigation after success.
* Redirects.
* Route params.
* Query params.
* Route guard decisions.
* Link presence when relevant.

For navigation method:

```typescript
it('should navigate to customers after create', () => {
  const router = TestBed.inject(Router);
  const navigateSpy = spyOn(router, 'navigate');

  customerService.createCustomer.and.returnValue(of(createCustomerResponse()));

  component.form.setValue({
    name: 'Luis',
    email: 'luis@example.com',
  });

  component.submit();

  expect(navigateSpy).toHaveBeenCalledWith(['/customers']);
});
```

Do not test Angular Router internals.
Test your routing behavior.

---

## Route Param Tests

Route params are strings. Test conversion and invalid params.

```typescript
it('should load customer from route id', () => {
  // use project route mock pattern
});
```

Test invalid ID behavior:

```typescript
it('should redirect when route id is invalid', () => {
  // arrange invalid param
  // expect redirect or error state
});
```

---

## Guard Tests

Guards should be tested as pure decisions when possible.

Test:

* Authenticated user allowed.
* Unauthenticated user redirected.
* User without role rejected.
* User with role allowed.

Example pattern:

```typescript
it('should redirect unauthenticated user to login', () => {
  authService.isAuthenticated.and.returnValue(false);

  const result = TestBed.runInInjectionContext(() => authGuard());

  expect(result).toEqual(router.createUrlTree(['/login']));
});
```

Adjust to the project’s actual guard signature.

Remember: guards improve frontend UX, but backend enforces real security.

---

## Interceptor Tests

Test interceptors through HTTP calls.

Test:

* Adds auth header when token exists.
* Does not add auth header when token is absent.
* Does not log token.
* Handles 401 if project uses global auth handling.
* Preserves original request data.

Example:

```typescript
it('should add authorization header', () => {
  authService.token.and.returnValue('test-token');

  httpClient.get('/api/customers').subscribe();

  const request = httpMock.expectOne('/api/customers');

  expect(request.request.headers.get('Authorization')).toBe('Bearer test-token');

  request.flush([]);
});
```

Do not test interceptors by calling private internals.

---

## Pipe Tests

Pure pipes can be tested directly.

```typescript
it('should format active status', () => {
  const pipe = new StatusLabelPipe();

  expect(pipe.transform('active')).toBe('Active');
});
```

Test:

* Normal cases.
* Edge cases.
* Unknown values if allowed.
* Null/empty values if supported.

---

## Directive Tests

Test directives through a host component.

Check:

* DOM behavior.
* Classes.
* Attributes.
* Events.
* Inputs.

Do not test directive internals directly if behavior is visible in DOM.

---

## Testing Figma-Driven UI

For UI implemented from Figma, tests should verify behavior, not pixel-perfect layout.

Test:

* Key text appears.
* Buttons/actions work.
* Form states work.
* Loading/error/empty states exist.
* Variants render correct semantic classes.
* Accessibility-critical labels exist.
* Required user interactions work.

Do not write fragile tests for exact pixel values.

Figma fidelity is reviewed separately through `figma-ui` and `reviewer-agent`.

---

## Accessibility Tests

At minimum, check accessibility-relevant behavior in component tests:

* Inputs have labels.
* Icon-only buttons have accessible names.
* Error messages appear.
* Disabled state works.
* Buttons use correct text.
* Important headings render.

Example:

```typescript
expect(fixture.nativeElement.querySelector('label')?.textContent)
  .toContain('Email');
```

If the project uses Testing Library, prefer:

```typescript
screen.getByLabelText(/email/i);
screen.getByRole('button', { name: /submit/i });
```

---

## Test Data Builders

Create typed test builders for repeated objects.

Example:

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

For requests:

```typescript
export function createCustomerRequest(
  override: Partial<CreateCustomerRequest> = {}
): CreateCustomerRequest {
  return {
    name: 'Luis',
    email: 'luis@example.com',
    ...override,
  };
}
```

Do not repeat giant mock objects in every test.

---

## Mocking Services

Use typed mocks.

Jasmine-style:

```typescript
let customerService: jasmine.SpyObj<CustomerService>;

beforeEach(() => {
  customerService = jasmine.createSpyObj<CustomerService>(
    'CustomerService',
    ['getCustomers', 'createCustomer']
  );
});
```

Vitest-style:

```typescript
const customerServiceMock = {
  getCustomers: vi.fn(),
  createCustomer: vi.fn(),
};
```

Follow the project’s runner.

Do not mix Jasmine and Vitest syntax in the same project unless migration is in progress.

---

## Avoid Real Browser APIs Without Control

Mock browser APIs when needed.

Examples:

* `localStorage`
* `sessionStorage`
* `navigator.geolocation`
* `window.location`
* `matchMedia`
* `ResizeObserver`
* `IntersectionObserver`

Clean up after tests.

Do not let one test’s browser state affect another test.

---

## Testing Local Storage

Example:

```typescript
beforeEach(() => {
  localStorage.clear();
});

afterEach(() => {
  localStorage.clear();
});
```

Test invalid stored data:

```typescript
it('should return null when stored session is invalid JSON', () => {
  localStorage.setItem('session', '{invalid');

  expect(service.getSession()).toBeNull();
});
```

Do not store real tokens or sensitive data in tests.

---

## Timers and Async Behavior

Use the project’s async testing style.

Possible tools:

* `fakeAsync`
* `tick`
* `waitForAsync`
* async/await
* Vitest fake timers
* Jest fake timers

Do not mix timer systems randomly.

Example Angular style:

```typescript
it('should debounce search input', fakeAsync(() => {
  component.searchControl.setValue('abc');

  tick(300);

  expect(customerService.search).toHaveBeenCalledWith('abc');
}));
```

Use timers only when the code actually depends on time.

---

## Snapshot Tests

Avoid snapshot tests for Angular templates unless the project already uses them carefully.

Snapshot tests can become noisy and approve accidental changes.

Prefer specific behavior assertions.

---

## Coverage

Coverage is useful, but not the goal.

Prioritize tests for:

* Business-critical flows.
* API contract boundaries.
* Forms.
* Error handling.
* Auth/authorization UI behavior.
* Regression fixes.
* Complex conditional rendering.
* Figma-driven interactions.

Do not write meaningless tests just to raise coverage.

---

## Testing API Contract With Spring Boot

When Angular consumes Spring Boot endpoints, tests should protect:

* HTTP method.
* Endpoint path.
* Request body.
* Query params.
* Response model.
* Error model.
* Pagination model.
* Authentication headers if applicable.

If backend DTO changes, update TypeScript models and tests.

Coordinate with:

* `api-contracts`
* `typescript`
* `spring-boot`

---

## Test Commands

Use scripts from `frontend/package.json`.

Common commands:

```bash
cd frontend
npm test
npm run test
npm run test:watch
npm run test:coverage
npm run lint
npm run build
```

Use only commands that actually exist in `package.json`.

Do not claim tests passed unless they were run.

If the project uses Angular CLI:

```bash
ng test
```

If the project uses npm scripts, prefer npm scripts so CI and local behavior match.

---

## Troubleshooting Test Failures

When a frontend test fails, inspect:

```text
Failing test file
Failing test name
Exact assertion failure
Console errors
Template errors
Missing provider errors
Missing import errors
Async/timer behavior
Mock service behavior
HTTP mock verification
Recent code changes
Recent dependency changes
```

Do not immediately weaken or delete the test.

Ask:

```text
Did intended behavior change?
Is the test protecting valid behavior?
Is the test too coupled to implementation details?
Is the mock setup wrong?
Is there an Angular provider/import missing?
Is the production code wrong?
```

---

## Common Angular Test Failures

### Missing Provider

Likely cause:

* Service not provided.
* Missing mock.
* Missing router provider.
* Missing HTTP provider.

Fix by providing only what the test needs.

---

### Unknown Element

Likely cause:

* Standalone component not imported.
* Child component not mocked/imported.
* Wrong TestBed setup.

Prefer importing the component under test and necessary dependencies.

---

### HTTP Request Not Matched

Likely cause:

* Wrong URL.
* Query params mismatch.
* Request not executed because no subscription.
* Missing `flush`.
* Missing `httpMock.verify()`.

Check method, URL, params, and body.

---

### Async Test Fails

Likely cause:

* Missing `tick`.
* Promise not awaited.
* Observable not flushed.
* Timer not controlled.
* Change detection not triggered.

Use one async strategy consistently.

---

## Review Checklist

Before finishing Angular test work, check:

* Did you inspect existing test framework?
* Are tests typed?
* Is `any` avoided?
* Are tests behavior-focused?
* Are component tests checking rendered output?
* Are service tests isolated?
* Are HTTP calls mocked?
* Does `httpMock.verify()` run after HTTP tests?
* Are forms tested for valid and invalid states?
* Are loading/error/empty states covered where relevant?
* Are route/guard/interceptor behaviors covered when changed?
* Are tests deterministic?
* Are browser APIs mocked when needed?
* Are test data builders used where helpful?
* Are no real backend calls made?
* Does the frontend test command pass?

---

## Common Anti-Patterns

Avoid:

* Tests that only check component creation.
* Untyped mocks.
* `any` test data.
* Real backend HTTP calls.
* Brittle CSS selectors.
* Testing private methods.
* Over-mocking the component under test.
* Testing Angular internals.
* Snapshot-only testing.
* Ignoring error/empty/loading states.
* Not verifying HTTP requests.
* Forgetting `httpMock.verify()`.
* Mixing Jasmine/Jest/Vitest APIs randomly.
* Disabling tests instead of fixing them.
* Deleting tests because they fail.
* Claiming validation without running tests.

---

## Output Expectations

When completing Angular test work, summarize:

```text
Summary
- What frontend behavior was tested.

Files Changed
- frontend/src/app/.../*.spec.ts: purpose.

Coverage Notes
- Component behavior:
- Service/API behavior:
- Form behavior:
- Error/empty/loading states:
- Regression:

Validation
- Commands run.
- Result.
- If not run, explain why.

Risk
- Remaining untested areas, if any.

Suggested Commit
- test(frontend): add coverage for customer search form
```

---

## Final Rule

Act like a senior Angular test engineer.

Frontend tests are not decoration.
They are executable proof that the UI behaves correctly, typed services honor backend contracts, and user flows do not break during future changes.
