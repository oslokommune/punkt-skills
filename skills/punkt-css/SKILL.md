---
name: punkt-css
description: Using Punkt CSS (@oslokommune/punkt-css), Oslo kommune's design system stylesheet, in a project. Covers CDN and SCSS setup, CSP, @layer overrides, pkt- classes and --pkt-color tokens for page layout, grid, typography, colours, spacing, breakpoints, visibility and helper classes, dark mode, and Punkt markup for server-rendered HTML (Twig, PHP, .NET, plain HTML) and the Astro recipe components. Use when building or styling pages with Punkt CSS classes and tokens. Not for changing Punkt CSS source code (use punkt-css-dev).
---

# Punkt CSS

How to use `@oslokommune/punkt-css` in an app or site: setup, `pkt-` classes, CSS custom properties and the optional SCSS helpers.

## Core rules

1. **Load Punkt once.** From the CDN: `<link href="https://punkt-cdn.oslo.kommune.no/20/css/pkt.min.css" rel="stylesheet" />`. If your own CSS overrides Punkt, load `pkt.layer.min.css` instead and put your styles in a later layer. See [Getting Started](getting-started.md).
2. **Allow Punkt in the CSP.** `https://punkt-cdn.oslo.kommune.no/` serves fonts, styles and scripts; `https://cdn.ikoner.oslo.kommune.no/` serves icons and must be in `connect-src`. A missing entry shows up as wrong fonts or empty icons. Always tell the user to set this up.
3. **Build every page on the `pkt-layout` shell** (below), with `pkt-container` and `pkt-grid` inside `<main>`. Header and footer sit directly in the shell, never in a container.
4. **Use semantic colour tokens** (`var(--pkt-color-text-body-default)`, `pkt-color-bg-background-card`). They follow dark mode; brand tokens and hex values don't.
5. **Give every heading a `pkt-txt-*` class.** Punkt resets `h1` to `h6` to 1rem and regular weight.
6. **Take spacing from the `size-*` scale** (`mb-size-24`, `pkt-grid--gap-size-16`). Responsive spacing classes such as `mb-size-32--tablet-up` live in a separate file, `pkt-spacing-responsive.min.css`.
7. **Write mobile first.** Unsuffixed classes are the mobile style; variants ending in `tablet-up`, `tablet-big-up` or `laptop-up` apply from that width.

Quick start:

```html
<link href="https://punkt-cdn.oslo.kommune.no/20/css/pkt.min.css" rel="stylesheet" />

<a href="#main-content" class="pkt-skiplink">Hopp til hovedinnhold</a>
<div class="pkt-layout">
  <pkt-header>…</pkt-header>
  <main id="main-content" class="pkt-container">
    <h1 class="pkt-txt-36 pkt-txt-54--tablet-up">Sidetittel</h1>
    <p class="pkt-txt-16-light">Innhold.</p>
  </main>
  <pkt-footer>…</pkt-footer>
</div>
```

## Which file to read

| Task | File |
|---|---|
| Install via CDN or SCSS, override Punkt with `@layer`, set up CSP, load only parts of Punkt | [Getting Started](getting-started.md) |
| Page shell, page layouts, text sizes and weights, heading sizes | [Typography & Layout](typography-and-layout.md) |
| Colour tokens, `pkt-color-*` classes | [Colors](colors.md) |
| Containers, 12-column grid, cells | [Grid System](grid-system.md) |
| Margin and padding classes, the `size-*` scale, adding values | [Spacing](spacing.md) |
| Breakpoint values, `--{bp}-up` classes, `bp()` and `cq()` mixins | [Breakpoints](breakpoints.md) |
| Hide and show per breakpoint, screen-reader-only text, skip link | [Visibility & Accessibility](visibility-and-accessibility.md) |
| Text alignment, truncation, `pkt-contents`, link classes, forced states | [Helper Classes](helper-classes.md) |
| Dark mode, light sections inside dark mode | [Dark Mode](dark-mode.md) |
| Server-rendered HTML (Twig, PHP, .NET) or Astro without React or Elements | [HTML Markup](html-markup.md) |
| Upgrading from Punkt 18 or 19, deprecated tokens and classes | [Upgrading](upgrading.md) |
