# TypeScript Skill

## Purpose

Use this skill when writing, reviewing, refactoring, or testing TypeScript code in this repository.

This project uses:

* Angular 21.
* TypeScript.
* Spring Boot backend APIs.
* Java DTOs as backend contract source.
* Figma as UI design source.
* `Figma Dev MCP` for Figma inspection when UI is involved.

This skill defines how TypeScript should be used in the frontend: strict typing, clear models, safe API contracts, predictable null handling, readable utility types, and maintainable Angular integration.

Do not use TypeScript only as “JavaScript with types.”
Use it to make frontend behavior safer, clearer, and harder to break.

---

## When to Use This Skill

Invoke this skill before:

* Creating or modifying TypeScript interfaces.
* Creating or modifying API models.
* Creating or modifying view models.
* Typing Angular services.
* Typing reactive forms.
* Typing component inputs/outputs.
* Typing signals or state.
* Refactoring TypeScript code.
* Replacing `any`.
* Creating utility types.
* Creating discriminated unions.
* Mapping backend DTOs to frontend models.
* Reviewing frontend type safety.
* Writing frontend tests.

---

## Related Skills

Use with:

| Task                             | Additional Skills |
| -------------------------------- | ----------------- |
| Angular components/services      | `angular-21`      |
| Figma UI implementation          | `figma-ui`        |
| Backend API contracts            | `api-contracts`   |
| Frontend tests                   | `angular-testing` |
| Bug fix or refactor              | `tdd`             |
| Security-sensitive frontend work | `security`        |
| Architecture decisions           | `architecture`    |
| Documentation                    | `docs`            |

---

## Core Principles

### 1. Type Everything That Crosses a Boundary

Always type data that crosses boundaries:

* Backend response.
* Backend request.
* Component input.
* Component output.
* Form value.
* Route parameter.
* Query parameter.
* Local storage/session storage value.
* Error object.
* Event payload.
* Figma-driven UI configuration.

Boundary data is where bugs usually enter.

---

### 2. Avoid `any`

Do not use `any` unless there is a strong reason and it is isolated.

Bad:

```typescript
const response: any = await this.http.get(url);
```

Good:

```typescript
const response = await firstValueFrom(
  this.http.get<CustomerResponse>(url)
);
```

If the type is unknown, use `unknown` and narrow it.

```typescript
function parseError(error: unknown): string {
  if (error instanceof Error) {
    return error.message;
  }

  return 'Unexpected error';
}
```

Use `any` only when:

* Interacting with a third-party library that has bad types.
* Migrating legacy code temporarily.
* There is no reasonable alternative.

When used, document why.

---

### 3. Keep API Types Aligned With Spring Boot DTOs

Frontend API types must match backend DTOs.

If backend has:

```java
public record CustomerResponse(
    Long id,
    String name,
    String email,
    boolean active
) {}
```

Frontend should have:

```typescript
export interface CustomerResponse {
  id: number;
  name: string;
  email: string;
  active: boolean;
}
```

Do not rename fields on the frontend unless you intentionally map API response to a view model.

---

### 4. Separate API Models From View Models When Needed

API models represent backend contracts.

View models represent what the UI needs.

Example:

```typescript
export interface CustomerResponse {
  id: number;
  firstName: string;
  lastName: string;
  active: boolean;
}

export interface CustomerViewModel {
  id: number;
  fullName: string;
  statusLabel: string;
}
```

Mapping:

```typescript
export function toCustomerViewModel(
  customer: CustomerResponse
): CustomerViewModel {
  return {
    id: customer.id,
    fullName: `${customer.firstName} ${customer.lastName}`,
    statusLabel: customer.active ? 'Active' : 'Inactive',
  };
}
```

Do not force UI components to understand backend-specific shapes when the UI needs a different model.

---

## Frontend Model Organization

Prefer placing models near the feature that owns them.

Recommended:

```text
frontend/src/app/features/customers/models/customer.model.ts
frontend/src/app/features/customers/models/customer-request.model.ts
frontend/src/app/features/customers/models/customer-response.model.ts
```

Shared models can go here only when reused across features:

```text
frontend/src/app/shared/models/
```

Do not put everything in `shared/models` by default.

---

## Naming Rules

Use clear names.

### API Requests

```typescript
CreateCustomerRequest
UpdateCustomerRequest
SearchCustomerRequest
```

### API Responses

```typescript
CustomerResponse
CustomerDetailResponse
CustomerSummaryResponse
CustomerSearchResponse
```

### UI View Models

```typescript
CustomerViewModel
CustomerCardViewModel
CustomerFilterViewModel
```

### Forms

```typescript
CustomerFormValue
CustomerSearchFormValue
```

### Events

```typescript
CustomerSelectedEvent
SearchSubmittedEvent
```

Avoid vague names:

```typescript
Data
Info
Result
Payload
Obj
ResponseData
AnyResponse
```

---

## Interface vs Type

### Use `interface` for object shapes

Good for:

* API response objects.
* Request bodies.
* Component input data.
* View models.
* Form values.

```typescript
export interface CustomerResponse {
  id: number;
  name: string;
  email: string;
}
```

### Use `type` for unions, utility types, aliases, and composition

```typescript
export type CustomerStatus = 'active' | 'inactive' | 'suspended';

export type CustomerId = number;

export type CustomerMap = Record<CustomerId, CustomerResponse>;
```

### Do not argue style unnecessarily

If the project already consistently uses `type` for object shapes or `interface` for most models, follow the existing convention.

Consistency beats personal preference.

---

## Literal Unions

Prefer literal unions for small fixed sets.

```typescript
export type CustomerStatus = 'active' | 'inactive' | 'suspended';
```

Use them for:

* UI status.
* API status values.
* Component variants.
* Button types.
* Alert types.
* Loading state names.

Example:

```typescript
export type AlertVariant = 'success' | 'warning' | 'error' | 'info';
```

Avoid open-ended strings when the values are known.

Bad:

```typescript
variant: string;
```

Good:

```typescript
variant: AlertVariant;
```

---

## Enums

Avoid TypeScript `enum` unless the project already uses it or there is a specific reason.

Prefer const objects plus union types.

```typescript
export const CustomerStatus = {
  Active: 'active',
  Inactive: 'inactive',
  Suspended: 'suspended',
} as const;

export type CustomerStatus =
  (typeof CustomerStatus)[keyof typeof CustomerStatus];
```

Use this pattern when you need both runtime values and type safety.

Do not introduce `enum` casually because it emits JavaScript and may create unnecessary runtime behavior.

---

## `as const`

Use `as const` for immutable literal objects.

```typescript
export const AppRoutes = {
  Customers: '/customers',
  Login: '/login',
  Dashboard: '/dashboard',
} as const;
```

This creates precise literal types.

Avoid overusing `as const` on large mutable objects.

---

## `satisfies`

Use `satisfies` when you want to validate a structure without widening or losing literal types.

```typescript
const statusLabels = {
  active: 'Active',
  inactive: 'Inactive',
  suspended: 'Suspended',
} satisfies Record<CustomerStatus, string>;
```

This helps ensure all statuses are handled.

Use it for:

* Config maps.
* Route metadata maps.
* Status label maps.
* Component variant maps.
* Figma token maps.

---

## Discriminated Unions

Use discriminated unions for UI states and typed results.

Example:

```typescript
export type LoadState<T> =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: T }
  | { status: 'empty' }
  | { status: 'error'; message: string };
```

Usage:

```typescript
function getMessage(state: LoadState<CustomerResponse[]>): string {
  switch (state.status) {
    case 'idle':
      return 'Ready';
    case 'loading':
      return 'Loading';
    case 'success':
      return `${state.data.length} customers found`;
    case 'empty':
      return 'No customers found';
    case 'error':
      return state.message;
  }
}
```

This avoids scattered booleans like:

```typescript
isLoading
hasError
isEmpty
hasData
```

Use discriminated unions when state combinations matter.

---

## Exhaustive Checks

Use exhaustive checks when handling unions.

```typescript
function assertNever(value: never): never {
  throw new Error(`Unhandled value: ${value}`);
}
```

Example:

```typescript
function getStatusLabel(status: CustomerStatus): string {
  switch (status) {
    case 'active':
      return 'Active';
    case 'inactive':
      return 'Inactive';
    case 'suspended':
      return 'Suspended';
    default:
      return assertNever(status);
  }
}
```

This helps catch missing cases when a union changes.

---

## Null and Undefined

Be explicit about absence.

Use:

```typescript
string | null
```

when a value is intentionally empty or unknown.

Use:

```typescript
property?: string
```

when the property may be omitted.

Do not mix both unless needed:

```typescript
property?: string | null
```

This is harder to reason about and should be used only when the backend contract actually allows both omission and null.

---

## Optional Properties

Use optional properties for values that may not exist.

```typescript
export interface CustomerResponse {
  id: number;
  name: string;
  email?: string;
}
```

Before using optional values, handle them:

```typescript
const emailLabel = customer.email ?? 'No email registered';
```

Do not use non-null assertion just to silence TypeScript.

Bad:

```typescript
customer.email!.toLowerCase();
```

Good:

```typescript
if (customer.email) {
  return customer.email.toLowerCase();
}
```

---

## Non-Null Assertion

Avoid `!`.

Bad:

```typescript
this.customer!.name
```

Use only when:

* Angular lifecycle guarantees the value.
* A required input is enforced.
* The project pattern requires it.
* A safer alternative would create unnecessary noise.

Prefer required inputs or explicit guards.

```typescript
@Input({ required: true }) customer!: CustomerResponse;
```

Even then, do not overuse `!` in normal logic.

---

## Unknown Error Handling

Errors should not be typed as `any`.

Bad:

```typescript
catchError((error: any) => ...)
```

Better:

```typescript
catchError((error: unknown) => {
  return throwError(() => normalizeApiError(error));
});
```

Create a normalizer if needed:

```typescript
export interface ApiError {
  code: string;
  message: string;
  fieldErrors?: FieldError[];
}

export interface FieldError {
  field: string;
  message: string;
}
```

---

## API Error Types

Keep backend error types explicit.

Example:

```typescript
export interface ApiErrorResponse {
  code: string;
  message: string;
  fieldErrors?: FieldErrorResponse[];
}

export interface FieldErrorResponse {
  field: string;
  message: string;
}
```

Use these types in services, interceptors, and forms when backend validation errors are surfaced.

Do not show raw backend error objects directly in UI.

---

## HTTP Service Typing

Always type `HttpClient` calls.

Bad:

```typescript
return this.http.get(`${this.apiUrl}/customers`);
```

Good:

```typescript
return this.http.get<CustomerResponse[]>(`${this.apiUrl}/customers`);
```

POST example:

```typescript
createCustomer(
  request: CreateCustomerRequest
): Observable<CustomerResponse> {
  return this.http.post<CustomerResponse>(
    `${this.apiUrl}/customers`,
    request
  );
}
```

Query params should be typed through request objects.

```typescript
export interface CustomerSearchRequest {
  query: string;
  active?: boolean;
  page: number;
  size: number;
}
```

---

## Type-Safe Mapping

Use mapper functions when converting API models to UI models.

```typescript
export function toCustomerViewModel(
  response: CustomerResponse
): CustomerViewModel {
  return {
    id: response.id,
    displayName: response.name,
    emailLabel: response.email ?? 'No email registered',
    status: response.active ? 'Active' : 'Inactive',
  };
}
```

Do not perform the same mapping in multiple components.

---

## Angular Component Inputs

Inputs should be typed.

```typescript
@Input({ required: true }) customer!: CustomerViewModel;
@Input() variant: CustomerCardVariant = 'default';
```

Use literal unions for variants:

```typescript
export type CustomerCardVariant = 'default' | 'compact' | 'highlighted';
```

Outputs should also be typed.

```typescript
@Output() selected = new EventEmitter<number>();
```

Do not emit raw untyped objects.

---

## Signal Typing

If the project uses Angular signals, type them clearly.

```typescript
readonly customers = signal<CustomerResponse[]>([]);
readonly selectedCustomer = signal<CustomerResponse | null>(null);
readonly error = signal<string | null>(null);
readonly isLoading = signal(false);
```

Computed values should be typed by inference where clear.

```typescript
readonly hasCustomers = computed(() => this.customers().length > 0);
```

Avoid storing the same state twice.

---

## Observable Typing

Observables should be typed.

```typescript
readonly customers$: Observable<CustomerResponse[]> =
  this.customerService.getCustomers();
```

Avoid:

```typescript
readonly data$: Observable<any>;
```

For service methods:

```typescript
getCustomer(id: number): Observable<CustomerResponse> {
  return this.http.get<CustomerResponse>(`${this.apiUrl}/customers/${id}`);
}
```

---

## Form Typing

Prefer typed form values.

Example interface:

```typescript
export interface CustomerFormValue {
  name: string;
  email: string;
}
```

Reactive form:

```typescript
readonly form = this.formBuilder.nonNullable.group({
  name: ['', [Validators.required]],
  email: ['', [Validators.required, Validators.email]],
});
```

When submitting:

```typescript
const request: CreateCustomerRequest = this.form.getRawValue();
```

For optional fields, model them explicitly.

```typescript
export interface CustomerSearchFormValue {
  query: string;
  active: boolean | null;
}
```

Avoid submitting loosely typed form values directly into services without checking shape.

---

## Route Param Typing

Route params are strings by default.

Convert and validate them.

Bad:

```typescript
const id = this.route.snapshot.paramMap.get('id') as any;
```

Good:

```typescript
const idParam = this.route.snapshot.paramMap.get('id');

if (!idParam) {
  this.router.navigate(['/customers']);
  return;
}

const id = Number(idParam);

if (Number.isNaN(id)) {
  this.router.navigate(['/customers']);
  return;
}
```

If this logic repeats, extract a utility.

---

## Local Storage and Session Storage

Values from storage are strings or null.

Never trust them blindly.

```typescript
const rawValue = localStorage.getItem('user');

if (!rawValue) {
  return null;
}

try {
  return JSON.parse(rawValue) as UserSession;
} catch {
  return null;
}
```

For safer code, use a parser/validator if the project has one.

Do not store secrets in frontend storage.

---

## Type Guards

Use type guards to narrow unknown values.

```typescript
export function isApiErrorResponse(
  value: unknown
): value is ApiErrorResponse {
  if (!value || typeof value !== 'object') {
    return false;
  }

  const candidate = value as Partial<ApiErrorResponse>;

  return typeof candidate.code === 'string'
    && typeof candidate.message === 'string';
}
```

Use type guards for:

* API errors.
* Storage parsing.
* Third-party library responses.
* Dynamic config.
* Unknown event payloads.

---

## Utility Types

Use TypeScript utility types when they improve clarity.

Common useful utilities:

```typescript
Partial<T>
Required<T>
Pick<T, K>
Omit<T, K>
Readonly<T>
Record<K, T>
NonNullable<T>
ReturnType<T>
Parameters<T>
```

Example:

```typescript
export type CustomerSummary =
  Pick<CustomerResponse, 'id' | 'name' | 'active'>;
```

Avoid deeply nested utility types that are harder to understand than a named interface.

---

## Readonly

Use `readonly` for values that should not be reassigned.

```typescript
readonly customers = signal<CustomerResponse[]>([]);
private readonly customerService = inject(CustomerService);
```

For arrays that should not be mutated:

```typescript
readonly items: readonly CustomerResponse[];
```

Do not overuse deep immutability if the project does not use it, but use `readonly` for injected services and stable class fields.

---

## Constants

Use constants for repeated values.

```typescript
export const DEFAULT_PAGE_SIZE = 20;
```

For grouped constants:

```typescript
export const PaginationDefaults = {
  Page: 0,
  Size: 20,
} as const;
```

Avoid magic strings and numbers in multiple places.

---

## Avoid Over-Generic Code

Do not overuse generics.

Good:

```typescript
export interface PageResponse<T> {
  content: T[];
  page: number;
  size: number;
  totalElements: number;
  totalPages: number;
}
```

Bad:

```typescript
export type DeepGenericDataHandler<T, U, V, X> = ...
```

Use generics when they model a real reusable pattern.

---

## API Pagination Types

If backend uses pagination, define a typed response.

```typescript
export interface PageResponse<T> {
  content: T[];
  page: number;
  size: number;
  totalElements: number;
  totalPages: number;
}
```

Usage:

```typescript
getCustomers(
  request: CustomerSearchRequest
): Observable<PageResponse<CustomerResponse>> {
  return this.http.get<PageResponse<CustomerResponse>>(
    `${this.apiUrl}/customers`,
    { params: this.toHttpParams(request) }
  );
}
```

---

## Type-Safe Config

Use typed config objects.

```typescript
export interface AppConfig {
  apiUrl: string;
  production: boolean;
}
```

Do not use loose config:

```typescript
const config: any = environment;
```

Environment values should be typed when they are used across the app.

---

## Figma-Driven Types

When implementing Figma variants, use literal unions.

```typescript
export type ButtonVariant = 'primary' | 'secondary' | 'danger';
export type ButtonSize = 'small' | 'medium' | 'large';
```

For config maps:

```typescript
const buttonClasses = {
  primary: 'button--primary',
  secondary: 'button--secondary',
  danger: 'button--danger',
} satisfies Record<ButtonVariant, string>;
```

Do not use free-form strings for known Figma variants.

---

## Security-Sensitive TypeScript

When dealing with security-sensitive frontend code:

* Do not type secrets casually.
* Do not expose tokens in public models.
* Do not log sensitive typed objects.
* Do not store passwords, secrets, or tokens in unsafe places.
* Do not use `any` around auth/session data.
* Make auth/session models explicit.

Example:

```typescript
export interface UserSession {
  userId: number;
  displayName: string;
  roles: string[];
}
```

Do not include sensitive fields unless strictly necessary.

---

## Testing TypeScript

Frontend tests should use the same types as production code.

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

For test builders:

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

Use typed builders to reduce test duplication.

---

## Refactoring Rules

Before refactoring TypeScript:

1. Understand current behavior.
2. Check existing tests.
3. Add tests if behavior is not covered.
4. Replace `any` incrementally.
5. Extract types when they clarify boundaries.
6. Avoid broad rewrites.
7. Run frontend tests/build.

Do not refactor unrelated files during a feature or hotfix.

---

## Common Anti-Patterns

Avoid:

* `any`.
* Untyped HTTP responses.
* Duplicated API models.
* Models that do not match backend DTOs.
* Free-form strings for known variants/statuses.
* Non-null assertions everywhere.
* Large generic types nobody understands.
* Huge interfaces with unrelated fields.
* One shared `DataModel` for multiple features.
* Storing backend entities directly in UI state when a view model is needed.
* Showing raw backend errors to the user.
* Blind `JSON.parse` without handling failure.
* Route params used without conversion/validation.
* Test data typed as `any`.

---

## Code Review Checklist

Before finishing TypeScript work, check:

* Are all API requests typed?
* Are all API responses typed?
* Is `any` avoided?
* Are backend DTOs aligned with frontend models?
* Are optional/null fields modeled correctly?
* Are route params converted safely?
* Are forms typed?
* Are component inputs/outputs typed?
* Are Figma variants modeled as unions?
* Are utility types readable?
* Are errors typed or safely narrowed?
* Are repeated strings/numbers extracted?
* Are tests using real types?
* Does the frontend build still pass?

---

## Output Expectations

When completing a TypeScript task, summarize:

```text
Summary
- What TypeScript/frontend typing changed.

Files Changed
- frontend/...: purpose.

Type Safety Notes
- any removed/avoided.
- API models updated.
- View models added if applicable.

Contract Impact
- None, or describe backend/API impact.

Validation
- Tests/build commands run.
- If not run, explain why.

Suggested Commit
- refactor(frontend): improve customer typing
```

---

## Final Rule

Act like a senior TypeScript engineer.

Use TypeScript to prevent bugs, not to decorate JavaScript.
Keep types clear, useful, aligned with Spring Boot contracts, and readable for the next developer or OpenCode agent.
