# Options Inputs

`PktOptionsInputElement` (`src/base-elements/options-input-element.ts`) extends `PktInputElement` with options that come from the `options` property or from `<option>` children. `pkt-select` uses it. `pkt-combobox` extends `PktInputElement` through `components/combobox/combobox-base.ts` and manages its options itself.

## API

- `_optionsProp`: the `options` attribute and property input. `_options` (`@state`): the resolved list.
- `options` getter: returns `_options` with `selected` computed by `isOptionSelected(option)`. The setter stores the value in `_optionsProp` and requests an update.
- `parseOptions()`: takes `_optionsProp` when it is non-empty, or else the options from `optionsController`. It runs in `willUpdate()`. Also call it in `connectedCallback()` when the first value depends on the options.
- `isOptionSelected(option)`: compares with `this.value`. Override it for custom logic.
- `findOptionByValue(value)` and `getSelectedOptions()`: lookups.

Options have the shape `PktInputOption` (`input-element.ts`): `{ value, label?, selected?, disabled?, hidden? }`. Components extend it (`TSelectOption`, `IPktComboboxOption`).

## Building an options component

Model: `src/components/select/select.ts`.

- Create the slot controller in the constructor: `this.optionsController = new PktOptionsSlotController(this)` ([slots.md](slots.md#option-children)).
- In `connectedCallback()`, call `super.connectedCallback()` and `this.parseOptions()`, then take the initial `value` from the first selected option if no value is set.
- Render `this._options` into the native control. `slotContent()` skips `<option>` and `<data>` children, so they never leak into a slot.
- Whether a value picked on the first update counts as `defaultValue` depends on whether it is set before or after `super.willUpdate()` ([form-integration.md](form-integration.md#reset-and-initial-state)).

Consumers give options either as a property or as children:

```html
<pkt-select label="Land">
  <option value="no" selected>Norge</option>
  <option value="se">Sverige</option>
</pkt-select>
```
