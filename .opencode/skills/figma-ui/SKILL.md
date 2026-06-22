# Figma UI Skill

## Purpose

Use this skill when implementing, reviewing, or refining UI based on Figma designs.

This project uses:

* Figma as the source of truth for UI design.
* `Figma Dev MCP` as the MCP server for reading Figma designs.
* Angular 21 for frontend implementation.
* TypeScript for typed frontend models.
* Spring Boot backend APIs when UI consumes data.

This skill defines how Figma designs should be inspected, interpreted, scoped, translated, and implemented in Angular.

Do not implement UI from memory.
Do not guess the design.
Do not read or implement the whole Figma file when the task asks for one screen, page, frame, or component.

---

## When to Use This Skill

Invoke this skill before:

* Reading a Figma design.
* Implementing UI from Figma.
* Updating an Angular screen to match Figma.
* Creating a component from a Figma component.
* Translating Figma layout into HTML/CSS/SCSS.
* Extracting typography, spacing, colors, or variants.
* Implementing responsive states from Figma.
* Reviewing UI fidelity.
* Comparing Angular implementation against Figma.
* Creating reusable Angular components from Figma.
* Mapping Figma prototype flows to Angular routes.
* Writing notes about UI differences.

---

## Related Skills

Use with:

| Task                   | Additional Skills                                 |
| ---------------------- | ------------------------------------------------- |
| Angular implementation | `angular-21`                                      |
| TypeScript typing      | `typescript`                                      |
| API consumption        | `api-contracts`                                   |
| Frontend tests         | `angular-testing`                                 |
| Accessibility review   | `angular-21`, `security` if sensitive data exists |
| Architecture decision  | `architecture`                                    |
| Documentation          | `docs`                                            |

---

## Required MCP Server

This project uses:

```text
Figma Dev MCP
```

The agent must use this MCP server when the task requires reading Figma designs.

Do not pretend to have inspected Figma if the MCP was not used.

When a Figma design is required, identify the exact target:

```text
Figma file:
Page:
Frame:
Component:
Variant:
Node ID:
URL:
```

If the user gives only a broad Figma file, inspect only the requested area or ask the orchestrator for the exact page/frame if needed.

---

## Core Principles

### 1. Figma Is the UI Source of Truth

When Figma is provided, the implementation should follow it.

Respect:

* Layout.
* Spacing.
* Typography.
* Colors.
* Sizing.
* Alignment.
* States.
* Variants.
* Components.
* Icons.
* Images.
* Responsive behavior.
* Prototype interactions.

Do not invent visual decisions unless Figma is incomplete.

If assumptions are necessary, document them.

---

### 2. Scope Must Be Exact

If the task says:

```text
Implement the login screen
```

Do not implement:

* Dashboard.
* Header redesign.
* Global theme redesign.
* Other pages in the same Figma file.
* All Figma components.
* Unrequested flows.

The correct process is:

```text
Requested screen -> exact Figma node -> Angular implementation -> review
```

---

### 3. Read Specific Figma Targets

A Figma file may contain many pages, flows, experiments, drafts, or deprecated screens.

Always identify:

* File.
* Page.
* Frame.
* Component.
* Variant.
* Node ID when available.

Prefer node-specific extraction over broad file extraction.

---

### 4. Translate Design Into Existing Angular Patterns

Do not blindly generate new components.

Before implementing, inspect:

* Existing Angular components.
* Existing shared components.
* Existing feature structure.
* Existing styles.
* Existing tokens.
* Existing routes.
* Existing form patterns.
* Existing API services.
* Existing responsive conventions.

Use the project’s conventions first.

---

## Figma Reading Workflow

### Step 1: Identify the Requested UI

Clarify internally:

```text
What exact screen/component/flow is requested?
Is this a page, modal, card, form, table, map, dashboard, or reusable component?
Does it already exist in Angular?
Does it consume backend data?
Does it require routing?
Does it require form validation?
Does it require states?
```

---

### Step 2: Locate the Exact Figma Target

Use `Figma Dev MCP` to locate the specific design.

Collect:

```text
File:
Page:
Frame:
Node ID:
Component name:
Variant/state:
Desktop/mobile version:
Prototype link if relevant:
```

Avoid using a random similarly named frame.

If multiple frames are similar, prefer the one that matches:

* The user’s requested page.
* The current app flow.
* The latest design naming.
* The explicit URL/node ID provided by the user.

---

### Step 3: Extract Design Details

Extract the practical implementation details:

```text
Layout:
- Container width
- Grid/flex behavior
- Alignment
- Spacing
- Padding
- Gap

Typography:
- Font family
- Font size
- Font weight
- Line height
- Letter spacing

Colors:
- Background
- Text
- Borders
- Icons
- States

Components:
- Buttons
- Inputs
- Cards
- Tables
- Modals
- Navigation
- Maps
- Lists

States:
- Default
- Hover
- Active
- Disabled
- Loading
- Error
- Empty
- Success

Responsive:
- Desktop
- Tablet
- Mobile
- Breakpoints if visible

Interactions:
- Click actions
- Navigation
- Form submit
- Modal open/close
- Filters
- Search
- Pagination
```

---

### Step 4: Map Figma to Angular

Map design elements into implementation units.

| Figma Element     | Angular Implementation                         |
| ----------------- | ---------------------------------------------- |
| Page/frame        | Page component                                 |
| Section/group     | Feature component                              |
| Figma component   | Angular component                              |
| Component variant | Input, state, CSS class, or union type         |
| Auto layout       | Flexbox or CSS Grid                            |
| Design token      | CSS/SCSS variable                              |
| Prototype link    | Angular route/navigation                       |
| Form              | Reactive form or existing project form pattern |
| Error state       | Validation state/error component               |
| Table/list        | Typed component with data input                |
| Icon              | Existing icon system or optimized asset        |
| Image             | Asset with correct alt handling                |
| Overlay/modal     | Existing modal/dialog pattern                  |
| Map               | Existing map component/library pattern         |

---

### Step 5: Check Existing Frontend Before Creating New UI

Before creating new components, search for:

```text
Similar screen
Similar component
Button component
Input component
Card component
Modal component
Table component
Map component
Empty state
Error state
Loading state
Typography tokens
Color tokens
Spacing variables
```

Reuse first.
Create new components only when existing ones do not fit.

---

## Angular Implementation Rules

### Component Placement

Use the correct folder based on scope.

Feature page:

```text
frontend/src/app/features/<feature>/pages/<page-name>/
```

Feature component:

```text
frontend/src/app/features/<feature>/components/<component-name>/
```

Reusable component:

```text
frontend/src/app/shared/components/<component-name>/
```

Feature model:

```text
frontend/src/app/features/<feature>/models/
```

Feature service:

```text
frontend/src/app/features/<feature>/services/
```

Do not place feature-specific components in `shared/` unless they are truly reusable.

---

### Page Components

Use page components for:

* Route-level screens.
* Data loading.
* Page-level state.
* Navigation.
* Composition of smaller components.

Example:

```text
branch-locator-page
customer-list-page
login-page
profile-page
```

Page components may talk to services.
Presentation components should not call backend APIs directly unless existing project patterns allow it.

---

### Presentation Components

Use presentation components for:

* Cards.
* List items.
* Buttons if custom.
* Filter panels.
* Search bars.
* Form sections.
* Result rows.
* Empty states.
* Error states.

Presentation components should:

* Receive typed inputs.
* Emit typed outputs.
* Avoid backend service calls.
* Avoid route-specific logic.
* Stay easy to test.

---

## TypeScript Rules for Figma Variants

When Figma has variants, model them with literal unions.

Example:

```typescript
export type ButtonVariant = 'primary' | 'secondary' | 'danger';
export type ButtonSize = 'small' | 'medium' | 'large';
```

Use config maps for classes:

```typescript
const buttonClasses = {
  primary: 'button--primary',
  secondary: 'button--secondary',
  danger: 'button--danger',
} satisfies Record<ButtonVariant, string>;
```

Do not use free-form strings for known Figma variants.

Bad:

```typescript
variant: string;
```

Good:

```typescript
variant: ButtonVariant;
```

---

## Styling Rules

Follow the project’s existing styling system.

Before adding styles, inspect:

```text
frontend/src/styles.scss
frontend/src/app/shared/
frontend/src/app/features/
theme files
design tokens
CSS variables
SCSS variables
utility classes
```

Rules:

* Reuse existing tokens.
* Prefer component-scoped styles.
* Avoid unnecessary global styles.
* Avoid `!important`.
* Avoid duplicate colors.
* Avoid duplicate typography definitions.
* Avoid copying Figma CSS blindly if it conflicts with project conventions.
* Preserve responsive behavior.
* Keep styles readable.

---

## Layout Translation

### Figma Auto Layout to CSS

Figma Auto Layout usually maps to:

```css
display: flex;
```

Use:

```css
gap
padding
align-items
justify-content
flex-direction
```

when matching Figma layout.

### Grid Layout

Use CSS Grid when layout is truly grid-based:

```css
display: grid;
grid-template-columns: repeat(...);
gap: ...;
```

Do not force everything into flexbox if the design is clearly grid-based.

---

## Typography

Use project typography tokens if available.

Check for:

* Global font family.
* Heading styles.
* Text utility classes.
* CSS variables.
* SCSS mixins.
* Existing typography components.

Do not hardcode typography repeatedly.

If the Figma font is not available in the project, do not add font files casually.
Document the mismatch and use the closest project-approved typography.

Never include or expose font files unless the project already owns and tracks them.

---

## Colors

Use existing color tokens where possible.

Preferred:

```scss
color: var(--color-text-primary);
background: var(--color-surface);
```

or existing SCSS variables/mixins.

Avoid hardcoding repeated hex values:

```scss
color: #1a1a1a;
```

Hardcoded colors are acceptable only if:

* No token exists.
* The value is local and temporary.
* The design explicitly requires it.
* The difference is documented.

---

## Spacing

Use existing spacing scale where possible.

Examples:

```scss
gap: var(--spacing-4);
padding: var(--spacing-6);
```

or existing SCSS variables.

Avoid arbitrary pixel values everywhere.

If Figma uses values outside the project scale, choose the closest project spacing token unless exact fidelity is required.

---

## Icons

Before exporting icons from Figma, check:

* Existing icon library.
* Existing SVG assets.
* Existing icon component.
* Existing design system icons.

Rules:

* Reuse existing icons when equivalent.
* Do not duplicate icons.
* Optimize SVGs.
* Avoid inline SVG duplication if the project has an icon system.
* Add accessible labels for meaningful icons.
* Hide decorative icons from assistive tech when appropriate.

---

## Images and Assets

Before adding assets:

* Confirm the asset is required.
* Confirm it is not already present.
* Optimize size.
* Use correct format.
* Use meaningful file names.
* Add `alt` text when meaningful.
* Mark decorative images properly.
* Do not export unnecessary Figma layers.

Asset names should be clear:

```text
branch-map-marker.svg
empty-search-results.svg
login-hero.webp
```

Avoid:

```text
image1.png
Group 123.svg
export-final-copy.svg
```

---

## Responsive Design

Check whether Figma includes multiple breakpoints.

If Figma includes desktop and mobile frames, implement both.

If Figma provides only desktop, make a reasonable responsive version consistent with the project and document the assumption.

Responsive checks:

* Does layout collapse correctly?
* Are buttons usable on mobile?
* Are touch targets large enough?
* Does text wrap correctly?
* Does the map/list/table remain usable?
* Are modals usable on small screens?
* Are scroll areas intentional?

---

## States

For every Figma-driven component or screen, check states:

```text
Default
Hover
Focus
Active
Disabled
Loading
Error
Empty
Success
Selected
Expanded
Collapsed
```

Do not implement only the happy path if Figma includes other states.

If Figma lacks states, implement minimum reasonable states for data-driven UI:

* Loading.
* Error.
* Empty.
* Success/content.

---

## Forms

When implementing forms from Figma:

* Use existing Angular form pattern.
* Prefer reactive forms for non-trivial forms unless project uses another standard.
* Type form values.
* Use validators.
* Show validation messages.
* Disable submit during save.
* Handle backend validation errors.
* Preserve Figma layout and labels.
* Do not submit invalid forms.
* Do not rely only on frontend validation.

Required form details:

```text
Labels
Placeholders
Help text
Error text
Required indicators
Disabled state
Focus state
Submit behavior
Cancel behavior
```

---

## Backend API Integration

If the Figma screen requires data, inspect backend contracts before implementing.

Check:

```text
Endpoint path
HTTP method
Request body
Query params
Response DTO
Error response
Auth requirements
Pagination/filter/sort
```

Do not invent mock-only data unless the user asked for static UI or backend is unavailable.

If backend is not ready, isolate mock data and clearly document it.

---

## Map and Geolocation UI

For map-based designs:

* Check existing map library.
* Check whether project uses Leaflet, Google Maps, or another map solution.
* Keep map component isolated.
* Do not put map logic directly in the page if it can be componentized.
* Handle loading/error states.
* Handle no-results state.
* Handle user location permission denial.
* Keep markers typed.
* Do not hardcode coordinates unless they are design placeholders.
* Respect accessibility for list alternatives when possible.

For this project, if using Leaflet with Angular, keep integration clean and avoid scattering map initialization across unrelated components.

---

## Accessibility

Every Figma implementation must check accessibility.

Checklist:

* Inputs have labels.
* Buttons have accessible names.
* Icon-only buttons have `aria-label`.
* Images have meaningful `alt` or are decorative.
* Headings follow logical order.
* Focus is visible.
* Keyboard navigation works.
* Modals trap focus if applicable.
* Color is not the only status indicator.
* Error messages are connected to fields.
* Interactive elements use semantic HTML.
* Clickable divs are avoided unless properly handled.

Do not treat accessibility as optional.

---

## Figma Fidelity Review

When reviewing implementation against Figma, compare:

```text
Layout
Spacing
Typography
Colors
Icons
Images
Borders
Radius
Shadows
States
Alignment
Responsive behavior
Interactions
Content/copy
```

Classify differences:

```text
Intentional difference
Minor mismatch
Blocking mismatch
Missing state
Missing asset
Missing interaction
```

Document important differences.

---

## Do Not Copy Figma CSS Blindly

Figma-generated CSS can be useful as a reference, but it is not automatically good production code.

Avoid blindly copying:

* Absolute positioning.
* Hardcoded widths everywhere.
* Random layer names.
* Duplicated CSS.
* Non-token colors.
* Unnecessary wrappers.
* Pixel-perfect values that break responsiveness.
* Layouts that ignore existing project styles.

Translate Figma into maintainable Angular + CSS.

---

## Naming Rules

Use clear Angular names based on domain and UI purpose.

Good:

```text
branch-locator-page
branch-search-form
branch-map
branch-result-card
empty-results-state
customer-filter-panel
```

Avoid:

```text
frame-component
figma-card
group-wrapper
component1
new-screen
copy-of-final
```

CSS class names should also be meaningful:

```scss
.branch-result-card {}
.branch-result-card__title {}
.branch-result-card__distance {}
.branch-result-card--selected {}
```

Follow the project’s CSS naming pattern if different.

---

## Copy and Text

Use Figma copy when available.

Do not rewrite labels, headings, button text, or helper text unless:

* The user asks for copy changes.
* The existing application has standardized wording.
* There is a typo and the correction is obvious.
* Accessibility requires clearer text.

If copy differs from Figma, document why.

---

## Design Tokens

If the project has design tokens, use them.

Token candidates:

```text
color
spacing
radius
shadow
font size
font weight
line height
z-index
breakpoints
```

If no tokens exist, avoid creating a full token system unless the task requires it.

For a single screen, use local styles consistent with the app.

For repeated patterns, propose tokens.

---

## Angular Routing From Figma Prototype

If Figma prototype shows navigation:

* Map prototype links to Angular routes.
* Check existing routes.
* Do not invent route names.
* Preserve route guards if needed.
* Keep navigation logic in page/container components.
* Use router links where appropriate.

Example:

```html
<a routerLink="/customers">Customers</a>
```

or:

```typescript
this.router.navigate(['/customers', customer.id]);
```

---

## Component Reuse Decision

Before creating a new component, ask:

```text
Is this UI repeated?
Is there an existing equivalent?
Is it specific to one feature?
Does it need inputs/outputs?
Does it have variants?
Does it have independent behavior?
Would extraction make code clearer?
```

Do not over-componentize tiny one-off markup.

Do not under-componentize repeated or complex UI.

---

## Testing Expectations

For Figma-driven UI, tests should cover behavior, not pixel perfection.

Test:

* Component renders key text.
* Inputs display correctly.
* Outputs emit correctly.
* Form validation works.
* API service is called correctly.
* Loading state appears.
* Error state appears.
* Empty state appears.
* User actions work.
* Conditional states render correctly.

Do not write fragile tests that break because of harmless CSS changes.

---

## Documentation Expectations

When Figma implementation involves important assumptions, document:

```text
Figma file/page/frame
Node ID
Implemented scope
Known differences
Assumptions
Responsive decisions
Missing assets
Backend/API dependency
```

This can go in:

* PR description.
* Implementation summary.
* Feature README if the project uses one.
* Comments only when they prevent future confusion.

---

## Figma-to-Angular Implementation Workflow

Use this workflow:

```text
1. Read the user task.
2. Identify the exact Figma target.
3. Use Figma Dev MCP to inspect only the relevant design.
4. Extract layout, typography, colors, components, states, and interactions.
5. Inspect existing Angular project structure.
6. Decide whether to reuse or create components.
7. Define TypeScript models if data is needed.
8. Implement Angular template.
9. Implement component logic.
10. Implement scoped styles.
11. Connect services/API only if needed.
12. Add loading/error/empty states.
13. Add or update tests.
14. Compare against Figma.
15. Document differences.
```

---

## Reviewer Checklist

Before finishing Figma UI work, check:

* Was `Figma Dev MCP` used?
* Was the exact page/frame/component identified?
* Was only the requested scope implemented?
* Does the layout match?
* Does spacing match or reasonably align with tokens?
* Does typography match or use approved typography?
* Do colors match or use approved tokens?
* Are all relevant states implemented?
* Are interactions implemented?
* Is the UI responsive?
* Are components placed correctly?
* Are existing components reused?
* Are TypeScript types clear?
* Are backend contracts respected?
* Are accessibility basics covered?
* Are tests added or updated?
* Are differences documented?

---

## Common Anti-Patterns

Avoid:

* Implementing the whole Figma file.
* Guessing the design without MCP inspection.
* Ignoring page/frame/node specificity.
* Creating a new component for every Figma layer.
* Copying Figma CSS blindly.
* Using absolute positioning unnecessarily.
* Hardcoding colors everywhere.
* Ignoring existing design tokens.
* Ignoring responsive behavior.
* Ignoring loading/error/empty states.
* Ignoring accessibility.
* Exporting unnecessary assets.
* Duplicating icons.
* Renaming copy without reason.
* Mixing unrelated redesigns into one task.
* Creating shared components before reuse is real.
* Implementing mock data as if it were real backend integration.
* Claiming Figma fidelity without comparison.

---

## Output Expectations

When completing Figma UI work, summarize:

```text
Summary
- What UI was implemented or reviewed.

Figma Source
- File:
- Page:
- Frame/Component:
- Node ID:
- MCP used: Figma Dev MCP

Files Changed
- frontend/...: purpose.

Implementation Notes
- Components created/reused.
- Styles/tokens used.
- Responsive behavior.
- States implemented.

API/Data Notes
- None, mock, or real backend endpoint.

Differences From Figma
- None, or list intentionally.

Validation
- Tests/build commands run.
- If not run, explain why.

Suggested Commit
- feat(frontend): implement <screen> from figma
```

---

## Final Rule

Act like a senior Figma-to-Angular UI engineer.

Your job is not to copy pixels blindly.
Your job is to translate the exact Figma design into maintainable, typed, accessible Angular code that fits the existing project and respects the requested scope.
