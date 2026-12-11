# Base Classes

Every Punkt element extends a base class from `src/base-elements/`. The one exception is `pkt-accordion`, which extends `LitElement` directly and renders in shadow DOM.

## Hierarchy

```text
LitElement
└─ PktShadowElement            element.ts               shadow DOM, strings, role, $props
   └─ PktElement               element.ts               light DOM
      └─ PktElementWithSlot    element-with-slot.ts     slot content
         ├─ PktInputElement    input-element.ts         form-associated control
         │  └─ PktOptionsInputElement  options-input-element.ts  options from a prop or <option> children
         └─ PktOptionGroupElement      option-group-element.ts   radio and checkbox groups
```

## Choosing a base class

| Component | Base class | In use by |
| --- | --- | --- |
| Renders children (slot content) | `PktElementWithSlot` | alert, button, card, heading, link, modal, tabs, tag |
| Renders no children | `PktElement` | backlink, breadcrumbs, calendar, icon, listbox, pagination, progressbar |
| Form control | `PktInputElement` | checkbox, combobox, datepicker, radiobutton, textarea, textinput, timepicker |
| Form control with options | `PktOptionsInputElement` | select |
| Group of checkboxes or radios | `PktOptionGroupElement` | checkbox-group, radio-group |
| Needs shadow DOM encapsulation | `PktShadowElement` | none in `src/components/` |

## What each class adds

- **`PktShadowElement`**: the `strings` property and the `pktStrings` controller ([cross-framework.md](cross-framework.md#ui-strings)), a `role` property, `$props` (prop typing for Vue consumers, from the generic `T`), `hotReplacedCallback()` and an index signature `[key: string]: any`.
- **`PktElement`**: `createRenderRoot()` returns `this`, so the element renders in light DOM and Punkt CSS applies. There is no native `<slot>`.
- **`PktElementWithSlot`**: collects the host's children in `connectedCallback()` before Lit's first render, adds `hasSlotContent(name?)`, and overrides the host's DOM methods so that frameworks can change slot content after render ([slots.md](slots.md)). Extend it only when the template uses `slotContent()`, because those overrides cost.
- **`PktInputElement`**: form association, value, validity, reset and disabled state ([form-integration.md](form-integration.md)). Checkbox and radio: [checkable-inputs.md](checkable-inputs.md).
- **`PktOptionsInputElement`**: merges options from the `options` property and from `<option>` children ([options-inputs.md](options-inputs.md)). The combobox doesn't use it: it extends `PktInputElement` through `components/combobox/combobox-base.ts` and runs its own `PktOptionsSlotController`.
- **`PktOptionGroupElement`**: not form-associated. The options submit their own values ([checkable-inputs.md](checkable-inputs.md#option-groups)).

Some components share a component-specific base of their own: `PktDatepickerBase`, `PktFileUploadBase` (a `PktElement`, not form-associated) and `PktFooterBaseElement`.

## Generic type parameter

Pass the component's public interface as `T` and implement it, so the class is checked against its API:

```ts
export class PktButton extends PktElementWithSlot<IPktButton> implements IPktButton {
```

A new base class also goes in `settings.lit.elementBaseClasses` in `eslint.config.js` ([build-system.md](build-system.md#lint)).
