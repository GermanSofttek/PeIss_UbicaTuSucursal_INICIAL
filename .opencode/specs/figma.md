# Figma Specification

## Purpose

This document defines the project-wide standards for using Figma as a source of truth for frontend UI work.

It applies to:

* Angular 21 UI implementation in `frontend/`.
* Figma-driven screens, components, states, and interactions.
* Figma Dev MCP usage.
* UI-to-API data mapping.
* Styling, layout, responsive behavior, and accessibility.
* Review of visual implementation.
* OpenCode-generated UI changes.

This file is a project specification.
It defines how Figma should be interpreted and translated into maintainable Angular code.

For tactical Figma implementation work, use:

```text id="ox2sd1"
.opencode/skills/figma-ui/SKILL.md
```

---

## Required Tool

When UI work is based on Figma, use:

```text id="gs6lp5"
Figma Dev MCP
```

Do not guess Figma details if the design can be read through the MCP.

The Figma source must be identified as precisely as possible:

```text id="k0cuaw"
Figma file:
Page:
Frame:
Node ID:
Component:
Variant:
Relevant prototype behavior:
```

If the exact target is unknown, inspect the available Figma structure and identify the most likely frame/page before implementing.

---

## Core Principles

### 1. Figma Is the UI Reference, Not the Code Architecture

Figma defines:

* Visual structure.
* Copy.
* Layout intent.
* Component states.
* Variants.
* Interactions.
* Design tokens.
* Spacing and hierarchy.

Figma does not automatically define:

* Angular folder structure.
* Component boundaries.
* Service boundaries.
* API contracts.
* State management architecture.
* Test strategy.

Translate Figma into Angular intentionally.

---

### 2. Do Not Copy Figma Layers Blindly

Do not create one Angular component for every Figma layer.

Bad:

```text id="c0zzxw"
Frame123Component
Group456Component
Rectangle789Component
VectorWrapperComponent
```

Good:

```text id="z4it8r"
branch-locator-page.component.ts
branch-search-form.component.ts
branch-results-list.component.ts
branch-card.component.ts
```

Angular components should represent meaningful UI or behavior.

---

### 3. Preserve User-Visible Intent

Implementation should preserve:

```text id="p8vzno"
Main layout
Visual hierarchy
Important copy
Buttons and actions
Forms and fields
Empty/loading/error states
Component variants
Responsive intent
Accessibility intent
```

Pixel-perfect implementation is less important than maintainable, accurate, usable UI.

---

### 4. Existing Project Patterns Win

Before implementing a Figma design, inspect existing frontend patterns:

```text id="leixv9"
frontend/src/app/
frontend/src/app/shared/
frontend/src/app/features/
existing components
existing styles
existing form patterns
existing routing patterns
existing tests
```

Reuse existing components, tokens, utilities, and patterns when appropriate.

Do not introduce a new design system if one already exists.

---

## Figma-to-Angular Mapping

Use this mapping as the default interpretation:

| Figma Concept            | Angular Interpretation                     |
| ------------------------ | ------------------------------------------ |
| Page / large frame       | Page component                             |
| Section                  | Feature component                          |
| Reusable Figma component | Angular reusable component                 |
| Figma variant            | Component input, state, or literal union   |
| Prototype link           | Angular route/navigation                   |
| Auto layout              | Flexbox/Grid                               |
| Design token             | CSS variable / SCSS variable / theme token |
| Text style               | Typography class/token                     |
| Color style              | Color token                                |
| Icon                     | Existing icon asset/component              |
| Form field               | Angular form control                       |
| List/table               | Typed collection component                 |
| Modal                    | Dialog component                           |
| Overlay                  | Overlay/panel component                    |
| Error state              | Error UI component                         |
| Empty state              | Empty UI component                         |
| Loading state            | Loading UI component                       |

---

## Figma Reading Workflow

For Figma-driven work, follow this process:

```text id="v6xy7p"
1. Identify the exact Figma file/page/frame/node.
2. Use Figma Dev MCP to inspect the target.
3. Extract layout, copy, spacing, typography, colors, icons, assets, states, and interactions.
4. Identify responsive behavior or infer it conservatively.
5. Map Figma elements to Angular components.
6. Check existing frontend components before creating new ones.
7. Identify data required by the UI.
8. Map UI data to TypeScript models and API contracts.
9. Implement maintainable Angular code.
10. Add or update tests for behavior.
11. Document known visual or functional differences.
```

---

## Required Figma Implementation Notes

When implementing a Figma-based screen or component, document:

```text id="uemy9v"
Figma file:
Page:
Frame:
Node ID:
Implemented scope:
Components created/updated:
Existing components reused:
Known differences:
Missing assets:
API/data gaps:
Responsive assumptions:
```

This can be included in the PR description, implementation notes, or relevant documentation.

---

## Component Boundary Rules

Create a page component when the Figma frame represents a routed screen.

Example:

```text id="5f3lxk"
frontend/src/app/features/branches/pages/branch-locator-page/
```

Create feature components for meaningful sections.

Example:

```text id="p4s36z"
branch-search-form
branch-results-list
branch-map-panel
branch-card
```

Create shared components only when reuse is real or strongly expected.

Examples:

```text id="j1db78"
app-loading-state
app-empty-state
app-error-state
app-status-badge
app-confirm-dialog
```

Avoid shared components for one-time Figma sections.

---

## File Naming Standards

Use kebab-case for Angular files.

Good:

```text id="b4fn45"
branch-locator-page.component.ts
branch-search-form.component.ts
branch-results-list.component.ts
branch-card.component.ts
branch.service.ts
branch-response.model.ts
```

Avoid:

```text id="guv9xj"
BranchLocatorPage.ts
FigmaFrameComponent.ts
Frame123Component.ts
NewComponent.ts
```

Names should describe domain and purpose.

---

## Styling Standards

Follow the project’s existing styling approach.

Before adding styles, inspect:

```text id="hkkra7"
global styles
theme variables
design tokens
shared components
CSS/SCSS conventions
component-level styles
```

Rules:

* Prefer existing tokens/classes.
* Avoid hardcoding repeated colors.
* Avoid excessive inline styles.
* Avoid Figma-generated class names.
* Avoid copying raw CSS that is not maintainable.
* Use layout primitives consistently.
* Keep component styles scoped when possible.

---

## Layout Standards

Translate Figma layout into maintainable CSS.

Use:

```text id="u7qd37"
Flexbox
CSS Grid
Project spacing tokens
Responsive breakpoints
Reusable layout components if available
```

Do not use absolute positioning unless the UI genuinely requires it.

Avoid:

```text id="dhc9r9"
position: absolute;
left: 137px;
top: 284px;
width: 423px;
height: 91px;
```

when a flexible layout would better represent the design.

---

## Responsive Behavior

If Figma provides responsive frames, implement according to those frames.

If Figma does not provide responsive states, infer conservatively:

```text id="1ihni1"
Desktop: match main frame.
Tablet: preserve hierarchy and spacing.
Mobile: stack sections vertically where appropriate.
```

Do not invent a completely different mobile UX unless required.

Responsive implementation must preserve:

* Readability.
* Touch target size.
* Form usability.
* Navigation clarity.
* Important actions.
* Error/loading/empty states.

---

## Typography Standards

Use existing typography tokens/classes when available.

Figma text styles should map to project typography.

Document if:

```text id="5u01qf"
Figma font is unavailable.
Exact weight is not available.
Text style must be approximated.
Copy differs from design.
```

Do not add font files casually.
Do not commit external font files unless the project explicitly requires and licenses them.

---

## Color Standards

Use existing project color tokens where possible.

Rules:

* Do not hardcode every Figma color in component CSS.
* Use theme variables when available.
* Keep color usage accessible.
* Preserve semantic intent: primary, secondary, danger, success, warning, disabled.
* Document any color mismatch.

Avoid creating many one-off color variables unless needed.

---

## Icons and Assets

Before adding assets, inspect existing assets.

Check:

```text id="hlcpg2"
frontend/src/assets/
shared icon components
existing icon library
Figma exported assets
```

Rules:

* Reuse existing icons when possible.
* Export only necessary assets.
* Name assets clearly.
* Optimize asset size where appropriate.
* Do not commit unused exports.
* Do not use screenshots as UI unless explicitly required.
* Do not embed sensitive Figma screenshots.

---

## Forms From Figma

When Figma includes a form, implementation must define:

```text id="i1yb23"
Form controls
Labels
Placeholders
Validation rules
Required fields
Disabled states
Error messages
Submit behavior
Loading/saving behavior
Backend validation mapping
```

Angular forms should be typed where possible.

Frontend validation must align with backend validation when practical.

Backend remains authoritative.

---

## States Required for UI

For each Figma-driven screen, consider states:

```text id="iuy7ln"
Initial
Loading
Loaded/success
Empty
Error
Validation error
Saving/submitting
Disabled
Unauthorized/forbidden if relevant
Mobile/responsive
```

Do not implement only the perfect loaded state if the screen depends on API data.

---

## UI Data Mapping

When Figma displays data, map each UI field to a model or API field.

Example:

```text id="spzow6"
Figma label: Branch name
API field: name
TypeScript: BranchResponse.name

Figma label: Address
API field: address.fullAddress
TypeScript: BranchResponse.address.fullAddress

Figma label: Distance
API field: distanceKm
TypeScript: BranchResponse.distanceKm
```

If the API does not provide required data, document the gap.

Do not silently fake backend data in production code.

---

## API Contract Alignment

Figma screens often imply data requirements.

Before implementation, check:

```text id="zx2eqe"
What data does the UI need?
Does backend already provide it?
Does TypeScript model exist?
Does Angular service exist?
Does API contract need to change?
Are loading/error/empty states defined?
```

Use:

```text id="hxygrt"
.opencode/skills/api-contracts/SKILL.md
.opencode/specs/api-contracts.md
```

for data contract work.

---

## Accessibility Standards

Figma implementation must consider accessibility.

Check:

```text id="5r28h3"
Headings
Labels
Button names
Icon-only button labels
Keyboard navigation
Focus states
Color contrast
Error messages
Form associations
Touch targets
```

Do not rely only on visual appearance.

Examples:

```html id="sk67vs"
<label for="email">Email</label>
<input id="email" type="email" />
```

Icon-only buttons need accessible labels.

```html id="khiwy3"
<button type="button" aria-label="Cerrar">
  <app-icon name="close" />
</button>
```

---

## Interaction Standards

Prototype interactions should map to Angular behavior.

Examples:

| Figma Interaction | Angular Implementation                    |
| ----------------- | ----------------------------------------- |
| Click opens page  | Router navigation                         |
| Click opens modal | Dialog state/service                      |
| Toggle variant    | Component state                           |
| Submit form       | Form submit handler                       |
| Search            | Service call with query params            |
| Filter            | Typed filter model                        |
| Select item       | Output event or route                     |
| Back action       | Router/back service as project convention |

Do not ignore prototype interactions if they are part of the required flow.

---

## Map and Geolocation UI

If Figma includes maps or geolocation UI, define:

```text id="aq9sxr"
Map library:
Markers:
User location behavior:
Permission denied state:
Loading state:
No results state:
Distance format:
Search radius:
Fallback behavior:
```

For this project, possible map UI may use a library such as Leaflet if already chosen by architecture.

Do not add a map dependency without architecture and dependency review.

---

## Copy and Text Standards

Use Figma copy when it is part of the design.

However:

* Fix obvious typos only if approved or clearly harmless.
* Keep product/legal copy consistent.
* Do not invent labels if Figma provides them.
* Do not leave placeholder lorem ipsum unless it is truly placeholder.
* Document copy gaps.

---

## Design Tokens

If project tokens exist, use them.

Token categories:

```text id="szyj0y"
color
spacing
typography
radius
shadow
z-index
breakpoints
```

If tokens do not exist, avoid creating a full token system for one screen.

Add small, local styles unless reuse is real.

---

## Figma Variants

Figma variants should map to typed inputs or state.

Example:

```typescript id="wqj290"
export type ButtonVariant = 'primary' | 'secondary' | 'danger';
```

or:

```typescript id="y68p5q"
@Input({ required: true }) variant: ButtonVariant = 'primary';
```

Do not use free-form strings for known variants.

Bad:

```typescript id="8w6z3e"
@Input() variant: string = 'primary';
```

Good:

```typescript id="us8dqo"
type StatusBadgeVariant = 'success' | 'warning' | 'danger' | 'neutral';
```

---

## Testing Figma-Driven UI

Tests should verify behavior, not pixel-perfect appearance.

Test:

```text id="wt7wqq"
Key copy appears
Controls render
Buttons trigger expected actions
Forms validate
Loading state appears
Empty state appears
Error state appears
Angular service is called correctly
Accessible labels exist
```

Do not create brittle tests for exact pixel values.

Use:

```text id="ot6d7p"
.opencode/skills/angular-testing/SKILL.md
```

---

## Review Checklist

Before approving Figma-driven UI, check:

```text id="tem1fa"
Figma source:
- File/page/frame/node identified.
- Figma Dev MCP used.
- Scope is clear.

Angular architecture:
- Page/component boundaries make sense.
- Existing components reused.
- Shared components not created prematurely.
- Services/models are typed.

Visual fidelity:
- Layout intent preserved.
- Typography reasonably matched.
- Colors/tokens aligned.
- Spacing hierarchy preserved.
- Icons/assets correct.

Behavior:
- Interactions implemented.
- Forms work.
- Loading/error/empty states handled.
- API data mapped.

Responsive:
- Desktop works.
- Mobile/tablet behavior considered.
- Important actions remain usable.

Accessibility:
- Labels exist.
- Buttons have names.
- Focus/keyboard behavior considered.
- Error messages are readable.

Testing:
- User-visible behavior covered.
- HTTP/API behavior covered if relevant.

Documentation:
- Known differences documented.
- Missing assets/data gaps documented.
```

---

## Common Anti-Patterns

Avoid:

* Implementing from memory instead of Figma Dev MCP.
* Creating one component per Figma layer.
* Copying raw Figma CSS blindly.
* Ignoring existing project components.
* Moving one-time UI into `shared/`.
* Using `any` for Figma-driven data.
* Hardcoding backend data.
* Ignoring loading/error/empty states.
* Ignoring accessibility labels.
* Ignoring responsive behavior.
* Adding icon/image assets without checking existing ones.
* Adding design tokens for a single use.
* Adding a UI dependency without review.
* Implementing only the static design with no behavior.
* Saying “based on Figma” without identifying file/page/frame.
* Ignoring API gaps implied by the UI.

---

## Output Expectations

When Figma-driven UI work is completed, summarize:

```text id="qenpfd"
Summary
- What UI was implemented or reviewed.

Figma Source
- File:
- Page:
- Frame:
- Node ID:
- MCP used: Figma Dev MCP

Angular Implementation
- Pages:
- Components:
- Services:
- Models:
- Routes:

Data/API Mapping
- Required fields:
- API contracts affected:
- Gaps:

Visual Notes
- Matched:
- Known differences:
- Missing assets:

States Covered
- Loading:
- Empty:
- Error:
- Validation:
- Responsive:

Accessibility
- Labels:
- Buttons:
- Keyboard/focus notes:

Validation
- Tests/build commands run:
- If not run, explain why.

Risk
- Low/Medium/High and why.

Suggested Commit
- feat(frontend): implement <screen> from figma
- refactor(frontend): align <component> with figma
- docs(figma): document <screen> implementation notes
```

---

## Final Rule

Figma is the design source, but Angular is the product implementation.

Translate the design faithfully enough to preserve user intent, but structure the code so it remains typed, reusable where appropriate, accessible, testable, and maintainable.
