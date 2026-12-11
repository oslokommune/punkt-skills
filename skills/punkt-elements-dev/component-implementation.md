# Component Implementation

How an Elements component is put together. The root `.claude/CLAUDE.md` has the repo-wide naming rules and path aliases. Base classes are covered in [base-classes.md](base-classes.md).

## Contents

- File layout and exports
- Component template
- Registration
- Types
- Lifecycle and update cycles
- Context between parent and child

## File layout and exports

```text
src/components/{name}/
├── {name}.ts         class, interface, guarded registration
├── {name}.test.ts
├── index.ts          re-exports the class and its types, default export
└── helpers/          optional
```

- Every directory in `src/components/` needs an `index.ts`, because the build makes one entry per directory ([build-system.md](build-system.md)).
- `index.ts` imports the class, re-exports it with `export type { … }` for its types, and default-exports it. Model: `src/components/button/index.ts`.
- Add the class and its types to `src/components/index.ts`. `src/index.ts` re-exports it.
- Add the tag to `src/tests/component-registry.ts` ([testing.md](testing.md)).
- Other source folders:
  - `src/controllers/`: options, strings and focus modality controllers.
  - `src/directives/slot-content.ts`: the slot directives.
  - `src/helpers/converters.ts`: attribute converters.
  - `src/utils/classutils.ts`: host class helpers.
  - `src/docs/`: the dev app, which is neither linted nor published.

## Component template

```ts
import { PktElementWithSlot } from '@/base-elements/element-with-slot'
import { slotContent } from '@/directives/slot-content'
import { html } from 'lit'
import { customElement, property } from 'lit/decorators.js'
import { classMap } from 'lit/directives/class-map.js'
import { EXAMPLE_DEFAULTS, type IPktExampleBase, type TPktExampleSkin } from 'shared-types'

export type { TPktExampleSkin }

export interface IPktExample extends IPktExampleBase {}

export class PktExample extends PktElementWithSlot<IPktExample> implements IPktExample {
  @property({ type: String }) skin: TPktExampleSkin = EXAMPLE_DEFAULTS.skin

  render() {
    const classes = { 'pkt-example': true, [`pkt-example--${this.skin}`]: !!this.skin }
    return html`<div class=${classMap(classes)}>${slotContent(this)}</div>`
  }
}

export default PktExample

try {
  customElement('pkt-example')(PktExample)
} catch (e) {
  console.warn('Forsøker å definere <pkt-example>, men den er allerede definert')
}
```

`EXAMPLE_DEFAULTS` and `IPktExampleBase` stand for the component's own exports in `shared-types/{name}.ts` ([cross-framework.md](cross-framework.md#shared-types-and-defaults)).

## Registration

Register the element after the class with the guarded call above, never with the `@customElement` decorator. When the element is loaded twice (for example from the CDN and from npm), it then logs a warning instead of throwing. ESLint's `no-console` allows `warn` here. The dev pages in `src/docs/` use the decorator, which is fine there.

## Types

- The class extends its base with the interface as `T` and `implements` it.
- Attributes arrive as strings, so boolean props are typed `Booleanish` (`shared-types`). Lit's `type: Boolean` treats any present attribute as `true`. Where `"false"` must mean false, add `converter: booleanishConverter`, as `useWrapper` in `PktInputElement` and the tabs props do.
- Re-export the `T*` types the props use from the component module, so `index.ts` can export them.
- To type the tag in `document.querySelector()`, declare it in `HTMLElementTagNameMap` inside `declare global { … }`, as `select.ts` and `phoneinput.ts` do.

## Lifecycle and update cycles

Always call `super` in lifecycle methods. The base classes collect slot content in `connectedCallback()`, reflect `disabled` and set the default value in `willUpdate()`, and set up form state in `firstUpdated()`.

Setting a reactive property (`@property`, `@state`) in `firstUpdated()`, `updated()` or after `super.update()` schedules a second render, and Lit's dev build warns that the element "scheduled an update after an update completed". Elements render once per change:

- **Set or derive state in `willUpdate()`.** Changes made there join the current render. Guard first-render logic with `!this.hasUpdated`.
- **Use `updated()` and `firstUpdated()` for DOM side effects only:** listeners, observers, focus, dispatching events, and validation that reads the inner input.
- **Measured values** (widths and other layout) can't be known before the render. Write them straight to the DOM instead of into state, like `PktProgressbar` does with `--pkt-progress-label-width`. Or estimate them before the first render, like `HeaderChromeController.hostUpdate()`.
- **State the template never reads** doesn't need `@state`. A plain field doesn't trigger a render (`PktModal._isOpen`).
- **Removing a reflected attribute** sets its property to `null`, which counts as a change too. Give the property a `hasChanged` that ignores it when the template doesn't render it (`dataTestid` in `PktInputElement`).

`src/tests/update-cycles.test.ts` hooks into Lit and fails if any element schedules an update from inside an update, naming the element and the properties. Add a case when a component gets new lifecycle logic.

## Context between parent and child

Parents share state with their children through `@lit/context`:

| Provider | Consumer | Context file |
| --- | --- | --- |
| `pkt-tabs` | `pkt-tab-item` | `tabs/tabs-context.ts` |
| `pkt-accordion` | `pkt-accordion-item` (`skin`, `indicator`) | `accordion/accordion-context.ts` |
| `pkt-radio-group`, `pkt-checkbox-group` | radio buttons and checkboxes, as `groupContext` | `radio-group/radio-group-context.ts`, `checkbox-group/checkbox-group-context.ts` |

- **Provider:** `@provide({ context }) @state() private context = { … }`. When a property changes, assign a new object in `willUpdate()` (`this.context = { ...this.context, useArrowNav: this.useArrowNav }`). Consumers then see a new reference, and no second render is scheduled. Methods in the context are bound (`this.handleClick.bind(this)`). Model: `tabs/tabs.ts`.
- **Consumer:** `@consume({ context, subscribe: true }) @property({ attribute: false })`, typed as optional, because a consumer can render before its provider. Model: `tabs/tabitem.ts`.
- For a value a child only needs from its parent, use a property. To notify the parent, use an event.
