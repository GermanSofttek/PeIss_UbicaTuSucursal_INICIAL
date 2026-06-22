# Backend Guidelines

## Purpose

Este `AGENTS.md` aplica al componente backend del proyecto.

Debe usarse cuando OpenCode trabaje dentro de la carpeta:

```text
backend/
```

Este archivo complementa y especializa las reglas del `AGENTS.md` raíz.  
Cuando exista conflicto, este archivo tiene prioridad para todo lo relacionado con Java 21, Spring Boot, Maven, API REST, reglas de negocio, persistencia, validaciones, seguridad backend y pruebas backend.

---

## Main Agent

Use `backend-agent` from `.opencode/agents/backend-agent.md`.

This guide applies to backend work under `backend/` and should be used for Java 21, Spring Boot, REST APIs, business logic, persistence, validation, security, and backend tests.

---

## Stack

- Java 21
- Spring Boot
- Maven
- JUnit 5
- Mockito
- Spring Boot Test
- Git
- Angular 21 as the consumer

---

## Required Skills

Before working on backend, invoke the needed skills for the task.

- Java code changes: `java-21`
- Endpoints, services, DTOs, validation, contract changes: `spring-boot`, `api-contracts`, `java-21`
- Tests: `junit-5`
- Backend bugs: `tdd`, `junit-5`
- Backend refactors: `tdd`, `architecture`, `java-21`
- Security changes: `security`
- Maven changes: `maven`
- Documentation: `docs`

---

## Backend Folder Structure

Estructura recomendada. Adaptar a la estructura real del proyecto si ya existe una convención distinta.

```text
backend/
├── AGENTS.md
├── pom.xml
├── mvnw
├── mvnw.cmd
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
│               ├── controller/
│               ├── service/
│               ├── repository/
│               ├── mapper/
│               └── validation/
```

No crear esta estructura completa automáticamente si el proyecto ya tiene otra.  
Primero inspeccionar la estructura real y respetarla.

---

## Architecture Rules

El backend debe mantener separación clara por capas.

### Controller

Responsable de:

- Exponer endpoints HTTP.
- Recibir requests.
- Validar entrada básica mediante anotaciones.
- Delegar lógica a services.
- Devolver responses correctas.

No debe:

- Contener reglas de negocio.
- Acceder directamente a repositories.
- Construir queries.
- Manipular entidades de forma compleja.
- Tener lógica de transformación extensa.

### Service

Responsable de:

- Contener reglas de negocio.
- Coordinar transacciones.
- Orquestar repositories, mappers y validadores.
- Aplicar reglas funcionales.
- Lanzar excepciones de negocio controladas.

Reglas:

- Usar `@Transactional` en capa service cuando aplique.
- Separar métodos largos en métodos privados claros.
- Evitar services genéricos sin dominio.
- Mantener nombres expresivos.

### Repository

Responsable de:

- Acceso a datos.
- Queries.
- Operaciones CRUD.
- Consultas específicas del dominio.

No debe:

- Contener reglas de negocio.
- Devolver estructuras improvisadas si existe DTO/proyección.
- Usar queries nativas sin justificación.

### DTO / Request / Response

Responsable de:

- Definir contratos de entrada y salida.
- Evitar exposición directa de entidades.
- Mantener compatibilidad con Angular.
- Documentar nombres de campos esperados.

Reglas:

- Preferir `record` para DTOs inmutables cuando sea compatible con el proyecto.
- Usar Bean Validation en requests.
- No mezclar DTOs internos con contratos públicos si tienen propósitos distintos.

### Mapper

Responsable de:

- Convertir entidades a DTOs.
- Convertir requests a modelos internos cuando aplique.
- Evitar lógica de negocio compleja.

### Exception

Responsable de:

- Centralizar errores.
- Definir excepciones de negocio.
- Traducir errores a respuestas HTTP claras.

Usar un mecanismo como:

```java
@ControllerAdvice
```

si el proyecto ya lo usa o si se requiere centralizar errores.

---

## Java 21 Guidelines

Usar Java 21 de forma profesional y legible.

### Permitido y recomendado

- `record` para DTOs inmutables.
- Pattern matching cuando reduzca ruido.
- `switch` expressions cuando mejoren claridad.
- Streams para transformaciones claras.
- `Optional` como retorno cuando exprese ausencia.
- Inmutabilidad en objetos de contrato.
- Nombres descriptivos.

### Evitar

- Usar features modernas solo por moda.
- Abusar de streams en lógica compleja.
- Usar `Optional` en campos de entidad o DTO.
- Usar `null` como flujo normal.
- Crear abstracciones innecesarias.
- Mezclar responsabilidades.
- Métodos demasiado largos.
- Clases utilitarias genéricas sin dominio.

---

## Spring Boot Guidelines

### Dependency Injection

Usar inyección por constructor.

Preferido:

```java
@Service
public class ExampleService {

    private final ExampleRepository exampleRepository;

    public ExampleService(ExampleRepository exampleRepository) {
        this.exampleRepository = exampleRepository;
    }
}
```

Evitar:

```java
@Autowired
private ExampleRepository exampleRepository;
```

### Validation

Usar Bean Validation en requests.

Ejemplo:

```java
public record CreateUserRequest(
    @NotBlank String name,
    @Email String email
) {}
```

En controller:

```java
@PostMapping
public ResponseEntity<UserResponse> create(@Valid @RequestBody CreateUserRequest request) {
    return ResponseEntity.status(HttpStatus.CREATED).body(userService.create(request));
}
```

### Transactions

- Usar `@Transactional` en services.
- Usar `@Transactional(readOnly = true)` para consultas.
- No abrir transacciones en controllers.

### Error Handling

Los errores deben ser claros y consistentes.

Evitar respuestas improvisadas con mapas como:

```java
Map.of("error", "Something failed")
```

Preferir un modelo de error estándar del proyecto.

Si no existe, proponer uno antes de implementarlo.

### Configuration

- No hardcodear valores de entorno.
- Usar `application.yml` o variables de entorno.
- No subir secretos al repositorio.
- Separar perfiles por ambiente si el proyecto lo requiere.

---

## REST API Guidelines

### General Rules

- Usar nombres de recursos claros.
- Usar sustantivos, no verbos, en rutas REST.
- Usar códigos HTTP correctos.
- Mantener contratos estables para Angular.
- Versionar API si el proyecto ya maneja versionado.
- Documentar cambios que afecten al frontend.

### HTTP Status

| Caso | Status |
|---|---|
| Creación exitosa | `201 Created` |
| Consulta exitosa | `200 OK` |
| Actualización exitosa | `200 OK` o `204 No Content` |
| Eliminación exitosa | `204 No Content` |
| Error de validación | `400 Bad Request` |
| No autorizado | `401 Unauthorized` |
| Sin permisos | `403 Forbidden` |
| No encontrado | `404 Not Found` |
| Conflicto de negocio | `409 Conflict` |
| Error interno | `500 Internal Server Error` |

### DTO Naming

Usar nombres claros:

```text
Create<Resource>Request
Update<Resource>Request
<Resource>Response
<Resource>DetailResponse
<Resource>SummaryResponse
```

Ejemplos:

```text
CreateCustomerRequest
UpdateCustomerRequest
CustomerResponse
CustomerDetailResponse
CustomerSummaryResponse
```

---

## Maven Guidelines

### General Rules

- Usar Maven Wrapper si existe.
- No modificar versiones sin revisar compatibilidad.
- No agregar dependencias innecesarias.
- No duplicar dependencias transitivas.
- No usar librerías abandonadas o sin mantenimiento.
- Documentar cambios relevantes en `pom.xml`.

### Commands

Preferir:

```bash
./mvnw clean verify
./mvnw test
./mvnw spring-boot:run
```

Si no existe Maven Wrapper:

```bash
mvn clean verify
mvn test
mvn spring-boot:run
```

### Profiles

Antes de modificar perfiles Maven o Spring:

- Revisar perfiles existentes.
- Confirmar ambiente afectado.
- Evitar romper `local`, `dev`, `qa`, `stage` o `prod`.
- No mezclar configuración sensible en el repositorio.

---

## Testing Guidelines

Toda lógica nueva debe tener pruebas cuando sea razonable.

### Unit Tests

Usar para:

- Services.
- Validators.
- Mappers.
- Utilidades.
- Reglas de negocio.
- Casos borde.

Herramientas:

- JUnit 5.
- Mockito.
- AssertJ si ya existe en el proyecto.

### Integration Tests

Usar para:

- Controllers.
- Repositories.
- Flujos que requieren contexto Spring.
- Validación de contratos HTTP.
- Queries relevantes.

### Test Naming

Usar nombres claros que expresen comportamiento.

Ejemplo:

```java
@Test
void shouldCreateCustomerWhenRequestIsValid() {
    // test
}

@Test
void shouldThrowExceptionWhenCustomerDoesNotExist() {
    // test
}
```

### Test Structure

Preferir estructura:

```text
given
when
then
```

Ejemplo:

```java
@Test
void shouldReturnCustomerWhenIdExists() {
    // given
    var customerId = 1L;

    // when
    var result = customerService.findById(customerId);

    // then
    assertThat(result).isNotNull();
}
```

---

## Security Guidelines

Antes de entregar cambios backend, revisar:

- No exponer secretos.
- No registrar tokens, passwords o datos sensibles.
- Validar entradas.
- Evitar SQL injection.
- Evitar exposición innecesaria de entidades.
- Revisar autorización en endpoints protegidos.
- Validar ownership o permisos sobre recursos.
- No confiar en datos enviados por frontend.
- Manejar errores sin filtrar detalles internos.

---

## Frontend Compatibility

Todo cambio de contrato backend debe considerar Angular.

Antes de cambiar response/request:

1. Buscar servicios Angular que consumen el endpoint.
2. Revisar interfaces TypeScript relacionadas.
3. Confirmar si el cambio es compatible.
4. Actualizar frontend si corresponde.
5. Actualizar pruebas.
6. Documentar cambio.

No cambiar nombres de campos sin revisar impacto en frontend.

---

## Required Workflow for Backend Tasks

### 1. Inspect

Antes de modificar:

```bash
git status
```

Después:

- Buscar controller/service/repository relacionados.
- Revisar DTOs existentes.
- Revisar tests existentes.
- Revisar configuración y dependencias.
- Revisar si Angular consume el endpoint.

### 2. Plan

Definir:

- Archivos a modificar.
- Contratos afectados.
- Pruebas a crear o actualizar.
- Riesgos.

### 3. Implement

Reglas:

- Cambios pequeños.
- Mantener arquitectura.
- Evitar dependencias nuevas.
- No romper contratos.
- No mezclar refactor con feature salvo que sea necesario.

### 4. Test

Ejecutar pruebas relevantes:

```bash
./mvnw test
```

o:

```bash
mvn test
```

Para validación completa:

```bash
./mvnw clean verify
```

o:

```bash
mvn clean verify
```

### 5. Review

Antes de entregar:

- Revisar `git diff`.
- Revisar imports no usados.
- Revisar nombres.
- Revisar cobertura razonable.
- Revisar errores HTTP.
- Revisar seguridad.
- Revisar compatibilidad con Angular.

---

## Definition of Done

Una tarea backend está terminada cuando:

- Cumple la historia de usuario o requerimiento.
- Respeta separación por capas.
- No expone entidades indebidamente.
- Usa DTOs claros.
- Tiene validaciones necesarias.
- Maneja errores de forma controlada.
- Mantiene compatibilidad con frontend.
- Tiene pruebas nuevas o actualizadas cuando aplica.
- Compila correctamente.
- No contiene secretos ni logs indebidos.
- No introduce dependencias innecesarias.
- Incluye resumen de cambios y pruebas ejecutadas.

---

## Review Checklist

Antes de entregar, revisar:

- ¿El controller solo delega?
- ¿La lógica está en service?
- ¿Hay DTOs claros?
- ¿Se validan entradas?
- ¿Los errores son consistentes?
- ¿Los status HTTP son correctos?
- ¿Se mantiene contrato con Angular?
- ¿Hay pruebas suficientes?
- ¿No hay secretos?
- ¿No hay logs indebidos?
- ¿No hay código muerto?
- ¿El cambio es pequeño y trazable?

---

## Commit Examples

```bash
git commit -m "feat(backend): agregar endpoint de consulta de centros"
git commit -m "fix(backend): corregir validación de parámetros"
git commit -m "test(backend): cubrir servicio de búsqueda"
git commit -m "refactor(backend): separar mapper de respuestas"
git commit -m "docs(backend): documentar contrato de centros"
```

---

## Final Rule

El backend debe mantenerse simple, trazable y seguro.

Primero entender el dominio, después revisar el código existente, luego implementar con pruebas.  
No escribir código backend como si fuera un ejemplo aislado: debe integrarse al proyecto real.
