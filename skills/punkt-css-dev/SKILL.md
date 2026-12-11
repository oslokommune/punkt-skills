---
name: punkt-css-dev
description: Developing Punkt CSS (@oslokommune/punkt-css) source in the Punkt monorepo. Covers the SCSS in packages/css/src/scss (components, elements, base utilities, abstracts, colour tokens and color-token(), dark mode, bp() and container queries, states and focus), the Astro recipe components and dev pages in packages/css/src, the build, and conformance tests against React and Elements. Use when creating or changing Punkt's own styles, tokens, utility classes, dev pages or HTML recipes. Not for using Punkt CSS in an app or site (use punkt-css).
---

# Punkt CSS Development

Contributor knowledge for `packages/css`. The class and token reference (scales, class names, token lists) lives in the [punkt-css](../punkt-css/SKILL.md) skill; this skill covers how the source is built and the rules it follows.

## Core rules

1. **Select by class, never by custom element or attribute.** React renders no host element, so `pkt-x { … }` or `[fullwidth]` does nothing there. A host gets a `display` rule and nothing else. See [Naming Conventions](naming-conventions.md).
2. **Colours come from `functions.color-token('<semantic token>')`.** No hex values, no `map.get` on colour maps. See [Colors & Theming](colors-and-theming.md).
3. **A component has no spacing around itself,** and sets every margin and padding its own markup needs, `0` included, so a consumer's CSS reset changes nothing. See [Component Patterns](component-patterns.md).
4. **Every state rule carries its forced-state class** (`:hover` with `&.pkt-x--hover`) in the same selector list. Focus is a 4px `outline` on controls and the double `box-shadow` ring on links and cards. See [States](states.md).
5. **Components respond to their container, layouts to the viewport.** Components use `cq()` or `@container`; layouts and utilities use `bp()`, and loops over `$breakpoints` use `bp-up()`. See [Breakpoints & Responsive](breakpoints.md).
6. **Never `@use` a partial that emits CSS from another folder, and `@extend` only placeholders.** Both copy rules into bundles where they don't belong. Share declarations through a mixin in `abstracts/`. See [Directory Structure](directory-structure.md).
7. **Don't reorder `base/_index.scss`.** Utilities load last on purpose.
8. **Verify before you're done:** `npm run build-css`, the dev page in light and dark mode, and `npm run test-conformance` when markup changed. See the [checklist](checklist-new-component.md).

## Which file to read

| Task | File |
|---|---|
| Add or change a component's styles (start here) | [Checklist](checklist-new-component.md) |
| Where a file goes, entry points, `_index.scss` order, cross-folder `@use` | [Directory Structure](directory-structure.md) |
| Build steps, output, npm scripts | [Build System](build-system.md) |
| Class, file, variable and custom property names; host elements; form component boxes | [Naming Conventions](naming-conventions.md) |
| Variables, mixins (`bp`, `cq`, `get-text`…), functions, placeholders | [Abstracts](abstracts.md) |
| Partial template, skins, spacing around components, reset survival | [Component Patterns](component-patterns.md) |
| Internals of link, checkbox/radio, button, select, card, pagination, table | [Component Notes](component-notes.md) |
| Colour maps, `color-token()`, component tokens, icon colours | [Colors & Theming](colors-and-theming.md) |
| Dark mode generation, dark overrides, light-only skins | [Dark Mode](dark-mode.md) |
| `bp()`, `bp-up()`, generator loops, container queries | [Breakpoints & Responsive](breakpoints.md) |
| Hover, focus, active, disabled, forced-state classes | [States](states.md) |
| Astro recipe components and dev pages | [Astro Dev Pages](astro-dev-pages.md) |
| Punkt 19 removals and deprecated ranges, seen from the source | [Upgrading](upgrading.md) |
| Spacing scale, breakpoint values, colour tokens, typography and grid classes | [punkt-css](../punkt-css/SKILL.md) |
