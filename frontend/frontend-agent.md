# Frontend Guidelines

## Purpose

Este `AGENTS.md` aplica al componente frontend del proyecto.

Debe usarse cuando OpenCode trabaje dentro de la carpeta:

```text
frontend/
```

Este archivo complementa y especializa las reglas del `AGENTS.md` raíz.  
Cuando exista conflicto, este archivo tiene prioridad para todo lo relacionado con Angular 21, TypeScript, componentes, rutas, servicios frontend, formularios, pruebas frontend, estilos, accesibilidad e implementación de diseños provenientes de Figma.

---

## Main Agent

Use `frontend-agent` from `.opencode/agents/frontend-agent.md`.

This guide applies to frontend work under `frontend/` and should be used for Angular 21, TypeScript, UI components, routing, services, forms, testing, accessibility, and Figma-driven implementation.

---

## Stack

- Angular 21
- TypeScript
- HTML
- CSS / SCSS
- Angular testing
- Figma
- Spring Boot / Java 21 as the backend consumer
- Git

---

## Required MCP Tool

Use `Figma Dev MCP` whenever a task requires reading Figma.

---

## Required Skills

Before working on frontend, invoke the needed skills for the task.

- Angular components, routes, UI, services: `angular-21`, `typescript`
- Figma-driven screens: `figma-ui`, `angular-21`, `typescript`
- HTTP services and backend contract changes: `angular-21`, `typescript`, `api-contracts`
- Forms: `angular-21`, `typescript`, `angular-testing`
- Guards or interceptors: `angular-21`, `security`, `angular-testing`
- Frontend tests: `angular-testing`
- Frontend bugs: `tdd`, `angular-testing`
- Frontend refactors: `tdd`, `architecture`, `angular-21`
- Accessibility review: apply the local checklist if no `accessibility` skill exists
- Documentation: `docs`

---

## Frontend Folder Structure

Estructura recomendada. Adaptar a la estructura real del proyecto si ya existe una convención distinta.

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

No crear esta estructura completa automáticamente si el proyecto ya tiene otra.  
Primero inspeccionar la estructura real y respetarla.

---

## Architecture Rules

El frontend debe organizarse por responsabilidad.

### Core

Usar `core/` para piezas globales de la aplicación:

- Servicios singleton globales.
- Interceptors.
- Guards.
- Configuración.
- Manejo global de autenticación.
- Manejo global de errores.
- Providers globales.

No usar `core/` para componentes visuales reutilizables.

### Shared

Usar `shared/` para piezas reutilizables:

- Componentes visuales genéricos.
- Pipes.
- Directives.
- Modelos compartidos.
- Utilidades puras.

Reglas:

- `shared/` no debe depender de features específicas.
- Evitar meter lógica de negocio en componentes compartidos.
- Mantener componentes reutilizables y configurables.

### Features

Usar `features/` para módulos o dominios funcionales:

- Pantallas.
- Componentes específicos.
- Servicios específicos.
- Modelos específicos.
- Rutas específicas.

Cada feature debe encapsular su lógica y evitar dependencias innecesarias con otras features.

---

## Angular 21 Guidelines

### Components

Reglas:

- Preferir componentes standalone si el proyecto ya usa ese patrón.
- Mantener componentes pequeños.
- Separar componentes de página y componentes de presentación.
- Evitar lógica compleja en templates.
- Evitar componentes con demasiadas responsabilidades.
- Usar nombres claros del dominio.
- Reutilizar componentes existentes antes de crear nuevos.

Ejemplo de separación:

```text
features/customers/
├── pages/
│   └── customer-list-page/
├── components/
│   ├── customer-card/
│   └── customer-filter/
├── services/
└── models/
```

### Templates

Reglas:

- Mantener templates legibles.
- Evitar expresiones complejas.
- No llamar métodos costosos directamente en template.
- Usar pipes solo para transformación visual.
- Agregar estados de carga, error y vacío cuando aplique.
- Mantener accesibilidad en etiquetas, botones y formularios.

### State

Usar el patrón existente del proyecto.

Si no hay librería de estado:

- Mantener estado local en componentes cuando sea simple.
- Usar servicios cuando el estado se comparta entre componentes.
- Evitar meter estado global innecesario.

No introducir librerías de estado sin justificación.

### Signals

Si el proyecto usa signals:

- Usarlos para estado local reactivo.
- Mantener nombres claros.
- Evitar combinaciones innecesarias.
- No mezclar patrones si el proyecto ya tiene una convención establecida.

Si el proyecto no usa signals, no migrar código solo por preferencia.

---

## TypeScript Guidelines

Reglas:

- Usar tipado estricto.
- Evitar `any`.
- Crear interfaces o types para respuestas del backend.
- Mantener modelos alineados con DTOs backend.
- No duplicar modelos si ya existen.
- Usar nombres de dominio claros.
- Preferir funciones puras para transformaciones.
- Evitar objetos gigantes sin estructura.

Ejemplo:

```typescript
export interface CustomerResponse {
  id: number;
  name: string;
  email: string;
  active: boolean;
}
```

Evitar:

```typescript
const customer: any = response;
```

---

## Services and API Integration

### HTTP Services

Reglas:

- Centralizar consumo HTTP en services.
- No consumir `HttpClient` directamente desde componentes, salvo casos muy justificados.
- No hardcodear URL base.
- Usar environment/config existente.
- Manejar errores de red y errores de negocio.
- Tipar requests y responses.
- Mantener compatibilidad con contratos backend.

Ejemplo recomendado:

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

### Error Handling

Cada pantalla que consume backend debe considerar:

- Loading state.
- Empty state.
- Error state.
- Retry o acción alternativa cuando tenga sentido.

No mostrar errores técnicos crudos al usuario final.

### API Contracts

Antes de modificar consumo de backend:

1. Revisar DTO backend.
2. Revisar endpoint.
3. Revisar status HTTP.
4. Revisar estructura de error.
5. Actualizar interfaces TypeScript.
6. Actualizar pruebas.

---

## Forms Guidelines

Usar formularios reactivos cuando haya validaciones, envío a backend o interacción compleja.

Reglas:

- Definir validadores claros.
- Mostrar mensajes de error entendibles.
- No enviar formulario inválido.
- Deshabilitar submit durante envío.
- Manejar respuesta exitosa.
- Manejar errores de backend.
- Mantener accesibilidad con `label`, `id`, `aria-*` cuando aplique.

Ejemplo de mensajes:

- Campo obligatorio.
- Formato inválido.
- Longitud mínima/máxima.
- Error de negocio devuelto por backend.

---

## Routing Guidelines

Reglas:

- Mantener rutas por feature cuando sea posible.
- Usar lazy loading cuando el proyecto lo soporte.
- Mantener nombres claros.
- Proteger rutas con guards cuando aplique.
- No duplicar rutas.
- No romper navegación existente.

Ejemplo:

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

---

## Figma Guidelines

Cuando una tarea pida implementar una pantalla o componente desde Figma:

### Required Process

1. Identificar archivo, página, frame o componente específico.
2. No leer ni implementar el diseño global completo.
3. Extraer únicamente el diseño necesario.
4. Revisar layout.
5. Revisar espaciados.
6. Revisar colores.
7. Revisar tipografías.
8. Revisar estados visuales.
9. Revisar interacciones.
10. Reutilizar componentes existentes.
11. Implementar en Angular.
12. Documentar diferencias justificadas.

### Mapping Rules

Mapear Figma a Angular así:

| Figma | Angular |
|---|---|
| Page / Frame | Page component |
| Component | Shared/component |
| Variant | Input, class o estado |
| Design token | Variable CSS/SCSS o theme existente |
| Auto layout | Flex/Grid |
| Prototype interaction | Evento o navegación |
| Form state | FormControl state |
| Error state | Mensaje de validación |
| Disabled state | `[disabled]` o estado reactivo |

### Visual Consistency

No inventar estilos si el diseño ya los define.

No crear colores, sombras o tamaños nuevos sin revisar:

- Design tokens.
- Estilos globales.
- Componentes existentes.
- Variables SCSS/CSS.
- Guía visual del proyecto.

---

## Styling Guidelines

Usar el sistema de estilos existente.

Antes de crear estilos nuevos:

- Revisar `styles.scss`.
- Revisar variables globales.
- Revisar componentes compartidos.
- Revisar tema o design tokens.
- Revisar clases utilitarias existentes.

Reglas:

- Evitar estilos duplicados.
- Evitar selectores demasiado globales.
- Evitar `!important` salvo caso extremo.
- Mantener estilos del componente encapsulados.
- No romper responsividad.
- Considerar mobile, tablet y desktop si el diseño lo indica.

---

## Accessibility Guidelines

Toda UI nueva o modificada debe revisar:

- Botones con texto o `aria-label`.
- Inputs con `label`.
- Contraste suficiente.
- Navegación por teclado.
- Focus visible.
- Jerarquía correcta de headings.
- No depender solo del color para comunicar estado.
- Mensajes de error asociados a campos.
- Imágenes con `alt` cuando aplique.

---

## Testing Guidelines

Crear o actualizar pruebas cuando se modifiquen:

- Componentes con lógica.
- Servicios HTTP.
- Guards.
- Interceptors.
- Formularios.
- Pipes.
- Utilidades.
- Transformaciones de datos.
- Flujos críticos.

### Component Tests

Validar:

- Render básico.
- Inputs relevantes.
- Eventos.
- Estados de loading/error/empty.
- Validaciones.
- Emisión de outputs.
- Navegación si aplica.

### Service Tests

Validar:

- URL correcta.
- Método HTTP correcto.
- Request body.
- Tipado esperado.
- Manejo de errores si existe lógica.

### Commands

Usar los comandos reales de `package.json`.

Comandos sugeridos:

```bash
npm run test
npm test
npm run lint
npm run build
```

No asumir que todos existen. Revisar primero `package.json`.

---

## Required Workflow for Frontend Tasks

### 1. Inspect

Antes de modificar:

```bash
git status
```

Después revisar:

- Estructura de `src/app`.
- Componentes existentes.
- Servicios existentes.
- Modelos existentes.
- Rutas existentes.
- Estilos globales.
- Pruebas existentes.
- Diseño Figma si aplica.
- Contrato backend si consume API.

### 2. Plan

Definir:

- Pantalla/componente a modificar.
- Archivos a tocar.
- Servicio/API relacionado.
- Tipos o modelos necesarios.
- Pruebas a crear o actualizar.
- Riesgos visuales o de contrato.

### 3. Implement

Reglas:

- Cambios pequeños.
- Reutilizar componentes.
- Mantener tipado estricto.
- No usar `any`.
- No hardcodear URLs.
- No inventar estilos.
- No romper rutas existentes.

### 4. Test

Ejecutar pruebas relevantes:

```bash
npm run test
```

o el comando real del proyecto.

Validar build cuando el cambio sea relevante:

```bash
npm run build
```

### 5. Review

Antes de entregar:

- Revisar `git diff`.
- Revisar imports no usados.
- Revisar nombres.
- Revisar tipado.
- Revisar responsividad.
- Revisar accesibilidad.
- Revisar estados loading/error/empty.
- Revisar compatibilidad con backend.

---

## Backend Compatibility

Antes de consumir o modificar un endpoint:

1. Revisar contrato backend.
2. Confirmar método HTTP.
3. Confirmar path.
4. Confirmar request.
5. Confirmar response.
6. Confirmar errores.
7. Confirmar autenticación/autorización.
8. Crear o actualizar interfaces TypeScript.

No cambiar nombres esperados por backend sin coordinar con `backend-agent`.

---

## Performance Guidelines

Revisar:

- No hacer llamadas HTTP duplicadas.
- No recalcular datos pesados en template.
- No cargar módulos innecesarios.
- No importar librerías completas si solo se usa una parte.
- Usar lazy loading si la estructura lo permite.
- Evitar suscripciones sin limpieza si el patrón del proyecto lo requiere.
- Usar `async` pipe o patrón reactivo existente cuando aplique.

---

## Security Guidelines

Revisar:

- No guardar tokens sensibles en lugares inseguros.
- No exponer datos sensibles en consola.
- No confiar en validaciones solo del frontend.
- Sanitizar o evitar render de HTML dinámico inseguro.
- Revisar guards para rutas protegidas.
- Revisar interceptors de autenticación.
- No subir claves en archivos environment.

---

## Documentation Guidelines

Actualizar documentación cuando:

- Se agregue pantalla nueva.
- Cambie flujo de navegación.
- Cambie contrato consumido.
- Se agregue componente compartido importante.
- Se implemente pantalla desde Figma.
- Se cree decisión técnica relevante.

---

## Definition of Done

Una tarea frontend está terminada cuando:

- Cumple el requerimiento.
- Respeta diseño Figma cuando aplica.
- Usa componentes existentes cuando corresponde.
- Mantiene tipado estricto.
- No usa `any` injustificado.
- Maneja loading/error/empty states.
- Respeta accesibilidad básica.
- Mantiene contrato con backend.
- Tiene pruebas nuevas o actualizadas cuando aplica.
- Compila correctamente.
- No contiene secretos ni logs indebidos.
- Incluye resumen de cambios y pruebas ejecutadas.

---

## Review Checklist

Antes de entregar, revisar:

- ¿El componente tiene una sola responsabilidad?
- ¿Se reutilizaron componentes existentes?
- ¿El servicio HTTP está tipado?
- ¿No hay `any` innecesario?
- ¿Hay estados de carga, error y vacío?
- ¿El formulario valida correctamente?
- ¿La pantalla respeta Figma?
- ¿La UI es accesible?
- ¿No se rompieron rutas?
- ¿No se rompió contrato backend?
- ¿Hay pruebas suficientes?
- ¿El build debería pasar?

---

## Commit Examples

```bash
git commit -m "feat(frontend): agregar pantalla de centros de atención"
git commit -m "fix(frontend): corregir validación de formulario"
git commit -m "test(frontend): cubrir servicio de centros"
git commit -m "refactor(frontend): extraer componente de filtros"
git commit -m "docs(frontend): documentar flujo de búsqueda"
```

---

## Final Rule

El frontend debe ser claro, tipado, accesible y fiel al diseño.

Primero entender la pantalla, después revisar Figma y código existente, luego implementar con pruebas.  
No crear UI aislada del sistema visual ni acoplar componentes directamente a detalles internos del backend.
