---
name: punkt-react-dev
description: Developing the source of Punkt's React components (@oslokommune/punkt-react, Pkt* components) in packages/react of the Punkt monorepo. The package is pure React with no Lit dependency. Covers the component template with forwardRef, shared-types defaults, 'use client' and server rendering, hooks, compound components and option groups, Vitest tests with SSR, hydration and tree-shaking checks, dev pages, conformance with Elements, and the checklist for adding a new component. Use when adding a new component, fixing a bug or writing tests in packages/react/src, or keeping React and Elements in parity. Not for using Punkt components in an app (use punkt-components).
---

# Punkt React Development

Conventions and gotchas for changing the React components in `packages/react/`. Repo-wide naming, path aliases and commands are in the root `.claude/CLAUDE.md`. Rules shared with Elements are in [cross-framework.md](../punkt-elements-dev/cross-framework.md) in the punkt-elements-dev skill.

## Core rules

1. **Pure React.** No `lit`, `@lit/react` or `@oslokommune/punkt-elements` in the package, and never wrap a web component.
2. **React and Elements render the same markup and behave alike.** A change to rendered DOM needs the Elements counterpart and a green `npm run test-conformance` ([cross-framework.md](../punkt-elements-dev/cross-framework.md#conformance-and-html-recipes)).
3. **Defaults and value lists come from `shared-types`** (`size = BUTTON_DEFAULTS.size`). Never write a default as a literal.
4. **`forwardRef` with `displayName`**, because the package supports React 18 ([component-implementation-rules.md](component-implementation-rules.md#required-patterns)).
5. **Server rendering:** add `'use client'` to every module that uses hooks, context, event handlers or browser APIs, and never read `window` or `document` during render ([component-implementation-rules.md](component-implementation-rules.md#server-rendering)).
6. **UI text comes from `usePktStrings()`.** Components contain no Norwegian string literals.
7. **Style with Punkt CSS classes only.** No inline styles, and no CSS files in component directories.
8. **Finish with the validation loop** in [checklists.md](checklists.md#before-you-finish).

## Which file to read

| Task | File |
| --- | --- |
| Add a new component | [checklists.md](checklists.md), then [component-implementation-rules.md](component-implementation-rules.md) |
| Validate any change before finishing | [checklists.md](checklists.md#before-you-finish) |
| Component template, refs, exports, `'use client'`, server rendering | [component-implementation-rules.md](component-implementation-rules.md) |
| Parent-child context, `PktRadioGroup`, `PktCheckboxGroup` | [compound-components.md](compound-components.md) |
| Shared hooks: ids, element width, scroll lock, form owner, popups, strings | [hooks.md](hooks.md) |
| Unit tests, SSR and hydration tests, Server Component guard, tree-shaking | [testing.md](testing.md) |
| Dev pages in `src/routes/` | [dev-pages.md](dev-pages.md) |
| Build output, lint, Prettier | [build-and-lint.md](build-and-lint.md) |
| Specs, shared-types, strings, aria-describedby, form owner, dropdowns, option groups, conformance | [cross-framework.md](../punkt-elements-dev/cross-framework.md) |
