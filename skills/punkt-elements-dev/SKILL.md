---
name: punkt-elements-dev
description: Developing the source of Punkt's Lit web components (@oslokommune/punkt-elements, pkt-* custom elements) in packages/elements of the Punkt monorepo. Covers base classes (PktElement, PktElementWithSlot, PktInputElement), slotContent and forwardSlots, form association with ElementInternals, validation, events, context, shared-types defaults and shared-strings, Vitest tests, the build, conformance with React and the HTML recipes, and the checklist for adding a new component. Also holds the cross-framework contract that punkt-react-dev follows. Use when adding a new component, fixing a bug or writing tests in packages/elements/src, or keeping Elements and React in parity. Not for using Punkt components in an app (use punkt-components).
---

# Punkt Elements Development

Conventions and gotchas for changing the Lit web components in `packages/elements/`. Repo-wide naming, path aliases and commands are in the root `.claude/CLAUDE.md`. Rules shared with React are in [cross-framework.md](cross-framework.md).

## Core rules

1. **Elements and React render the same markup and behave alike.** A change to rendered DOM needs the React counterpart and a green `npm run test-conformance` ([cross-framework.md](cross-framework.md#conformance-and-html-recipes)).
2. **Value lists, shared prop types and defaults come from `shared-types`** (`BUTTON_SIZES`, `IPktButtonBase`, `BUTTON_DEFAULTS`). Never write a default as a literal in a component.
3. **UI text comes from `shared-strings/nb.ts`** through `this.pktStrings`. Components contain no Norwegian string literals.
4. **Render in light DOM, styled with Punkt CSS classes.** No `static styles` and no inline styles, and nothing (class, `role`, `aria-*`, `id`) on the host beyond the existing exceptions ([css-and-styling.md](css-and-styling.md)).
5. **Set or derive reactive state in `willUpdate()`.** `updated()` and `firstUpdated()` are for DOM side effects only ([component-implementation.md](component-implementation.md#lifecycle-and-update-cycles)).
6. **Place children with `slotContent()` and pass them on with `forwardSlots()`**, never with a holder element ([slots.md](slots.md)).
7. **Form inputs:**
   - never call `this.internals.setFormValue()` or `setValidity()` directly
   - render and guard from `this.isDisabled`
   - never find the form with `closest('form')` ([form-integration.md](form-integration.md))
8. **Finish with the validation loop** in [checklists.md](checklists.md#before-you-finish).

## Which file to read

| Task | File |
| --- | --- |
| Add a new element | [checklists.md](checklists.md), then [component-implementation.md](component-implementation.md) |
| Validate any change before finishing | [checklists.md](checklists.md#before-you-finish) |
| Choose a base class | [base-classes.md](base-classes.md) |
| Component file layout, registration, types, exports, lifecycle, context | [component-implementation.md](component-implementation.md) |
| Place or forward children, `<option>` children | [slots.md](slots.md) |
| Change `slot-content.ts`, or debug slot content that moves, vanishes or is duplicated | [slot-internals.md](slot-internals.md) |
| Form input value, form value, validity, disabled, reset | [form-integration.md](form-integration.md) |
| Checkbox, radio, `pkt-radio-group`, `pkt-checkbox-group` | [checkable-inputs.md](checkable-inputs.md) |
| Select and other option-based inputs | [options-inputs.md](options-inputs.md) |
| Classes, host rules, `pkt-input-wrapper` | [css-and-styling.md](css-and-styling.md) |
| Event conventions, blocking clicks | [events.md](events.md) |
| Test helpers and guard tests | [testing.md](testing.md) |
| Build output, browser target, dev app, lint | [build-system.md](build-system.md) |
| Specs, shared-types, strings, aria-describedby, form owner, dropdowns, option groups, conformance | [cross-framework.md](cross-framework.md) |
