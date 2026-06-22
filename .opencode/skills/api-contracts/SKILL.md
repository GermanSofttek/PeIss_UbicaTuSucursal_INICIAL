# API Contracts Skill

## Purpose

Use this skill when creating, reviewing, modifying, or testing API contracts between the Spring Boot backend and the Angular frontend.

This project uses:

* Java 21.
* Spring Boot backend.
* Angular 21 frontend.
* TypeScript frontend models.
* Maven backend build.
* JUnit 5 backend tests.
* Angular frontend tests.
* Figma-driven UI where screens consume backend data.

This skill defines how API contracts should be designed, documented, implemented, tested, and protected from accidental breaking changes.

An API contract is not only an endpoint path.
It includes method, URL, request body, query params, path params, response body, status codes, error format, pagination, validation, authentication, and frontend expectations.

---

## When to Use This Skill

Invoke this skill before:

* Creating a new backend endpoint.
* Modifying an existing backend endpoint.
* Changing request DTOs.
* Changing response DTOs.
* Changing validation rules.
* Changing HTTP status codes.
* Changing error response format.
* Changing pagination/filter/sort behavior.
* Consuming a backend endpoint from Angular.
* Creating TypeScript API models.
* Updating Angular services.
* Writing controller tests.
* Writing HTTP service tests.
* Reviewing frontend/backend compatibility.
* Preparing PRs with API changes.
* Writing API documentation.

---

## Related Skills

Use with:

| Task                        | Additional Skills          |
| --------------------------- | -------------------------- |
| Backend endpoint            | `spring-boot`, `java-21`   |
| Frontend API consumption    | `angular-21`, `typescript` |
| Backend contract tests      | `junit-5`                  |
| Frontend HTTP tests         | `angular-testing`          |
| Bug fix or regression       | `tdd`                      |
| Security-sensitive endpoint | `security`                 |
| Architecture change         | `architecture`             |
| Documentation               | `docs`                     |
| Release impact              | `git-release`              |

---

## Core Principles

### 1. Backend DTOs and Frontend Types Must Match

If the backend returns:

```java
public record CustomerResponse(
    Long id,
    String name,
    String email,
    boolean active
) {}
```

The frontend type must match:

```typescript
export interface CustomerResponse {
  id: number;
  name: string;
  email: string;
  active: boolean;
}
```

Do not silently rename fields on the frontend unless there is an explicit mapping layer.

---

### 2. Contracts Must Be Explicit

Every endpoint should clearly define:

```text
Method:
Path:
Path params:
Query params:
Request body:
Response body:
Success status:
Error statuses:
Validation rules:
Auth requirements:
Pagination/filter/sort:
Frontend consumers:
```

If any of these are unclear, the contract is incomplete.

---

### 3. Contract Changes Can Break the App

Changing a backend DTO can break:

* Angular services.
* TypeScript interfaces.
* Components.
* Forms.
* Tests.
* Figma-driven screens.
* Existing users of the endpoint.

Before changing a contract, inspect both backend and frontend usage.

---

### 4. Do Not Guess Contracts

If backend code exists, inspect it.

If frontend code exists, inspect it.

If documentation exists, inspect it.

Do not invent request/response shapes because they “seem right.”

---

## API Contract Definition Template

Use this template when creating or reviewing an endpoint:

````md
## API Contract: <Feature / Endpoint Name>

### Endpoint

- Method:
- Path:
- Auth:
- Consumed by:

### Path Params

| Name | Type | Required | Description |
|---|---|---|---|

### Query Params

| Name | Type | Required | Default | Description |
|---|---|---|---|---|

### Request Body

```json
{}
````

### Response Body

```json
{}
```

### Success Status Codes

| Status | Meaning |
| ------ | ------- |

### Error Status Codes

| Status | Code | Meaning |
| ------ | ---- | ------- |

### Validation Rules

| Field | Rule | Error |
| ----- | ---- | ----- |

### Frontend Notes

* TypeScript request model:
* TypeScript response model:
* Angular service method:
* Components/pages affected:

### Backend Notes

* Controller:
* Request DTO:
* Response DTO:
* Service:
* Tests:

````

---

## REST Endpoint Rules

### Resource Naming

Use nouns for resources.

Good:

```text
GET /api/customers
GET /api/customers/{id}
POST /api/customers
PUT /api/customers/{id}
DELETE /api/customers/{id}
````

Avoid:

```text
GET /api/getCustomers
POST /api/createCustomer
POST /api/deleteCustomer
```

Use action endpoints only for real domain actions:

```text
POST /api/orders/{id}/cancel
POST /api/users/{id}/activate
POST /api/password/reset
```

---

## HTTP Method Rules

| Operation             | Method   |
| --------------------- | -------- |
| Create resource       | `POST`   |
| Get collection        | `GET`    |
| Get single resource   | `GET`    |
| Replace full resource | `PUT`    |
| Partial update        | `PATCH`  |
| Delete resource       | `DELETE` |
| Domain action         | `POST`   |

Do not use `GET` for actions that modify data.

---

## HTTP Status Code Rules

| Case                           | Status                      |
| ------------------------------ | --------------------------- |
| Successful read                | `200 OK`                    |
| Successful creation            | `201 Created`               |
| Successful update with body    | `200 OK`                    |
| Successful update without body | `204 No Content`            |
| Successful delete              | `204 No Content`            |
| Invalid request/validation     | `400 Bad Request`           |
| Unauthenticated                | `401 Unauthorized`          |
| Authenticated but not allowed  | `403 Forbidden`             |
| Resource not found             | `404 Not Found`             |
| Conflict/business duplication  | `409 Conflict`              |
| Unexpected server error        | `500 Internal Server Error` |

Be consistent across endpoints.

---

## Request DTO Rules

Use request DTOs for request bodies.

Backend example:

```java
public record CreateCustomerRequest(
    @NotBlank String name,
    @Email @NotBlank String email
) {}
```

Frontend example:

```typescript
export interface CreateCustomerRequest {
  name: string;
  email: string;
}
```

Rules:

* Do not accept raw `Map<String, Object>` as normal contract.
* Do not expose entity classes as request bodies.
* Use validation annotations in backend DTOs.
* Keep fields intentionally named.
* Align required/optional fields with frontend form rules.
* Document default values.

---

## Response DTO Rules

Use response DTOs for API responses.

Backend example:

```java
public record CustomerResponse(
    Long id,
    String name,
    String email,
    boolean active
) {}
```

Frontend example:

```typescript
export interface CustomerResponse {
  id: number;
  name: string;
  email: string;
  active: boolean;
}
```

Rules:

* Do not expose JPA entities directly.
* Do not include sensitive fields.
* Do not return internal-only fields.
* Keep response field names stable.
* Add fields carefully.
* Removing or renaming fields is breaking.
* Changing type is breaking.

---

## Field Naming Rules

Use consistent naming.

Recommended JSON style:

```text
camelCase
```

Good:

```json
{
  "customerId": 1,
  "firstName": "Luis",
  "createdAt": "2026-06-20T12:00:00Z"
}
```

Avoid mixing:

```json
{
  "customer_id": 1,
  "firstName": "Luis",
  "CreatedAt": "..."
}
```

Unless the existing project uses another convention, keep JSON camelCase.

---

## Type Mapping Between Java and TypeScript

| Java                              | TypeScript                    | Notes                             |                            |
| --------------------------------- | ----------------------------- | --------------------------------- | -------------------------- |
| `String`                          | `string`                      | Text                              |                            |
| `Long` / `Integer` / `BigInteger` | `number`                      | Watch very large IDs              |                            |
| `BigDecimal`                      | `number` or `string`          | Use `string` if precision matters |                            |
| `Boolean` / `boolean`             | `boolean`                     | Boolean                           |                            |
| `Instant`                         | `string`                      | ISO date-time                     |                            |
| `LocalDate`                       | `string`                      | ISO date                          |                            |
| `List<T>`                         | `T[]`                         | Array                             |                            |
| `Map<String, T>`                  | `Record<string, T>`           | Object map                        |                            |
| `Enum`                            | literal union or const object | Keep values aligned               |                            |
| nullable field                    | `T                            | null`                             | If backend can return null |
| optional field                    | `field?: T`                   | If field may be omitted           |                            |

Be careful with money and high-precision values.
If backend uses `BigDecimal` for money, consider TypeScript `string` to avoid precision loss unless the project standard is different.

---

## Required vs Optional vs Nullable

These are different:

### Required

Backend always sends it.

```typescript
name: string;
```

### Optional

Backend may omit the property.

```typescript
name?: string;
```

### Nullable

Backend sends property, but value may be null.

```typescript
name: string | null;
```

### Optional and Nullable

Backend may omit it or send null.

```typescript
name?: string | null;
```

Use the exact shape the backend contract supports.

Do not make everything optional just to avoid TypeScript errors.

---

## Date and Time Contracts

Use ISO strings for API dates.

Backend examples:

```java
Instant createdAt;
LocalDate birthDate;
```

Frontend:

```typescript
createdAt: string;
birthDate: string;
```

Rules:

* Document date format.
* Document timezone behavior.
* Use `Instant` for absolute timestamps.
* Use `LocalDate` for date-only values.
* Avoid ambiguous frontend parsing.
* Do not rely on browser locale for contract behavior.

Example JSON:

```json
{
  "createdAt": "2026-06-20T18:30:00Z",
  "effectiveDate": "2026-06-20"
}
```

---

## Enum and Status Contracts

Backend enum:

```java
public enum CustomerStatus {
    ACTIVE,
    INACTIVE,
    SUSPENDED
}
```

Frontend type:

```typescript
export type CustomerStatus = 'ACTIVE' | 'INACTIVE' | 'SUSPENDED';
```

or if API returns lowercase:

```typescript
export type CustomerStatus = 'active' | 'inactive' | 'suspended';
```

Rules:

* Confirm exact serialized values.
* Do not guess casing.
* Do not use free-form `string` when values are known.
* Update frontend switch statements when enum values change.
* Add exhaustive checks for important unions.

---

## Pagination Contracts

Use a stable pagination shape.

Example endpoint:

```text
GET /api/customers?page=0&size=20&sort=name,asc
```

Recommended frontend request:

```typescript
export interface PageRequest {
  page: number;
  size: number;
  sort?: string;
}
```

Recommended response:

```typescript
export interface PageResponse<T> {
  content: T[];
  page: number;
  size: number;
  totalElements: number;
  totalPages: number;
}
```

Backend equivalent:

```java
public record PageResponse<T>(
    List<T> content,
    int page,
    int size,
    long totalElements,
    int totalPages
) {}
```

Rules:

* Define whether page is zero-based or one-based.
* Define max page size if applicable.
* Define default sort.
* Define allowed sort fields.
* Test query params on frontend.
* Test response shape on backend.

---

## Filtering Contracts

For filters, define:

```text
Filter name:
Type:
Required:
Allowed values:
Default:
Backend behavior:
Frontend control:
```

Example:

```text
GET /api/customers?query=luis&active=true&page=0&size=20
```

Frontend request:

```typescript
export interface CustomerSearchRequest {
  query?: string;
  active?: boolean;
  page: number;
  size: number;
}
```

Rules:

* Empty string behavior must be clear.
* Null/undefined behavior must be clear.
* Case sensitivity must be clear if relevant.
* Date range behavior must be clear.
* Backend should validate invalid filter combinations.

---

## Sorting Contracts

Define sorting clearly.

Example:

```text
sort=name,asc
sort=createdAt,desc
```

Document:

* Allowed fields.
* Direction values.
* Default sort.
* Multiple sort support.
* Invalid sort behavior.

Do not allow arbitrary unvalidated sort fields if they map to database fields.

---

## Error Contract

Use a predictable error response.

Recommended shape:

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request",
  "fieldErrors": [
    {
      "field": "email",
      "message": "Invalid email"
    }
  ]
}
```

Backend DTO:

```java
public record ApiErrorResponse(
    String code,
    String message,
    List<FieldErrorResponse> fieldErrors
) {}
```

Frontend type:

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

Rules:

* Do not expose stack traces.
* Do not expose internal class names.
* Do not expose SQL details.
* Do not expose sensitive data.
* Keep error codes stable.
* Use frontend-friendly field names.

---

## Validation Contract

Validation must be aligned between frontend and backend.

Backend:

```java
public record CreateCustomerRequest(
    @NotBlank String name,
    @Email @NotBlank String email
) {}
```

Frontend form:

```typescript
readonly form = this.formBuilder.nonNullable.group({
  name: ['', [Validators.required]],
  email: ['', [Validators.required, Validators.email]],
});
```

Rules:

* Frontend validation improves UX.
* Backend validation protects data.
* Backend is authoritative.
* Backend field errors should map to frontend form controls.
* Validation messages should be safe and understandable.
* Do not rely only on Angular validation.

---

## Authentication and Authorization Contract

Define auth requirements per endpoint.

Document:

```text
Requires authentication:
Required roles/permissions:
Ownership rules:
Token/header required:
401 behavior:
403 behavior:
Frontend guard:
Backend enforcement:
```

Rules:

* Frontend guards are not security.
* Backend must enforce authorization.
* Do not return sensitive data based only on frontend checks.
* Do not expose whether protected resources exist if that leaks data.
* Do not log authorization tokens.

---

## CORS and Headers

If frontend and backend are separate origins, contract may include headers.

Document required headers:

```text
Authorization
Content-Type
Accept
X-Request-Id
```

Rules:

* Do not invent custom headers unless needed.
* Keep CORS configuration environment-safe.
* Do not expose sensitive headers unnecessarily.
* Interceptors should handle repeated headers like auth.

---

## File Upload Contracts

For file upload endpoints, define:

```text
Content-Type:
Field names:
Max size:
Allowed extensions:
Allowed MIME types:
Response shape:
Error shape:
Security scanning:
```

Example:

```text
POST /api/documents
Content-Type: multipart/form-data
Field: file
```

Rules:

* Validate file type and size on backend.
* Do not trust frontend file validation.
* Do not expose internal storage paths.
* Return safe metadata only.

---

## File Download Contracts

For downloads, define:

```text
Endpoint:
Method:
Auth:
Content-Type:
Content-Disposition:
Filename behavior:
Error response:
```

Rules:

* Validate access.
* Avoid path traversal.
* Do not expose local file system paths.
* Handle missing file consistently.

---

## Versioning and Breaking Changes

Breaking changes include:

* Removing a field.
* Renaming a field.
* Changing field type.
* Changing enum values.
* Changing endpoint path.
* Changing HTTP method.
* Changing success status code in a way frontend depends on.
* Changing error shape.
* Changing pagination shape.
* Tightening validation without frontend update.
* Changing auth requirements.

Non-breaking changes may include:

* Adding optional response field.
* Adding new endpoint.
* Adding new enum only if frontend handles unknown values.
* Adding optional filter with default behavior.

When breaking changes are required, coordinate frontend and backend changes in the same work item.

---

## Backend Implementation Checklist

When implementing an endpoint in Spring Boot:

* Controller path is clear.
* HTTP method is correct.
* Request DTO exists if body is needed.
* Response DTO exists.
* Validation annotations are applied.
* Service contains business logic.
* Repository only handles persistence.
* Mapper converts entity/domain to DTO.
* Exceptions are centralized.
* Status codes are correct.
* Error response is consistent.
* Security is enforced if needed.
* Controller tests protect contract.
* Documentation is updated if needed.

---

## Frontend Implementation Checklist

When consuming an endpoint in Angular:

* TypeScript request interface exists.
* TypeScript response interface exists.
* Error interface exists if handled.
* Angular service method is typed.
* Path and method match backend.
* Query params match backend.
* Request body matches backend.
* Response mapping is correct.
* Components handle loading/error/empty states.
* Forms match validation rules.
* HTTP tests protect method/path/body/params.
* Backend errors are normalized for UI.

---

## Backend Controller Test Expectations

Controller tests should verify:

* Method.
* Path.
* Request body.
* Query params.
* Status code.
* Response fields.
* Validation errors.
* Error response shape.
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
    .andExpect(jsonPath("$.id").value(1))
    .andExpect(jsonPath("$.name").value("Luis"))
    .andExpect(jsonPath("$.email").value("luis@example.com"));
```

---

## Frontend HTTP Test Expectations

Angular service tests should verify:

* HTTP method.
* URL.
* Query params.
* Request body.
* Response typing.
* Error handling.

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

---

## Contract Review Workflow

Use this workflow for any API change:

```text
1. Identify backend endpoint.
2. Identify frontend consumers.
3. Read controller method.
4. Read request DTO.
5. Read response DTO.
6. Read validation annotations.
7. Read exception handler/error shape.
8. Read Angular service method.
9. Read TypeScript models.
10. Read components/forms using the service.
11. Compare field names and types.
12. Compare status/error behavior.
13. Update both sides if needed.
14. Update tests.
15. Document contract changes.
```

---

## Contract Diff Checklist

When a contract changes, list:

```text
Endpoint:
Change type:
- Path:
- Method:
- Request:
- Response:
- Error:
- Validation:
- Auth:
- Pagination:
- Frontend consumers:
- Tests updated:
- Breaking change: Yes/No
```

---

## Documentation Expectations

Document API contracts when:

* Endpoint is new.
* Endpoint changes.
* Contract is consumed by Angular.
* Error format changes.
* Validation rules change.
* Pagination/filter/sort is added.
* Auth requirements change.
* The endpoint is used by multiple screens.

Documentation may live in:

```text
.opencode/specs/
backend docs
README
OpenAPI/Swagger if project uses it
PR description
```

Follow the project’s documentation pattern.

---

## OpenAPI / Swagger

If the project uses OpenAPI/Swagger:

* Keep annotations accurate.
* Keep schemas aligned with DTOs.
* Document status codes.
* Document validation.
* Document auth.
* Do not let generated docs drift from implementation.

Do not add OpenAPI dependencies unless the project requires it and Maven impact is reviewed.

---

## Security Review

For every API contract, check:

* Does the endpoint require authentication?
* Does it require role/permission?
* Does it enforce ownership?
* Are sensitive fields excluded?
* Are error messages safe?
* Are tokens never returned accidentally?
* Are internal IDs safe to expose?
* Are file paths hidden?
* Are logs safe?
* Are filters validated?

Coordinate with `security` skill for sensitive endpoints.

---

## Figma/Data Contract Alignment

If a Figma screen requires data, map Figma fields to API fields.

Example:

```text
Figma field: Branch name
API field: name

Figma field: Distance
API field: distanceKm

Figma field: Address
API field: address.fullAddress
```

If API does not provide required Figma data, document the gap.

Do not fake real backend fields without marking them as mock/placeholder.

---

## Common Anti-Patterns

Avoid:

* Backend DTO changed without frontend model update.
* Frontend interface changed without backend check.
* Raw `Map<String, Object>` contracts.
* Returning entities directly.
* Using `any` for API responses.
* Free-form string statuses.
* Inconsistent error formats.
* Inconsistent pagination formats.
* Unclear null/optional behavior.
* Guessing endpoint paths.
* Guessing enum casing.
* Ignoring validation mismatch.
* Relying only on frontend validation.
* Relying only on frontend guards.
* Showing raw backend errors to users.
* Changing contracts without tests.
* Breaking existing consumers silently.

---

## Output Expectations

When completing API contract work, summarize:

```text
Summary
- What API contract changed or was reviewed.

Endpoint
- Method:
- Path:

Backend
- Controller:
- Request DTO:
- Response DTO:
- Status codes:
- Error behavior:

Frontend
- Service:
- Request type:
- Response type:
- Components/forms affected:

Breaking Change
- Yes/No.
- Reason:

Validation
- Backend tests:
- Frontend tests:
- Build commands:
- If not run, explain why.

Risk
- Low/Medium/High and why.

Suggested Commit
- feat(api): add customer search contract
```

---

## Final Rule

Act like a senior full-stack API contract reviewer.

A working backend endpoint is not enough.
A working Angular service is not enough.
The contract is correct only when both sides agree, validation and errors are predictable, and tests protect the behavior from accidental breakage.
