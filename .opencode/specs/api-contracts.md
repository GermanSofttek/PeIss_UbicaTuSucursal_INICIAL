# API Contracts Specification

## Purpose

This document defines the project-wide API contract standards for this repository.

It applies to:

* Spring Boot controllers in `backend/`.
* Java request and response DTOs.
* Angular services in `frontend/`.
* TypeScript request and response models.
* Error responses.
* Pagination, filtering, and sorting.
* Validation rules.
* Authentication and authorization requirements.
* Tests that protect frontend/backend compatibility.

This file is a project specification.
It defines how API contracts must be designed and maintained.

For tactical API contract work, use:

```text id="edtf8c"
.opencode/skills/api-contracts/SKILL.md
```

---

## API Contract Definition

An API contract is the agreement between backend and frontend.

It includes:

```text id="vct8ua"
HTTP method
Endpoint path
Path parameters
Query parameters
Request body
Response body
Success status codes
Error status codes
Error response format
Validation rules
Authentication requirements
Authorization rules
Pagination behavior
Filtering behavior
Sorting behavior
Frontend consumers
Backend implementation
Tests
```

An endpoint is not complete until both backend and frontend agree on the contract.

---

## Core Principles

### 1. Contracts Must Be Explicit

Do not rely on guessing.

Every meaningful endpoint should have a clear contract.

At minimum, identify:

```text id="56ydon"
Method:
Path:
Request:
Response:
Success status:
Error status:
Validation:
Auth:
Frontend service:
Backend controller:
```

If any part is unclear, inspect the code before implementing.

---

### 2. Backend DTOs and Frontend Types Must Match

Backend response:

```java id="hfav9p"
public record CustomerResponse(
    Long id,
    String name,
    String email,
    boolean active
) {}
```

Frontend model:

```typescript id="azm5ol"
export interface CustomerResponse {
  id: number;
  name: string;
  email: string;
  active: boolean;
}
```

Field names, field types, nullability, and enum values must align.

---

### 3. Do Not Expose Entities

Backend REST APIs should not expose JPA entities directly.

Use DTOs.

Bad:

```java id="ipf4bg"
@GetMapping("/{id}")
public Customer getCustomer(@PathVariable Long id) {
    return customerService.findEntity(id);
}
```

Good:

```java id="kzn7vc"
@GetMapping("/{id}")
public CustomerResponse getCustomer(@PathVariable Long id) {
    return customerService.findById(id);
}
```

Entities are persistence details.
DTOs are API contracts.

---

### 4. TypeScript Must Not Use `any` for API Data

Bad:

```typescript id="a8zalx"
getCustomer(id: number): Observable<any> {
  return this.http.get(`/api/customers/${id}`);
}
```

Good:

```typescript id="ggqcs4"
getCustomer(id: number): Observable<CustomerResponse> {
  return this.http.get<CustomerResponse>(`/api/customers/${id}`);
}
```

Every consumed endpoint should have typed request and response models.

---

### 5. Breaking Changes Must Be Intentional

Breaking changes include:

```text id="kmun4e"
Removing a field
Renaming a field
Changing field type
Changing enum values
Changing endpoint path
Changing HTTP method
Changing error shape
Changing pagination shape
Changing validation rules
Changing auth requirements
```

Do not introduce breaking changes silently.

When unavoidable, update:

```text id="jvjtg8"
Backend DTOs
Backend tests
Frontend TypeScript models
Frontend services
Frontend tests
Components/forms consuming the contract
Documentation
Release notes if needed
```

---

## REST Endpoint Standards

### Resource Naming

Use nouns for resources.

Good:

```text id="zurr3d"
GET /api/customers
GET /api/customers/{id}
POST /api/customers
PUT /api/customers/{id}
PATCH /api/customers/{id}
DELETE /api/customers/{id}
```

Avoid verb-based endpoints:

```text id="g2n41y"
GET /api/getCustomers
POST /api/createCustomer
POST /api/updateCustomer
POST /api/deleteCustomer
```

Use action endpoints only when the operation is a real domain action.

Acceptable:

```text id="phht71"
POST /api/orders/{id}/cancel
POST /api/users/{id}/activate
POST /api/password/reset
```

---

## HTTP Method Standards

| Operation           | Method   |
| ------------------- | -------- |
| Get collection      | `GET`    |
| Get single resource | `GET`    |
| Create resource     | `POST`   |
| Replace resource    | `PUT`    |
| Partial update      | `PATCH`  |
| Delete resource     | `DELETE` |
| Domain action       | `POST`   |

Rules:

* `GET` must not modify state.
* `POST` may create resources or execute domain actions.
* `PUT` should represent full replacement.
* `PATCH` should represent partial update.
* `DELETE` should delete or deactivate according to documented behavior.

---

## HTTP Status Code Standards

| Case                                 | Status                       |
| ------------------------------------ | ---------------------------- |
| Successful read                      | `200 OK`                     |
| Successful creation                  | `201 Created`                |
| Successful update with body          | `200 OK`                     |
| Successful update without body       | `204 No Content`             |
| Successful delete without body       | `204 No Content`             |
| Validation error                     | `400 Bad Request`            |
| Unauthenticated                      | `401 Unauthorized`           |
| Authenticated but forbidden          | `403 Forbidden`              |
| Resource not found                   | `404 Not Found`              |
| Conflict or duplicate business state | `409 Conflict`               |
| Unsupported media type               | `415 Unsupported Media Type` |
| Unexpected server error              | `500 Internal Server Error`  |

Use status codes consistently.

Do not return `200 OK` for validation errors or failed operations.

---

## Request DTO Standards

Use request DTOs for request bodies.

Example:

```java id="ozd2jj"
public record CreateCustomerRequest(
    @NotBlank String name,
    @Email @NotBlank String email
) {}
```

Frontend equivalent:

```typescript id="x2mbuc"
export interface CreateCustomerRequest {
  name: string;
  email: string;
}
```

Rules:

* Request DTOs should model what the client is allowed to send.
* Do not reuse entities as request bodies.
* Do not accept raw maps for normal API contracts.
* Apply validation annotations.
* Keep names clear.
* Keep required/optional behavior documented.

---

## Response DTO Standards

Use response DTOs for outgoing data.

Example:

```java id="hky3cl"
public record CustomerResponse(
    Long id,
    String name,
    String email,
    boolean active
) {}
```

Frontend equivalent:

```typescript id="n9z2wp"
export interface CustomerResponse {
  id: number;
  name: string;
  email: string;
  active: boolean;
}
```

Rules:

* Response DTOs should not expose persistence internals.
* Response DTOs should not include sensitive fields.
* Response field names should remain stable.
* Add fields carefully.
* Removing or renaming fields is breaking.
* Changing field type is breaking.

---

## Field Naming Standards

Use JSON `camelCase`.

Good:

```json id="knqv47"
{
  "customerId": 10,
  "firstName": "Luis",
  "createdAt": "2026-06-22T12:00:00Z"
}
```

Avoid mixing conventions:

```json id="khb2sp"
{
  "customer_id": 10,
  "firstName": "Luis",
  "CreatedAt": "2026-06-22T12:00:00Z"
}
```

If an external system requires another naming convention, document it.

---

## Java to TypeScript Type Mapping

| Java                  | TypeScript           | Notes                                  |                         |
| --------------------- | -------------------- | -------------------------------------- | ----------------------- |
| `String`              | `string`             | Text                                   |                         |
| `Long`                | `number`             | Watch very large values                |                         |
| `Integer` / `int`     | `number`             | Numeric                                |                         |
| `BigDecimal`          | `string` or `number` | Prefer `string` when precision matters |                         |
| `Boolean` / `boolean` | `boolean`            | Boolean                                |                         |
| `Instant`             | `string`             | ISO date-time                          |                         |
| `LocalDate`           | `string`             | ISO date                               |                         |
| `List<T>`             | `T[]`                | Array                                  |                         |
| `Map<String, T>`      | `Record<string, T>`  | Object map                             |                         |
| `Enum`                | literal union        | Exact serialized values                |                         |
| nullable value        | `T                   | null`                                  | Backend can return null |
| optional property     | `field?: T`          | Backend may omit property              |                         |

Do not make every TypeScript field optional to avoid type errors.
Model the real contract.

---

## Required, Optional, and Nullable

These are different.

### Required

Property always exists and has a value.

```typescript id="rlymk4"
name: string;
```

### Optional

Property may be omitted.

```typescript id="oagyon"
name?: string;
```

### Nullable

Property exists, but value may be null.

```typescript id="lmy6cr"
name: string | null;
```

### Optional and Nullable

Property may be omitted or null.

```typescript id="f21ysx"
name?: string | null;
```

Use the exact shape supported by the backend.

---

## Date and Time Standards

Use ISO date strings in API contracts.

Backend examples:

```java id="d22x43"
Instant createdAt;
LocalDate effectiveDate;
```

Frontend:

```typescript id="qho5ac"
createdAt: string;
effectiveDate: string;
```

JSON example:

```json id="oau73b"
{
  "createdAt": "2026-06-22T18:30:00Z",
  "effectiveDate": "2026-06-22"
}
```

Rules:

* Use `Instant` for absolute timestamps.
* Use `LocalDate` for date-only values.
* Document timezone expectations.
* Avoid locale-specific formats.
* Do not rely on browser locale parsing for contract behavior.

---

## Enum Standards

Backend enum:

```java id="x5n1f6"
public enum CustomerStatus {
    ACTIVE,
    INACTIVE,
    SUSPENDED
}
```

Frontend type:

```typescript id="po8f44"
export type CustomerStatus = 'ACTIVE' | 'INACTIVE' | 'SUSPENDED';
```

Rules:

* Confirm exact serialized values.
* Do not guess casing.
* Avoid free-form `string` when values are known.
* Update frontend unions when backend enum changes.
* Use exhaustive checks for important UI flows.

---

## Pagination Standards

Use a consistent pagination format.

Request example:

```text id="fcwgup"
GET /api/customers?page=0&size=20&sort=name,asc
```

Recommended response:

```json id="dgnuxb"
{
  "content": [],
  "page": 0,
  "size": 20,
  "totalElements": 0,
  "totalPages": 0
}
```

Java DTO:

```java id="dm6wb2"
public record PageResponse<T>(
    List<T> content,
    int page,
    int size,
    long totalElements,
    int totalPages
) {}
```

TypeScript model:

```typescript id="a4o9af"
export interface PageResponse<T> {
  content: T[];
  page: number;
  size: number;
  totalElements: number;
  totalPages: number;
}
```

Rules:

* Define whether page index is zero-based or one-based.
* Define default page size.
* Define maximum page size.
* Define allowed sort fields.
* Define default sort.
* Return empty `content` array, not null.

---

## Filtering Standards

Filters should be explicit.

Example:

```text id="w15ki9"
GET /api/customers?query=luis&active=true&page=0&size=20
```

Frontend request model:

```typescript id="ncl2wz"
export interface CustomerSearchRequest {
  query?: string;
  active?: boolean;
  page: number;
  size: number;
}
```

Document:

```text id="turacu"
Filter name
Type
Required
Default
Allowed values
Empty value behavior
Invalid value behavior
```

Rules:

* Empty string behavior must be defined.
* Null/undefined behavior must be defined.
* Invalid values should return predictable errors.
* Filters that map to database fields must be validated.

---

## Sorting Standards

Sorting should be controlled.

Example:

```text id="l9to27"
GET /api/customers?sort=name,asc
GET /api/customers?sort=createdAt,desc
```

Document:

```text id="opd2iw"
Allowed fields
Allowed directions
Default sort
Multiple sort support
Invalid sort behavior
```

Rules:

* Do not allow arbitrary unvalidated database fields.
* Use stable field names.
* Keep frontend sort controls aligned with backend allowed fields.

---

## Error Response Standards

Use a predictable error format.

Recommended shape:

```json id="x93y3x"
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

Java DTO:

```java id="hlxxao"
public record ApiErrorResponse(
    String code,
    String message,
    List<FieldErrorResponse> fieldErrors
) {}

public record FieldErrorResponse(
    String field,
    String message
) {}
```

TypeScript model:

```typescript id="tbxijs"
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
* Do not expose SQL errors.
* Do not expose internal class names.
* Do not expose filesystem paths.
* Do not expose secrets.
* Keep error codes stable.
* Use frontend field names where possible.

---

## Error Code Standards

Use stable machine-readable error codes.

Examples:

```text id="g1uyoh"
VALIDATION_ERROR
RESOURCE_NOT_FOUND
DUPLICATE_RESOURCE
UNAUTHORIZED
FORBIDDEN
INVALID_STATE
FILE_TOO_LARGE
UNSUPPORTED_FILE_TYPE
```

Rules:

* Error codes should be stable.
* Error codes should be documented.
* Frontend may use error codes for UI behavior.
* Do not use raw exception class names as API error codes.

---

## Validation Standards

Backend validation is authoritative.

Frontend validation improves UX.

Backend request DTO example:

```java id="fhbbvb"
public record CreateCustomerRequest(
    @NotBlank String name,
    @Email @NotBlank String email
) {}
```

Frontend form example:

```typescript id="y8x93d"
readonly form = this.formBuilder.nonNullable.group({
  name: ['', [Validators.required]],
  email: ['', [Validators.required, Validators.email]],
});
```

Rules:

* Backend validation cannot be skipped.
* Frontend validation should mirror key backend rules.
* Backend field errors should map to frontend controls.
* Validation messages must be safe.
* Sensitive validation details should not be leaked.

---

## Authentication and Authorization Standards

Every protected endpoint must define:

```text id="xrq549"
Requires authentication:
Required role/permission:
Ownership rule:
401 behavior:
403 behavior:
Frontend guard:
Backend enforcement:
```

Rules:

* Frontend guards are UX only.
* Backend must enforce access.
* Do not trust client-provided user IDs for ownership.
* Do not expose protected data based only on hidden UI.
* Do not leak resource existence when doing so creates risk.

---

## Header Standards

Common headers may include:

```text id="cw2n8b"
Authorization
Content-Type
Accept
X-Request-Id
```

Rules:

* Do not invent custom headers without need.
* Do not expose sensitive headers.
* Do not log Authorization headers.
* Keep required headers documented.
* Angular interceptors should handle repetitive headers like auth.

---

## CORS Standards

CORS should be environment-aware.

Rules:

* Do not allow wildcard origins in production for authenticated APIs.
* Do not combine wildcard origins with credentials.
* Keep allowed origins configurable.
* Document frontend/backend origin assumptions.
* Review CORS changes as security-sensitive.

---

## File Upload Contracts

For upload endpoints, define:

```text id="v3pgg1"
Method:
Path:
Auth:
Content-Type:
Form field name:
Max file size:
Allowed MIME types:
Allowed extensions:
Response body:
Error responses:
Storage behavior:
```

Rules:

* Validate file size on backend.
* Validate MIME type and extension.
* Do not trust frontend validation only.
* Prevent path traversal.
* Do not expose storage paths.
* Return safe metadata only.

---

## File Download Contracts

For download endpoints, define:

```text id="xsrux4"
Method:
Path:
Auth:
Content-Type:
Content-Disposition:
Filename behavior:
Error behavior:
Authorization rule:
```

Rules:

* Validate access.
* Validate ownership.
* Prevent path traversal.
* Do not expose local file paths.
* Return safe errors.

---

## Frontend Service Standards

Angular services must consume APIs with typed methods.

Example:

```typescript id="lhjn4t"
getCustomers(request: CustomerSearchRequest): Observable<PageResponse<CustomerResponse>> {
  return this.http.get<PageResponse<CustomerResponse>>('/api/customers', {
    params: {
      page: request.page,
      size: request.size,
      ...(request.query ? { query: request.query } : {}),
    },
  });
}
```

Rules:

* Do not use `Observable<any>`.
* Keep endpoint paths centralized or consistently defined.
* Map backend responses only when necessary.
* Normalize errors when project convention requires it.
* Do not scatter raw HTTP calls across components.

---

## Backend Controller Standards

Spring Boot controllers must expose stable contracts.

Example:

```java id="c6ysp0"
@PostMapping
@ResponseStatus(HttpStatus.CREATED)
public CustomerResponse create(@Valid @RequestBody CreateCustomerRequest request) {
    return customerService.create(request);
}
```

Rules:

* Use DTOs.
* Use validation.
* Use correct status codes.
* Delegate business logic to services.
* Return response DTOs.
* Do not return entities directly.

---

## Contract Testing Standards

### Backend Tests

Backend tests should verify:

```text id="sw04qc"
HTTP method
Path
Request body
Query params
Status code
Response body
Error response
Validation
Auth behavior when relevant
```

Example:

```java id="n7qc8i"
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

### Frontend Tests

Frontend HTTP service tests should verify:

```text id="pxnfxo"
HTTP method
URL
Query params
Request body
Response typing
Error handling
```

Example:

```typescript id="gdn6w6"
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

## Contract Documentation Template

Use this template for important endpoints.

````md id="iq6512"
# API Contract: <Feature Name>

## Endpoint

- Method:
- Path:
- Auth:
- Consumed by:

## Path Params

| Name | Type | Required | Description |
|---|---|---|---|

## Query Params

| Name | Type | Required | Default | Description |
|---|---|---|---|---|

## Request Body

```json
{}
````

## Response Body

```json
{}
```

## Success Status Codes

| Status | Meaning |
| ------ | ------- |

## Error Status Codes

| Status | Code | Meaning |
| ------ | ---- | ------- |

## Validation Rules

| Field | Rule | Error |
| ----- | ---- | ----- |

## Frontend

* Service:
* Request model:
* Response model:
* Components/pages:

## Backend

* Controller:
* Request DTO:
* Response DTO:
* Service:
* Tests:

## Notes

* ...

````id="efclco"

---

## Contract Change Checklist

When changing a contract, verify:

```text id="lsx1hl"
Backend:
- Controller updated.
- Request DTO updated.
- Response DTO updated.
- Validation updated.
- Error handling updated.
- Controller tests updated.
- Service tests updated if business logic changed.

Frontend:
- TypeScript request model updated.
- TypeScript response model updated.
- Angular service updated.
- Components/forms updated.
- HTTP tests updated.
- Error handling updated.

Docs:
- Contract docs updated if endpoint is important.
- Release notes updated if breaking.
````

---

## Breaking Change Checklist

If a contract change is breaking, document:

```text id="ya3jdt"
What changed:
Why:
Affected frontend services:
Affected components/pages:
Affected backend endpoints:
Migration required:
Tests updated:
Release risk:
Rollback plan:
```

Breaking changes require extra review.

---

## Figma and API Alignment

When a Figma screen requires data, map UI fields to API fields.

Example:

```text id="z3n611"
Figma label: Branch name
API field: name

Figma label: Address
API field: address.fullAddress

Figma label: Distance
API field: distanceKm
```

If the API does not provide required UI data, document the gap.

Do not fake backend fields silently.

---

## Common Anti-Patterns

Avoid:

* Returning entities directly.
* Using `any` for API responses.
* Changing backend DTOs without frontend updates.
* Changing frontend types without backend verification.
* Guessing endpoint paths.
* Guessing enum casing.
* Inconsistent error formats.
* Inconsistent pagination formats.
* Optional fields used to hide contract uncertainty.
* Free-form string statuses when enum values exist.
* Validation only on frontend.
* Authorization only on frontend.
* Returning `200 OK` for errors.
* Exposing stack traces.
* Logging Authorization headers.
* Allowing unvalidated sort/filter fields.
* Silent breaking changes.
* API docs that do not match code.

---

## API Review Checklist

Before approving API work, check:

```text id="vy0jws"
Endpoint:
- Method and path are RESTful.
- Status codes are correct.
- Request DTO is explicit.
- Response DTO is explicit.
- Error format is consistent.

Types:
- Java DTO matches TypeScript model.
- Required/optional/nullable fields are accurate.
- Enum values match exactly.
- Date/time format is clear.

Validation:
- Backend validation exists.
- Frontend validation matches UX needs.
- Field errors map to forms.

Security:
- Auth requirement is clear.
- Authorization is enforced on backend.
- Sensitive fields are excluded.
- Errors are safe.

Testing:
- Backend controller tests exist or were updated.
- Frontend HTTP tests exist or were updated.
- Regression tests added for bugs.

Docs:
- Important contract changes are documented.
- Breaking changes are called out.
```

---

## Output Expectations

When API contract work is completed, summarize:

```text id="nhe8tb"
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
- Request model:
- Response model:
- Components/forms affected:

Validation
- Backend tests:
- Frontend tests:
- Commands run:
- If not run, explain why.

Security
- Auth/authorization impact:

Breaking Change
- Yes/No.
- Reason:

Risk
- Low/Medium/High and why.

Suggested Commit
- feat(api): ...
- fix(api): ...
- docs(api): ...
```

---

## Final Rule

An API is done only when backend implementation, frontend consumption, validation, errors, security, tests, and documentation agree.

If one side guesses, the contract is not finished.
