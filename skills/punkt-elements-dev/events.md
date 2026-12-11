# Events

Event rules for Elements. The rules for dropdowns and Escape, which React shares, are in [cross-framework.md](cross-framework.md#dropdowns-positioning-and-escape).

## Conventions

- Events, values and behaviour mirror the native element the component stands in for. A deviation is deliberate and documented. [checkable-inputs.md](checkable-inputs.md#native-parity) lists the checkbox and radio cases.
- Every event a component dispatches bubbles and is composed: `{ bubbles: true, composed: true }`.
- Custom events have kebab-case names and carry data in `detail`, for example `tab-selected` with `{ index }` and `close`.
- Form inputs dispatch through the base class helpers, never by hand. `dispatchChangeEvents(value)` fires `change` and then `value-change` (`detail` is the value). `onInput()`, `onFocus()` and `onBlur()` fire `input`, `focus` and `blur`.
- Stop native events from the inner control with `stopImmediatePropagation()` ([form-integration.md](form-integration.md#events-from-the-inner-control)).

## Blocking clicks while disabled or loading

`pkt-button` adds capture-phase `click` and `keydown` (Enter, Space) listeners to the host in `connectedCallback()`. While the button is disabled or loading, they call `preventDefault()` and `stopImmediatePropagation()`. The capture phase makes them run before the consumer's ordinary bubble-phase listeners. Model: `src/components/button/button.ts`.
