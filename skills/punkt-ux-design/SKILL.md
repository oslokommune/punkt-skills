---
name: punkt-ux-design
description: UX and visual design guidance for building Oslo kommune services with Punkt. Covers core principles, visual hierarchy, page layouts, choosing between components, button placement, UI states (loading, empty, error, success, disabled) and data tables. Use when designing or building a page, flow or feature, making a UI more user-friendly or better looking, or deciding which Punkt component fits.
---

# Punkt UX Design

Making Punkt-based services user-friendly, good-looking and consistent with Oslo kommune's design system. It covers the *why* and *which*. For the *how*, use these:

- **punkt-css**: classes, tokens, grid, spacing, typography, dark mode
- **punkt-components**: component APIs, props and per-component usage
- **punkt-form-design**: forms and validation
- **punkt-ux-writing**: all user-facing text
- **punkt-accessibility**: universal design (UU) and testing
- **punkt-design-review**: reviewing an existing UI

Source: https://punkt.oslo.kommune.no/latest/ (Grunnleggende, Komponenter og maler, God praksis).

## Core principles

1. **Start from the user's task, not the data model.** Name the one thing the user came to do on this screen. Everything else is secondary or removed.
2. **One primary action per view.** If you need two primary buttons, you have two screens.
3. **Use Punkt components as designed and never restyle them.** No custom colours, rounded corners, shadows or look-alike components. Accessibility is only guaranteed when components are used as documented. If something is missing, build it from Punkt tokens and tell the Punkt team (#punkt on Slack, punkt@dig.oslo.kommune.no).
4. **Tokens, never magic numbers.** Colours, type, spacing and layout come from punkt-css.
5. **Plain language (klarspråk).** See punkt-ux-writing.
6. **Accessible by default.** WCAG 2.1 AA (Webdirektivet). See punkt-accessibility.
7. **Prevent errors before you report them.** Tell users up front what they need, accept flexible input, keep what they typed, and avoid disabled controls.
8. **Left-aligned, single column, predictable.** Visual order = DOM order = focus order.
9. **Calm visual hierarchy.** Dark-blue text on light surfaces. Hierarchy comes from size and weight, not colour. Strong colours only when they carry meaning.
10. **Decide with insight.** Base priorities on user research and data, not opinions. For major decisions, document at least two alternatives and why one was chosen.

## Workflow for a new screen or flow

1. **Frame it.** Who is the user, what is the task, what do they need before starting, what happens after? Write the H1 and ingress first. If you can't, the scope is unclear.
2. **Pick a page pattern.** See [Layout & Page Patterns](layout-and-page-patterns.md).
3. **Choose components.** See [Choosing Components](choosing-components.md).
4. **Apply visual design.** See [Visual Design](visual-design.md).
5. **Write the words.** See the punkt-ux-writing skill.
6. **Design every state.** See [UI States & Feedback](ui-states.md).
7. **Check it.** Use the punkt-design-review skill.

## Which file to read

| Task | File |
| ---- | ---- |
| Colour, typography, spacing rhythm, shape, icons and imagery; "make it look better" | [Visual Design](visual-design.md) |
| Content width, page patterns (information, overview, form, list/detail, dashboard, 404), page frame | [Layout & Page Patterns](layout-and-page-patterns.md) |
| Button vs link, alert vs messagebox, card vs link card, modal vs page, progress and loaders | [Choosing Components](choosing-components.md) |
| Button hierarchy, order, alignment and the buttons in forms and modals | [Button Placement & Hierarchy](button-placement.md) |
| Loading, empty, error, success, disabled and no-access states; alerts; protecting the user's work | [UI States & Feedback](ui-states.md) |
| Tables, sorting, filtering, row actions, admin and dashboard pages | [Data Tables & Admin Views](data-tables.md) |
