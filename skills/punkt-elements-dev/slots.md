# Slots

Elements render in light DOM, so native `<slot>` is not available. `slotContent()` and `forwardSlots()` from `src/directives/slot-content.ts` distribute the host's children instead. How the `SlotManager` works inside is in [slot-internals.md](slot-internals.md). Read that file only when you change `slot-content.ts` or debug slot content that moves, vanishes or is duplicated.

## Contents

- Placing children
- Forwarding slots to a child element
- What slotContent skips
- Option children
- Lists in slot content

## Placing children

Extend `PktElementWithSlot` and place the children in the template:

```ts
render() {
  return html`
    <div class="pkt-card">
      <div class="pkt-card__header">${slotContent(this, 'header')}</div>
      <div class="pkt-card__body">${slotContent(this)}</div>
    </div>
  `
}
```

`slotContent(this)` takes the default slot. `slotContent(this, 'header')` takes children with `slot="header"`.

- Slot content can be bare text or elements, and it can change after render. Consumers need no wrapper element.
- Rendering a slot conditionally is safe. That includes a container that is only rendered while `hasSlotContent()` is true, and a `slotContent()` part without a wrapping element.
- `hasSlotContent(name?)` is reactive: the host re-renders when content is added or removed. It also counts content forwarded to the element with `forwardSlots()`.
- A component may switch its root template (like `pkt-heading` changing level) without the new template being taken for slot content.

## Forwarding slots to a child element

To pass a host's slot content on to a child component, use the `forwardSlots()` element directive on the child. **Don't render a holder element** like `<div slot="helptext">${slotContent(this, 'helptext')}</div>` inside the child. The holder keeps its `slot` attribute when the child forwards it further, so the next level files it under the wrong slot.

```ts
// textinput, textarea, select, combobox, datepicker, timepicker: same slot name in the child
html`<pkt-input-wrapper ${forwardSlots(this, ['helptext'])} …></pkt-input-wrapper>`

// input-wrapper: the host's helptext slot becomes pkt-helptext's default slot
html`<pkt-helptext ${forwardSlots(this, { helptext: null })} …></pkt-helptext>`

// radio and checkbox groups: null forwards the default slot
html`<pkt-input-wrapper ${forwardSlots(this, [null, 'helptext'])} …></pkt-input-wrapper>`
```

Rules:

- The child renders the forwarded nodes with its own `slotContent()`. The parent must not render the same slot with `slotContent()` too.
- `null` in the array forwards the default slot. Prefer it to rendering `${slotContent(this)}` inside the child's tag, which nests one Lit part inside another component's slotting.
- Chains work (textinput → input-wrapper → pkt-helptext), and changes propagate through every level.
- Rendering the child conditionally is safe. The forwarded content is handed over again when the child renders anew.
- The child element may still be undefined when forwarding starts. Forwarding connects once `customElements.whenDefined()` resolves.
- A component that describes its control with the helptext must count slotted helptext: `hasHelptext: !!this.helptext || this.hasSlotContent('helptext')` ([cross-framework.md](cross-framework.md#form-fields-aria-describedby-and-the-input-wrapper)).

## What slotContent skips

`slotContent()` always leaves out:

- `<option>` and `<data>` elements, which belong to `PktOptionsSlotController`
- elements with the `data-skip` attribute
- elements injected by the dialog polyfill (`_dialog_overlay`, `backdrop`)
- whitespace-only text at the start and end of the content

So a component that takes both slot content and `<option>` children (`pkt-select`, `pkt-combobox`) needs no special setup.

## Option children

`PktOptionsSlotController` (`src/controllers/pkt-options-controller.ts`) turns `<option>` and `<data>` children into an options array. `pkt-select` and `pkt-combobox` use it.

- Create it in the constructor: `this.optionsController = new PktOptionsSlotController(this)`.
- It hides the option elements (`hidden`, `data-skip`, `pkt-hide`) and maps them to `{ value, label, selected, disabled, hidden }`, where `hidden` comes from the original `hidden` attribute, kept as `data-hidden`.
- A `MutationObserver` picks up added and removed options and calls `host.requestUpdate()`.

How select turns them into its options: [options-inputs.md](options-inputs.md).

## Lists in slot content

For many items, recommend one wrapper element (`<ul>`, `<div>`) to consumers. Changes inside a wrapper are plain DOM, while every change to the host's own children goes through the `SlotManager` and is much slower.
