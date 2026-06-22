# Angular 21 Skill

## Purpose

Use this skill when writing, reviewing, refactoring, or testing Angular 21 code in this repository.

This project uses:

* Angular 21.
* TypeScript.
* HTML templates.
* CSS/SCSS according to the existing project setup.
* Angular routing.
* Angular forms.
* Angular HTTP client.
* Spring Boot backend APIs.
* Figma as the UI design source.
* `Figma Dev MCP` as the MCP server for Figma design inspection.

This skill defines how Angular 21 should be used in this project: clean components, typed services, predictable routing, maintainable forms, accessible UI, stable backend contracts, and Figma-aligned implementation.

Do not build isolated UI examples.
Every Angular change must fit the existing `frontend/` structure, existing UI conventions, backend contracts, and Figma design when applicable.

---

## When to Use This Skill

Invoke this skill before:

* Creating Angular components.
* Creating Angular pages.
* Creating or modifying routes.
* Creating or modifying services.
* Consuming backend APIs.
* Creating reactive forms.
* Creating guards.
* Creating interceptors.
* Working with signals.
* Implementing UI from Figma.
* Refactoring frontend code.
* Reviewing Angular code.
* Writing frontend tests.
* Handling loading, error, and empty states.
* Changing frontend architecture.

---

## Related Skills

Use with:

| Task                              | Additional Skills             |
| --------------------------------- | ----------------------------- |
| TypeScript models/interfaces      | `typescript`                  |
| Figma implementation              | `figma-ui`                    |
| Backend API consumption           | `api-contracts`, `typescript` |
| Frontend tests                    | `angular-testing`             |
| Bug fix or refactor               | `tdd`                         |
| Security-sensitive frontend logic | `security`                    |
| Structural decisions              | `architecture`                |
| Documentation                     | `docs`                        |

---

## Core Principles

### 1. Components Should Be Focused

Each component should have one clear responsibility.

Good components are:

* Small.
* Typed.
* Easy to test.
* Easy to reuse when appropriate.
* Clear in their inputs and outputs.
* Not overloaded with business logic.

Avoid components that:

* Fetch data, transform data, validate forms, handle layout, manage navigation, and contain business rules all at once.
* Contain complex template expressions.
* Duplicate logic that belongs in a service.
* Directly know backend implementation details.

---

### 2. Use Existing Project Patterns First

Before creating anything new, inspect existing:

* Components.
* Pages.
* Services.
* Routes.
* Models.
* Shared components.
* Styling conventions.
* Testing conventions.
* Figma mappings.

Do not introduce new folder patterns, state patterns, or styling conventions unless the project requires them.

---

### 3. Keep Backend Contracts Typed

Every request and response from Spring Boot must be typed.

Avoid `any`.

Frontend models must align with backend DTOs.

If a backend DTO changes, update:

* TypeScript interfaces.
* Angular services.
* Components using the response.
* Tests.
* Documentation if needed.

---

### 4. Respect Figma

When a task references Figma, use:

```text
Figma Dev MCP
```

Do not implement from memory or imagination.

Extract the exact:

* File.
* Page.
* Frame.
* Component.
* Variant.
* State.

Do not implement the entire Figma file if the task asks for one frame or screen.

---

## Frontend Structure

Expected structure:

```text
frontend/
├── AGENTS.md
├── package.json
├── angular.json
├── tsconfig.json
├── src/
│   ├── app/
│   │   ├── core/
│   │   │   ├── guards/
│   │   │   ├── interceptors/
│   │   │   ├── services/
│   │   │   └── config/
│   │   ├── shared/
│   │   │   ├── components/
│   │   │   ├── directives/
│   │   │   ├── pipes/
│   │   │   ├── models/
│   │   │   └── utils/
│   │   ├── features/
│   │   │   └── <feature-name>/
│   │   │       ├── components/
│   │   │       ├── pages/
│   │   │       ├── services/
│   │   │       ├── models/
│   │   │       └── <feature-name>.routes.ts
│   │   ├── app.config.ts
│   │   ├── app.routes.ts
│   │   └── app.component.ts
│   ├── assets/
│   ├── environments/
│   └── styles.scss
```

If the project already uses a different structure, follow the existing structure.

Do not reorganize folders unless the task requires it and `architecture-agent` approves it.

---

## Core / Shared / Features

### Core

Use `core/` for application-wide infrastructure:

* Singleton services.
* Guards.
* Interceptors.
* Auth services.
* App configuration.
* Global error handling.
* Global providers.

Do not place feature-specific UI in `core/`.

### Shared

Use `shared/` for reusable building blocks:

* Generic components.
* Pipes.
* Directives.
* Utilities.
* Shared models.

Rules:

* `shared/` should not depend on feature-specific code.
* Do not create shared components until reuse is real or clearly expected.
* Shared components should be configurable and generic.

### Features

Use `features/` for domain-specific functionality:

* Pages.
* Feature components.
* Feature services.
* Feature models.
* Feature routes.

Rules:

* Keep feature logic inside the feature.
* Avoid cross-feature imports unless the project already has a pattern.
* Extract to `shared/` only when reuse is legitimate.

---

## Standalone Components

Angular modern architecture favors standalone components.

Use standalone components if the project uses them.

Example:

```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-customer-card',
  standalone: true,
  templateUrl: './customer-card.component.html',
  styleUrl: './customer-card.component.scss',
})
export class CustomerCardComponent {}
```

Rules:

* Import required components, directives, and pipes explicitly.
* Keep imports minimal.
* Do not mix NgModule and standalone patterns unless the project already does.
* Do not migrate unrelated code to standalone just because Angular supports it.

---

## Component Types

### Page Components

Page components may:

* Compose feature components.
* Load route-level data.
* Coordinate page-level state.
* Interact with services.
* Handle navigation.
* Manage page-level loading/error/empty states.

Example location:

```text
frontend/src/app/features/customers/pages/customer-list-page/
```

### Presentation Components

Presentation components should:

* Receive data through inputs.
* Emit events through outputs.
* Avoid direct HTTP calls.
* Avoid route-specific logic.
* Stay reusable within a feature or shared area.

Example location:

```text
frontend/src/app/features/customers/components/customer-card/
```

---

## Component Naming

Use clear, domain-based names.

Good:

```text
customer-list-page
customer-filter-form
customer-result-card
branch-locator-map
branch-search-service
```

Avoid vague names:

```text
main-card
data-box
generic-component
new-component
test-component
```

Class names should match intent:

```typescript
export class CustomerListPageComponent {}
export class CustomerFilterFormComponent {}
export class BranchLocatorMapComponent {}
```

---

## Templates

Templates should be readable and declarative.

Templates should:

* Show relevant content.
* Handle loading state.
* Handle error state.
* Handle empty state.
* Use accessible labels.
* Use clear button text.
* Avoid complex expressions.
* Avoid business logic.

Avoid:

```html
<div *ngIf="users && users.length > 0 && !loading && !error && selectedStatus === 'ACTIVE' && hasPermission()">
```

Prefer computed state or helper properties in the component:

```html
@if (showActiveUsers()) {
  <app-user-list [users]="activeUsers()" />
}
```

Do not call expensive methods repeatedly from templates.

---

## Control Flow

Use the control flow style already used in the project.

If the project uses modern Angular control flow, prefer:

```html
@if (isLoading()) {
  <app-loading />
} @else if (error()) {
  <app-error-state [message]="error()" />
} @else if (items().length === 0) {
  <app-empty-state />
} @else {
  <app-item-list [items]="items()" />
}
```

If the project uses `*ngIf` / `*ngFor`, follow the existing style unless the task includes modernization.

Do not mix styles randomly in the same feature.

---

## Inputs and Outputs

Use typed inputs and outputs.

Prefer clear input names:

```typescript
@Input({ required: true }) customer!: CustomerResponse;
@Output() selected = new EventEmitter<number>();
```

If the project uses signal inputs, follow the existing project pattern.

Do not introduce signal inputs into a feature that consistently uses decorator inputs unless modernization is requested.

---

## Dependency Injection

Use Angular dependency injection consistently.

Modern Angular supports `inject()`.

Recommended when consistent with the project:

```typescript
private readonly customerService = inject(CustomerService);
private readonly router = inject(Router);
```

Constructor injection is also acceptable if the project uses it consistently.

Do not mix dependency injection styles in the same file without reason.

Services should be injectable:

```typescript
@Injectable({ providedIn: 'root' })
export class CustomerService {}
```

Use feature-level providers only when there is a clear lifecycle or isolation reason.

---

## Services

Services should encapsulate:

* HTTP calls.
* Shared state.
* Data transformations.
* Reusable frontend logic.
* Integration with browser APIs when needed.

Services should not:

* Contain component-specific rendering logic.
* Know template details.
* Be dumping grounds for unrelated methods.
* Return untyped API responses.

Example:

```typescript
@Injectable({ providedIn: 'root' })
export class CustomerService {
  private readonly http = inject(HttpClient);
  private readonly apiUrl = environment.apiUrl;

  getCustomers(): Observable<CustomerResponse[]> {
    return this.http.get<CustomerResponse[]>(`${this.apiUrl}/customers`);
  }
}
```

---

## HTTP Client

Use Angular `HttpClient` through services.

Rules:

* Do not call `HttpClient` directly from components unless the project explicitly does that.
* Keep backend URLs centralized.
* Use `environment` or config.
* Type every request and response.
* Handle query params clearly.
* Avoid hardcoded base URLs.
* Avoid duplicated endpoints.

Example with params:

```typescript
getCustomers(filter: CustomerFilter): Observable<CustomerResponse[]> {
  const params = new HttpParams()
    .set('query', filter.query)
    .set('active', filter.active);

  return this.http.get<CustomerResponse[]>(`${this.apiUrl}/customers`, { params });
}
```

---

## API Contract Rules

Before consuming a backend endpoint:

1. Inspect backend controller.
2. Inspect backend request/response DTOs.
3. Confirm method.
4. Confirm path.
5. Confirm query params.
6. Confirm request body.
7. Confirm response body.
8. Confirm error behavior.
9. Confirm authentication requirements.
10. Create or update TypeScript interfaces.

Do not guess contracts if backend code exists.

---

## Interceptors

Use interceptors for cross-cutting HTTP behavior:

* Auth headers.
* Request IDs.
* Common headers.
* Global error handling.
* Retry behavior if project uses it.
* Loading indicators if project has a global pattern.

Prefer functional interceptors if the project uses modern Angular patterns.

Example:

```typescript
export const authInterceptor: HttpInterceptorFn = (request, next) => {
  const token = inject(AuthService).token();

  if (!token) {
    return next(request);
  }

  const authRequest = request.clone({
    setHeaders: {
      Authorization: `Bearer ${token}`,
    },
  });

  return next(authRequest);
};
```

Rules:

* Do not duplicate auth header logic in services.
* Do not log tokens.
* Do not swallow errors silently.
* Keep interceptors focused.

---

## Guards

Use guards for:

* Authentication.
* Authorization.
* Role/permission checks.
* Preventing access to routes.
* Unsaved changes.

Remember:

```text
Frontend guards improve UX.
Backend authorization enforces security.
```

Do not rely only on guards for security.

Example:

```typescript
export const authGuard: CanActivateFn = () => {
  const authService = inject(AuthService);
  const router = inject(Router);

  if (authService.isAuthenticated()) {
    return true;
  }

  return router.createUrlTree(['/login']);
};
```

---

## Routing

Keep routes organized by feature.

Example:

```typescript
export const customerRoutes: Routes = [
  {
    path: '',
    loadComponent: () =>
      import('./pages/customer-list-page/customer-list-page.component')
        .then(m => m.CustomerListPageComponent),
  },
];
```

Rules:

* Use lazy loading where the existing project does.
* Do not duplicate route paths.
* Do not rename existing routes without checking navigation.
* Protect routes with guards when needed.
* Keep route definitions readable.
* Avoid route files with unrelated features.

---

## Forms

Use the form approach already present in the project.

For non-trivial forms, prefer reactive forms unless the project has moved to signal forms.

Reactive form example:

```typescript
readonly form = this.formBuilder.nonNullable.group({
  name: ['', [Validators.required]],
  email: ['', [Validators.required, Validators.email]],
});
```

Submit example:

```typescript
submit(): void {
  if (this.form.invalid) {
    this.form.markAllAsTouched();
    return;
  }

  const request: CreateCustomerRequest = this.form.getRawValue();
  this.customerService.createCustomer(request).subscribe({
    next: () => this.router.navigate(['/customers']),
    error: error => this.handleSubmitError(error),
  });
}
```

Rules:

* Validate required fields.
* Disable submit while saving.
* Mark invalid controls when submitting.
* Show clear validation messages.
* Handle backend validation errors.
* Keep form request typed.
* Do not submit invalid forms.

---

## Signal Forms

Angular includes Signal Forms as an experimental/modern direction in current docs.

Use signal forms only if:

* The project already uses them.
* The user explicitly asks for them.
* The team accepts the pattern.
* Tests and conventions are clear.

Do not migrate existing reactive forms to signal forms without request.

---

## Signals

Use signals for local reactive state when project conventions support them.

Good use cases:

* Loading state.
* Error state.
* Selected item.
* Local UI state.
* Derived/computed UI state.
* Simple view model state.

Example:

```typescript
readonly isLoading = signal(false);
readonly error = signal<string | null>(null);
readonly customers = signal<CustomerResponse[]>([]);

readonly hasCustomers = computed(() => this.customers().length > 0);
```

Rules:

* Keep signals local and clear.
* Use `computed` for derived state.
* Avoid duplicating the same state in multiple places.
* Do not mix signals and observables carelessly.
* Keep async flows understandable.

If the project uses RxJS heavily, follow that pattern instead of forcing signals.

---

## Observables and RxJS

Use Observables where Angular and HttpClient naturally use them.

Rules:

* Keep streams readable.
* Avoid nested subscriptions.
* Use operators when they clarify logic.
* Handle errors.
* Avoid memory leaks.
* Use `async` pipe or project conventions when applicable.

Avoid:

```typescript
this.service.getData().subscribe(data => {
  this.otherService.getOther(data.id).subscribe(other => {
    // nested subscription
  });
});
```

Prefer composed streams or service-level orchestration when appropriate.

---

## State Management

Use the existing project state strategy.

If no state library exists:

* Use component state for local state.
* Use services for shared state.
* Avoid introducing global state libraries without need.

Do not add NgRx, Akita, Zustand-like libraries, or custom global stores unless explicitly required and approved by `architecture-agent`.

---

## Styling

Use the existing styling system.

Before writing styles, inspect:

* `styles.scss`
* global variables
* SCSS variables
* design tokens
* shared component styles
* theme files
* existing feature styles

Rules:

* Reuse tokens.
* Avoid hardcoded colors when tokens exist.
* Avoid global selectors unless intentional.
* Avoid `!important` unless unavoidable.
* Keep component styles scoped.
* Preserve responsive behavior.
* Do not introduce new CSS frameworks without approval.
* Do not create duplicate visual patterns.

---

## Figma Implementation

When implementing from Figma:

1. Use `Figma Dev MCP`.
2. Identify the exact target.
3. Extract layout.
4. Extract spacing.
5. Extract typography.
6. Extract colors.
7. Extract states.
8. Extract interactions.
9. Identify reusable components.
10. Identify tokens/styles.
11. Implement only the requested scope.
12. Document differences.

Mapping:

| Figma          | Angular                          |
| -------------- | -------------------------------- |
| Page/frame     | Page component                   |
| Component      | Shared or feature component      |
| Variant        | Input/state/class                |
| Auto layout    | Flex/Grid                        |
| Design token   | CSS/SCSS variable                |
| Prototype link | Router navigation                |
| Form state     | Reactive form or project pattern |
| Error state    | Validation/error UI              |

Do not invent UI beyond the Figma target.

---

## Accessibility

Every new or modified UI should check:

* Inputs have labels.
* Buttons have accessible text.
* Icon-only buttons have `aria-label`.
* Images have meaningful `alt` or are decorative.
* Focus is visible.
* Keyboard navigation works.
* Color is not the only status indicator.
* Error messages are connected to fields.
* Headings are hierarchical.
* Interactive elements use correct semantics.

Accessibility is not optional polish.

---

## Loading, Error, and Empty States

Any data-driven screen should handle:

* Loading state.
* Error state.
* Empty state.
* Success/content state.

Example:

```html
@if (isLoading()) {
  <app-loading-state />
} @else if (error()) {
  <app-error-state [message]="error()" />
} @else if (items().length === 0) {
  <app-empty-state message="No results found." />
} @else {
  <app-results-list [items]="items()" />
}
```

Do not leave users staring at blank screens after API failures.

---

## Security

Frontend security rules:

* Do not store secrets in frontend code.
* Do not log tokens.
* Do not log sensitive data.
* Do not trust frontend validation as final validation.
* Do not render unsafe HTML unless sanitized and justified.
* Do not expose internal backend errors to users.
* Use guards for UX-level route protection.
* Rely on backend for real authorization.
* Keep environment files free of secrets.

---

## Testing

Frontend tests should cover meaningful behavior.

Use the testing setup already configured in the project.

Possible tools:

* Angular TestBed.
* Jasmine/Karma.
* Jest.
* Vitest.
* Testing Library.
* HttpTestingController.

Do not assume the tool. Inspect existing tests and `package.json`.

### Component Tests

Test:

* Rendered important content.
* Inputs.
* Outputs.
* User interactions.
* Loading state.
* Error state.
* Empty state.
* Form validation.
* Disabled states.
* Navigation triggers when applicable.

Avoid tests that only assert:

```typescript
expect(component).toBeTruthy();
```

unless the component truly has no behavior.

### Service Tests

Test:

* HTTP method.
* URL.
* Query params.
* Request body.
* Response mapping.
* Error handling.

HTTP testing should use the project’s existing HTTP testing setup.

---

## Build and Test Commands

Use scripts from `package.json`.

Common commands:

```bash
cd frontend
npm run test
npm test
npm run lint
npm run build
```

Do not claim tests passed unless they were actually run.

If a command does not exist, report that clearly and use the available project command.

---

## Performance

Check for:

* Duplicate HTTP calls.
* Heavy methods called from templates.
* Large eagerly loaded features.
* Unnecessary subscriptions.
* Missing cleanup where needed.
* Unnecessary global state.
* Large assets.
* Repeated transformations on every render.

Do not over-optimize without evidence.

Start with clear code and fix real bottlenecks.

---

## Internationalization and Text

Do not hardcode user-facing text if the project uses i18n or a centralized copy system.

If no i18n exists, keep text consistent with the existing project.

When implementing from Figma, preserve Figma copy unless the user asks to change it.

---

## Assets and Icons

Before adding assets:

* Check existing `assets/`.
* Check existing icon system.
* Check shared icon components.
* Avoid duplicate SVGs.
* Optimize large images.
* Use meaningful `alt` text when needed.
* Do not export unnecessary Figma assets.

---

## Common Anti-Patterns

Avoid:

* Huge components.
* Business logic in templates.
* Direct backend calls from components when services are used.
* Untyped API responses.
* `any`.
* Hardcoded backend URLs.
* Duplicate models.
* Duplicate shared components.
* Ignoring loading/error/empty states.
* Ignoring accessibility.
* Guessing backend contracts.
* Guessing Figma styles.
* Adding a state library without need.
* Adding a CSS framework without approval.
* Changing routes without checking navigation.
* Weak tests that only check component creation.
* Showing raw technical errors to users.

---

## Code Review Checklist

Before finishing Angular work, check:

* Did you inspect existing patterns?
* Is the component focused?
* Are services used for HTTP?
* Are requests and responses typed?
* Is `any` avoided?
* Are routes correct?
* Are forms validated?
* Are loading/error/empty states handled?
* Is the UI accessible?
* Does it match Figma if applicable?
* Are styles consistent with the project?
* Are tests added or updated?
* Does the build still pass?
* Does the backend contract remain compatible?
* Are there no secrets or sensitive logs?

---

## Output Expectations

When completing an Angular task, summarize:

```text
Summary
- What Angular/frontend behavior changed.

Files Changed
- frontend/...: purpose.

Figma Notes
- Target used and differences, if applicable.

API Contract
- None, or method/path/request/response impact.

Validation
- Tests/build commands run.
- If not run, explain why.

Suggested Commit
- feat(frontend): ...
```

---

## Final Rule

Act like a senior Angular engineer.

Use modern Angular only when it helps the project.
Do not force patterns just because Angular supports them.
The goal is maintainable, typed, accessible, Figma-aligned frontend code that works correctly with the Spring Boot backend.
