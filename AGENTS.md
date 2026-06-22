# Repository Guidelines

## How to Use This Guide

Este `AGENTS.md` es la guía raíz del repositorio y funciona como orquestador principal para OpenCode.

Úsalo como punto de entrada para desarrollo, revisión, corrección, implementación, pruebas, documentación y despliegue.

Los componentes pueden tener guías más específicas en `backend/AGENTS.md` y `frontend/AGENTS.md`.

Cuando exista conflicto entre documentos, aplicar este orden de prioridad:

1. Instrucción directa del usuario o ticket actual.
2. `AGENTS.md` del componente específico.
3. Este `AGENTS.md` raíz.
4. Skills técnicos del proyecto.
5. Convenciones generales de OpenCode.

Este archivo coordina subagentes y skills; no reemplaza los specs técnicos.

---

## Core Principle

No inventar arquitectura, endpoints, pantallas, reglas de negocio, flujos, componentes ni estilos.

Todo cambio debe estar sustentado en al menos una de estas fuentes:

* Código existente del repositorio.
* Historia de usuario, issue, ticket o requerimiento explícito.
* Especificaciones técnicas del proyecto.
* Lineamientos de arquitectura.
* Diseño de Figma indicado para la tarea.
* Contratos API existentes.
* Skills del proyecto.

Si falta información, el agente debe trabajar con el menor alcance razonable, documentar supuestos y evitar cambios destructivos.

---

## Project Overview

Proyecto full stack con frontend Angular 21 y backend Java 21 con Spring Boot.

| Component    | Location                          | Tech Stack                                          | Main Agent           |
| ------------ | --------------------------------- | --------------------------------------------------- | -------------------- |
| Frontend     | `frontend/`                       | Angular 21, TypeScript, HTML, CSS/SCSS              | `frontend-agent`     |
| Backend      | `backend/`                        | Java 21, Spring Boot, Maven                         | `backend-agent`      |
| Architecture | `.opencode/specs/architecture.md` | Capas, módulos, contratos, integración              | `architecture-agent` |
| Design       | `.opencode/specs/figma.md`        | Figma, UI, design tokens                            | `figma-ui-agent`     |
| Testing      | `src/test/`, `*.spec.ts`          | JUnit 5, Mockito, Spring Boot Test, Angular testing | `test-agent`         |
| Git / Deploy | `.opencode/specs/git-deploy.md`   | Git, branches, commits, releases, deploys           | `git-release-agent`  |

Ajustar las rutas si el repositorio real usa nombres diferentes.

---

## Repository Structure

Estructura recomendada para este proyecto:

```text
.
├── AGENTS.md
├── backend/
│   └── AGENTS.md
├── frontend/
│   └── AGENTS.md
├── .opencode/
│   ├── agents/
│   │   ├── orchestrator.md
│   │   ├── frontend-agent.md
│   │   ├── backend-agent.md
│   │   ├── architecture-agent.md
│   │   ├── figma-ui-agent.md
│   │   ├── test-agent.md
│   │   ├── git-release-agent.md
│   │   └── reviewer-agent.md
│   ├── skills/
│   │   ├── java-21/
│   │   │   └── SKILL.md
│   │   ├── spring-boot/
│   │   │   └── SKILL.md
│   │   ├── angular-21/
│   │   │   └── SKILL.md
│   │   ├── typescript/
│   │   │   └── SKILL.md
│   │   ├── figma-ui/
│   │   │   └── SKILL.md
│   │   ├── maven/
│   │   │   └── SKILL.md
│   │   ├── junit-5/
│   │   │   └── SKILL.md
│   │   ├── angular-testing/
│   │   │   └── SKILL.md
│   │   ├── tdd/
│   │   │   └── SKILL.md
│   │   ├── git-release/
│   │   │   └── SKILL.md
│   │   ├── architecture/
│   │   │   └── SKILL.md
│   │   ├── api-contracts/
│   │   │   └── SKILL.md
│   │   ├── security/
│   │   │   └── SKILL.md
│   │   ├── docs/
│   │   │   └── SKILL.md
│   │   └── skill-creator/
│   │       └── SKILL.md
│   ├── specs/
│   │   ├── architecture.md
│   │   ├── development.md
│   │   ├── frontend-angular.md
│   │   ├── backend-springboot.md
│   │   ├── figma.md
│   │   ├── api-contracts.md
│   │   ├── testing.md
│   │   └── git-deploy.md
│   └── commands/
│       ├── implement-feature.md
│       ├── fix-bug.md
│       ├── review-change.md
│       ├── create-api-endpoint.md
│       ├── create-angular-screen-from-figma.md
│       ├── add-tests.md
│       └── prepare-release.md
└── docs/
    ├── architecture/
    ├── backend/
    ├── frontend/
    └── decisions/
```

---

## Subagents

El orquestador debe seleccionar el subagente adecuado antes de implementar cambios.

| Subagent             | File                                     | Responsibility                                                                        |
| -------------------- | ---------------------------------------- | ------------------------------------------------------------------------------------- |
| `orchestrator-agent` | `.opencode/agents/orchestrator.md`       | Divide tareas, coordina subagentes, define alcance y valida dependencias.             |
| `frontend-agent`     | `.opencode/agents/frontend-agent.md`     | Angular 21, componentes, rutas, servicios, formularios, integración API y UI.         |
| `backend-agent`      | `.opencode/agents/backend-agent.md`      | Java 21, Spring Boot, controladores, servicios, repositorios, DTOs y validaciones.    |
| `architecture-agent` | `.opencode/agents/architecture-agent.md` | Estructura del proyecto, patrones, capas, módulos, límites y decisiones técnicas.     |
| `figma-ui-agent`     | `.opencode/agents/figma-ui-agent.md`     | Lectura de diseños Figma, frames específicos, estilos, layout y componentes visuales. |
| `test-agent`         | `.opencode/agents/test-agent.md`         | JUnit, Mockito, Spring Boot Test, pruebas Angular y estrategia TDD.                   |
| `git-release-agent`  | `.opencode/agents/git-release-agent.md`  | Ramas, commits, PRs, tags, releases y despliegues.                                    |
| `reviewer-agent`     | `.opencode/agents/reviewer-agent.md`     | Revisión final de calidad, seguridad, pruebas, arquitectura y cumplimiento.           |

---

## Available Skills

Usar estos skills para patrones técnicos detallados.

### Core Skills

| Skill             | Description                                                                                                      | URL                                                                                    |
| ----------------- | ---------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `java-21`         | Desarrollo profesional con Java 21, records, sealed classes, pattern matching, streams y buenas prácticas.       | [.opencode/skills/java-21/SKILL.md](.opencode/skills/java-21/SKILL.md)                 |
| `spring-boot`     | Desarrollo backend con Spring Boot, capas, controladores, servicios, repositorios, validaciones y configuración. | [.opencode/skills/spring-boot/SKILL.md](.opencode/skills/spring-boot/SKILL.md)         |
| `angular-21`      | Desarrollo frontend con Angular 21, componentes, rutas, servicios, formularios, signals y estructura moderna.    | [.opencode/skills/angular-21/SKILL.md](.opencode/skills/angular-21/SKILL.md)           |
| `typescript`      | Tipado estricto, interfaces, modelos frontend, tipos utilitarios y contratos con API.                            | [.opencode/skills/typescript/SKILL.md](.opencode/skills/typescript/SKILL.md)           |
| `figma-ui`        | Lectura de diseños Figma, extracción de página/frame específico y traducción fiel a Angular.                     | [.opencode/skills/figma-ui/SKILL.md](.opencode/skills/figma-ui/SKILL.md)               |
| `maven`           | Manejo de dependencias, plugins, perfiles, lifecycle, builds y estructura Maven.                                 | [.opencode/skills/maven/SKILL.md](.opencode/skills/maven/SKILL.md)                     |
| `junit-5`         | Pruebas unitarias y de integración con JUnit 5, Mockito y Spring Boot Test.                                      | [.opencode/skills/junit-5/SKILL.md](.opencode/skills/junit-5/SKILL.md)                 |
| `angular-testing` | Pruebas de componentes, servicios, guards, interceptors, formularios y flujos UI.                                | [.opencode/skills/angular-testing/SKILL.md](.opencode/skills/angular-testing/SKILL.md) |
| `tdd`             | Flujo test-first o test-guided para bugs, features y refactors.                                                  | [.opencode/skills/tdd/SKILL.md](.opencode/skills/tdd/SKILL.md)                         |
| `git-release`     | Flujo Git, ramas, commits convencionales, PRs, tags, releases y despliegues.                                     | [.opencode/skills/git-release/SKILL.md](.opencode/skills/git-release/SKILL.md)         |
| `architecture`    | Lineamientos de arquitectura, módulos, capas, integración y decisiones técnicas.                                 | [.opencode/skills/architecture/SKILL.md](.opencode/skills/architecture/SKILL.md)       |
| `api-contracts`   | Diseño y revisión de contratos REST, DTOs, errores, paginación, filtros y versionado.                            | [.opencode/skills/api-contracts/SKILL.md](.opencode/skills/api-contracts/SKILL.md)     |
| `security`        | Validaciones, autenticación, autorización, manejo seguro de datos y protección de secretos.                      | [.opencode/skills/security/SKILL.md](.opencode/skills/security/SKILL.md)               |
| `docs`            | Documentación técnica, README, decisiones de arquitectura y trazabilidad.                                        | [.opencode/skills/docs/SKILL.md](.opencode/skills/docs/SKILL.md)                       |
| `skill-creator`   | Creación de nuevos skills especializados cuando el proyecto lo requiera.                                         | [.opencode/skills/skill-creator/SKILL.md](.opencode/skills/skill-creator/SKILL.md)     |

---

## Auto-invoke Skills

Cuando se realicen estas acciones, invocar primero el skill correspondiente.

| Action                                          | Skill                                         |
| ----------------------------------------------- | --------------------------------------------- |
| Crear o modificar código Java                   | `java-21`                                     |
| Crear endpoint REST                             | `spring-boot`, `api-contracts`, `junit-5`     |
| Modificar controller, service, repository o DTO | `spring-boot`, `java-21`                      |
| Agregar validaciones backend                    | `spring-boot`, `security`, `junit-5`          |
| Cambiar dependencias backend                    | `maven`                                       |
| Modificar `pom.xml`                             | `maven`                                       |
| Crear componente Angular                        | `angular-21`, `typescript`                    |
| Crear pantalla Angular desde Figma              | `figma-ui`, `angular-21`, `typescript`        |
| Leer diseño específico de Figma                 | `figma-ui`                                    |
| Crear servicio Angular para consumir API        | `angular-21`, `typescript`, `api-contracts`   |
| Crear formularios Angular                       | `angular-21`, `typescript`, `angular-testing` |
| Modificar rutas Angular                         | `angular-21`                                  |
| Modificar guards o interceptors                 | `angular-21`, `security`, `angular-testing`   |
| Corregir bug                                    | `tdd`                                         |
| Refactorizar código                             | `tdd`, `architecture`                         |
| Crear pruebas backend                           | `junit-5`                                     |
| Crear pruebas frontend                          | `angular-testing`                             |
| Cambiar estructura de carpetas o módulos        | `architecture`                                |
| Cambiar contrato entre frontend y API           | `api-contracts`, `architecture`               |
| Revisar seguridad de un flujo                   | `security`                                    |
| Crear rama, commit, tag o release               | `git-release`                                 |
| Preparar deploy                                 | `git-release`                                 |
| Crear documentación técnica                     | `docs`                                        |
| Crear nuevo skill                               | `skill-creator`                               |
| Revisar cambio completo antes de entrega        | `reviewer-agent`                              |

---

## Required Workflow

Para cualquier tarea de desarrollo, seguir este flujo:

### 1. Understand
Leer la solicitud completa, identificar el área afectada y seleccionar el subagente y skills adecuados.

### 2. Inspect
Revisar código, patrones, contratos, dependencias, pruebas y Figma si aplica.

### 3. Plan
Definir archivos, impacto, pruebas y límites del cambio.

### 4. Implement
Hacer cambios pequeños, consistentes y sin romper contratos.

### 5. Test
Ejecutar o documentar las pruebas relevantes y validar el módulo afectado.

### 6. Review
Revisar calidad, seguridad, contratos, Figma y artefactos accidentales.

### 7. Deliver
Resumir cambios, pruebas, riesgos y commit sugerido.

---

## General Development Rules

* No duplicar lógica existente.
* No mezclar reglas de negocio en controladores o componentes visuales.
* No crear endpoints sin DTOs claros.
* No exponer entidades directamente si el proyecto usa DTOs.
* No crear componentes Angular demasiado grandes.
* No usar `any` en TypeScript salvo justificación.
* No hardcodear URLs, tokens, credenciales o valores de entorno.
* No agregar dependencias sin revisar si ya existe una solución.
* No hacer cambios masivos de formato junto con cambios funcionales.
* No cambiar comportamiento existente sin pruebas o explicación.
* No resolver errores eliminando pruebas correctas.
* No modificar configuración global sin explicar impacto.

---

## Figma MCP Server

Use `Figma Dev MCP` first when a task requires reading Figma.

Only inspect the exact file, page, frame, node, or component needed.

If multiple frames match, report the ambiguity before implementing.

## Backend Guidelines

Aplican a `api/`, `backend/` o módulo equivalente.

### Stack

* Java 21.
* Spring Boot.
* Maven.
* JUnit 5.
* Mockito.
* Spring Boot Test.

### Architecture

Usar separación por capas:

```text
controller
service
repository
dto
mapper
exception
config
```

Reglas:

* Los controllers solo exponen HTTP.
* Los services contienen reglas de negocio.
* Los repositories solo acceden a datos.
* Los DTOs definen contratos externos.
* Los mappers transforman entidades a DTOs y viceversa.
* Las excepciones deben manejarse de forma centralizada.
* No exponer entidades como respuesta pública si el proyecto usa DTOs.

### Java 21

* Usar características modernas de Java 21 cuando aporten claridad.
* Usar `record` para DTOs inmutables cuando sea compatible.
* Usar `sealed classes` solo si el dominio lo justifica.
* Usar pattern matching cuando simplifique el código.
* Evitar `null` como flujo normal.
* Evitar sobreingeniería.

### Spring Boot

* Usar inyección por constructor.
* Validar entradas con Bean Validation.
* Usar `@Transactional` en servicios, no en controllers.
* Centralizar manejo de errores.
* Responder con códigos HTTP correctos.
* Mantener compatibilidad con Angular.

### Maven

* Usar Maven Wrapper si existe.
* No cambiar versiones sin revisar compatibilidad.
* No agregar dependencias innecesarias.
* Documentar cambios relevantes en `pom.xml`.

---

## Frontend Guidelines

Aplican a `frontend/`, `ui/` o módulo equivalente.

### Stack

* Angular 21.
* TypeScript.
* HTML.
* CSS/SCSS.
* Testing Angular.

### Angular

* Preferir componentes standalone si el proyecto usa ese patrón.
* Mantener componentes pequeños.
* Usar servicios para comunicación HTTP.
* Usar formularios reactivos cuando haya validaciones.
* Evitar lógica compleja en templates.
* Manejar loading, empty state y error state.
* Mantener accesibilidad.
* Usar tipado estricto.
* Evitar `any`.

### TypeScript

* Definir interfaces o types para respuestas API.
* Mantener modelos alineados con DTOs backend.
* No duplicar tipos si ya existen.
* Preferir nombres claros del dominio.

### API Integration

* Centralizar llamadas HTTP en servicios.
* No hardcodear URLs base.
* Usar environment o configuración existente.
* Manejar errores de red y errores de negocio.
* No acoplar componentes visuales a detalles internos del backend.

---

## Figma Guidelines

Cuando una tarea use Figma:

1. Identificar archivo, página, frame o componente exacto.
2. Leer únicamente el diseño necesario.
3. Mapear layout, espaciados, colores, tipografías, estados e interacciones.
4. Reutilizar componentes Angular existentes.
5. Implementar de forma fiel al diseño.
6. Documentar diferencias si algo no puede replicarse exactamente.

No leer ni implementar el diseño global completo si la tarea pide una pantalla específica.

---

## Testing Guidelines

### Backend Tests

Usar JUnit 5 para:

* Servicios.
* Validadores.
* Mappers.
* Controllers.
* Repositories con queries relevantes.
* Errores y casos borde.

Comandos sugeridos:

```bash
./mvnw test
./mvnw clean verify
```

Si no existe Maven Wrapper:

```bash
mvn test
mvn clean verify
```

### Frontend Tests

Crear o actualizar pruebas cuando se modifiquen:

* Componentes con lógica.
* Servicios HTTP.
* Guards.
* Interceptors.
* Formularios.
* Pipes.
* Utilidades compartidas.

Comandos sugeridos:

```bash
npm test
npm run test
npm run lint
npm run build
```

Usar siempre los scripts reales definidos en `package.json`.

---

## Git Guidelines

### Branch Naming

| Type     | Format                                |
| -------- | ------------------------------------- |
| Feature  | `feature/<ticket>-descripcion-corta`  |
| Bugfix   | `bugfix/<ticket>-descripcion-corta`   |
| Hotfix   | `hotfix/<ticket>-descripcion-corta`   |
| Refactor | `refactor/<ticket>-descripcion-corta` |
| Docs     | `docs/<ticket>-descripcion-corta`     |

### Commit Convention

Usar conventional commits:

```text
<type>[scope]: <description>
```

Tipos permitidos:

```text
feat
fix
docs
chore
perf
refactor
style
test
build
ci
```

Ejemplos:

```text
feat(frontend): agregar pantalla de centros de atención
fix(api): corregir validación de búsqueda
test(api): cubrir servicio de geolocalización
docs(architecture): documentar contrato de mapa
```

### Before Pull Request

Antes de crear PR o merge:

* Revisar `git status`.
* Revisar `git diff`.
* Ejecutar pruebas relevantes.
* Confirmar que no hay secretos.
* Confirmar que no hay archivos temporales.
* Incluir evidencia visual si cambia UI.
* Explicar impacto si cambia contrato frontend/API.

---

## Deploy Guidelines

Los despliegues deben seguir el flujo definido en `.opencode/specs/git-deploy.md`.

Reglas generales:

* No desplegar desde ramas no autorizadas.
* No mezclar hotfixes con features.
* No crear tags sin validar pruebas.
* No modificar configuración de ambientes sin revisión.
* No guardar secretos en el repositorio.
* Documentar versión, rama, commit y ambiente.

---

## Documentation Guidelines

Actualizar documentación cuando:

* Se cree un endpoint nuevo.
* Cambie un contrato API.
* Cambie una regla de negocio.
* Cambie arquitectura o estructura.
* Se agregue dependencia relevante.
* Se cree flujo nuevo de frontend.
* Se modifique proceso de deploy.

Documentos sugeridos:

```text
docs/architecture/
docs/api/
docs/frontend/
docs/decisions/
```

---

## Definition of Done

Una tarea se considera terminada cuando:

* Cumple el requerimiento.
* Respeta arquitectura.
* Mantiene contratos frontend/API.
* Tiene pruebas nuevas o actualizadas cuando aplica.
* Compila correctamente el módulo afectado.
* Respeta Figma cuando aplica.
* No contiene secretos.
* No contiene logs indebidos.
* No contiene código muerto.
* No introduce cambios fuera de alcance.
* Incluye resumen de cambios.
* Incluye pruebas ejecutadas o motivo por el que no se ejecutaron.

---

## Review Checklist

Antes de entregar, el `reviewer-agent` debe revisar:

* Alcance solicitado vs cambios realizados.
* Consistencia con arquitectura.
* Contratos entre Angular y Spring Boot.
* Pruebas agregadas o actualizadas.
* Seguridad básica.
* Calidad de nombres.
* Legibilidad.
* Posibles impactos en despliegue.
* Cumplimiento de Figma cuando aplique.

---

## Commands Reference

Validar primero los comandos reales del repositorio.

### Backend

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

### Frontend

```bash
npm install
npm run start
npm run build
npm run test
npm run lint
```

### Git

```bash
git status
git diff
git checkout -b feature/<ticket>-descripcion
git add .
git commit -m "feat(scope): descripcion"
git push origin feature/<ticket>-descripcion
```

---

## When to Create a New Skill

Crear un nuevo skill cuando una regla técnica se repite y requiere especialización propia.

Candidatos comunes:

* `database`
* `docker`
* `ci-cd`
* `openapi`
* `accessibility`
* `performance`
* `observability`
* `map-geolocation`
* `oauth-security`
* `playwright`

Antes de crear un nuevo skill:

1. Verificar que no exista uno similar.
2. Definir cuándo debe invocarse.
3. Escribir reglas concretas.
4. Agregarlo a `Available Skills`.
5. Agregarlo a `Auto-invoke Skills` si aplica.
6. Actualizar subagentes relacionados.

---

## Final Rule

El agente debe comportarse como desarrollador senior: primero entiende, luego inspecciona, después planea, implementa, prueba y revisa.

No debe actuar como generador automático de código sin contexto.

## Client Architecture Guidelines

Before creating, modifying, refactoring, or fixing code, agents must review and comply with:

```text
.opencode/specs/client-architecture-guidelines.md
```

These client architecture guidelines are mandatory and take priority over general preferences when they define:

* Required architecture patterns.
* Allowed and forbidden technologies.
* Backend layer structure.
* Frontend structure.
* API design rules.
* Security rules.
* Logging rules.
* Error handling rules.
* Dependency restrictions.
* Naming conventions.
* Deployment or environment constraints.

For every code change, the agent must include an Architecture Compliance Check in the final response:

```text
Architecture Compliance Check
- Client architecture guidelines reviewed: Yes/No.
- Applicable rules:
- Compliance result:
- Exceptions or gaps:
```

If a requested implementation conflicts with the client architecture guidelines, the agent must stop, explain the conflict, and propose a compliant alternative.

