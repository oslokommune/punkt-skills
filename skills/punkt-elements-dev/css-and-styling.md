# CSS and Styling

All styling comes from Punkt CSS classes in `packages/css` (see the punkt-css-dev skill). Elements render in light DOM, so the global stylesheet applies.

## Rules

- No `static styles`, no CSS files in component directories, and no inline `style` except for values known only at runtime, written as custom properties (`--pkt-progress-label-width` in `progressbar.ts`).
- Styling changes go in `packages/css/src/scss/`.
- Build class lists with `classMap()`. Modifiers follow the prop: ``[`pkt-btn--${this.size}`]: !!this.size``.
- The host needs a `display` rule in `packages/css`, because custom elements are `display: inline` by default. Give it `display` only, never width or other layout properties.

## The host is a thin wrapper

`<pkt-card>` wraps the real root but is not the root. Render the markup React renders, and leave the host carrying nothing:

- **No classes, `role`, `aria-*` or `id` on the host.** React has no such element, so a class there breaks parity, and a duplicated `role` or `id` is an accessibility defect: two nested elements claim the same role.
- **Never `setAttribute` on `this` to expose semantics.** Render them on the inner root.
- **To relocate an attribute the author set on the host, capture the value before `removeAttribute`.** Removal fires `attributeChangedCallback` and sets the Lit property to `null`. See `PktButton.relocatedAriaAttributes` and `PktProgressbar.willUpdate()`.
- **Compute derived values in `willUpdate()` or `render()`**, never into `@state` from `updated()` ([component-implementation.md](component-implementation.md#lifecycle-and-update-cycles)).

Exceptions that already exist are deliberate. Don't add one to a new component:

- Form components put their component class on the host (`this.classList.add('pkt-textinput')` in `updated()`), matching the outer `<div>` React renders. Conformance compares a host that carries classes as a `<div>`.
- `pkt-input-wrapper` is itself the `.pkt-inputwrapper` box, and `pkt-icon` carries `pkt-icon`.
- Footers and the global header carry `*-host` classes, and `pkt-header-menu` carries `pkt-header-menu`.
- Alerts and messageboxes toggle `pkt-hide` on a closed host with `updateClassAttribute()` (`src/utils/classutils.ts`).
- `pkt-accordion` renders in shadow DOM, and Punkt CSS styles it through `::part(container)`. An `id` outside a shadow root can't be referenced from inside it, so `aria-labelledby` stays on the host and the host gets `role="group"` when it is set. React puts both on its root `div`.

`npm run test-conformance` renders React, Elements and the Astro recipes and fails on any difference inside the host ([cross-framework.md](cross-framework.md#conformance-and-html-recipes)).

## Input wrapper

Every form component renders `pkt-input-wrapper`, which gives the label, helptext, error message and counter. Model: `src/components/textinput/textinput.ts`. Each form component has two boxes, the same in both frameworks: the host with the component class, then `.pkt-inputwrapper`.

The form component:

- puts its component class on the host in `updated()`
- hands slotted helptext over with `forwardSlots(this, ['helptext'])` ([slots.md](slots.md#forwarding-slots-to-a-child-element))
- forwards `.strings`, `?disabled=${this.isDisabled}` and every other wrapper prop. `wrapper-parity.test.ts` checks this.
- resolves `counter` and `hasFieldset` with `effectiveCounter()` and `effectiveHasFieldset()` before forwarding
- builds `aria-describedby` for its control from the same base as `forId` ([cross-framework.md](cross-framework.md#form-fields-aria-describedby-and-the-input-wrapper))
