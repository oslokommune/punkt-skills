# Form Integration

`PktInputElement` (`src/base-elements/input-element.ts`) makes a form control a form-associated custom element. The host itself takes part in submit, reset, validation and `<fieldset disabled>` through `ElementInternals`, with `element-internals-polyfill` in jsdom and Safari before 16.4. Checkbox and radio are covered in [checkable-inputs.md](checkable-inputs.md), and select in [options-inputs.md](options-inputs.md). The form owner rules are in [cross-framework.md](cross-framework.md#form-owner).

## Contents

- Building an input
- Events from the inner control
- Value
- Form value
- Validity
- Disabled
- Reset and initial state

## Building an input

Model: `src/components/textinput/textinput.ts`. The template renders `pkt-input-wrapper` around the native control:

```ts
html`
  <pkt-input-wrapper
    ${forwardSlots(this, ['helptext'])}
    .strings=${this.strings}
    ?disabled=${this.isDisabled}
    ?hasError=${this.hasError}
    ?counter=${showCounter}
    ?hasFieldset=${this.effectiveHasFieldset(false)}
    .forId=${this.id + '-input'}
    …
  >
    <input ${ref(this.inputRef)} id=${this.id + '-input'} ?disabled=${this.isDisabled} aria-describedby=… />
  </pkt-input-wrapper>
`
```

- **Name the ref to the native control `inputRef`**, and `inputRefTo` for a second control (a range). In `firstUpdated()` the base class sets `form=""` on them, so they never submit beside the host, and validates them.
- Forward every wrapper prop. The ids and `aria-describedby` rules are in [cross-framework.md](cross-framework.md#form-fields-aria-describedby-and-the-input-wrapper). What the wrapper needs from the host is in [css-and-styling.md](css-and-styling.md#input-wrapper).
- Render and guard interaction from `this.isDisabled`, never `this.disabled` (see [Disabled](#disabled)).

## Events from the inner control

Handle every native event from the inner control on the control itself. Update state or call the base helper (`onInput()`, `onFocus()`, `onBlur()`), then call `e.stopImmediatePropagation()`. Otherwise listeners on the host get both the native event and the one the host dispatches.

The host's `change` and `value-change` come from the base class, not from the native `change`. Textinput sets `value` on `input` and stops the native `change`, and `updated()` passes each value change to `valueChanged()`, which calls `onChange()` and `dispatchChangeEvents()`. Event conventions are in [events.md](events.md).

## Value

- Each subclass declares its own `value`, either as a property (`@property({ type: String, reflect: true }) value = ''`) or as an accessor for complex values (datepicker). The base class doesn't declare it. `_value` is the internal array form for multi-value inputs.
- `valueChanged(value, old)` handles a value set from outside: string-to-array conversion for multiple and range values, `clearInputValue()` when the value becomes empty, and `onChange()` when it actually changes. Override it to transform the value, then call `super.valueChanged()`.
- `onChange(value)` marks the field as touched, normalizes the value, writes the form value, validates and dispatches `change` and `value-change`. It dispatches nothing until the first render has completed.
- `minlength` and `maxlength` count characters, except with `multiple`: then they count selected items (combobox options, datepicker dates). The public `value` of those components is a comma-joined string, so its `.length` is a character count and can't be used.

## Form value

**Never call `this.internals.setFormValue()` directly**, in the base class or in a subclass. Use `setFormValue(value)`, which appends an array as one entry per item.

With `element-internals-polyfill`, the form value is a hidden `<input>` next to the host, and the polyfill removes it whenever the host is disconnected. That includes the slot system moving the host into `.pkt-inputwrapper__options` or a group. The private `writeFormValue()` remembers the last value while the polyfill is active, and `connectedCallback()` writes it again in a microtask, after the polyfill has cleaned up. `src/base-elements/polyfill-form-value.test.ts` guards this.

## Validity

- `manageValidity(input)` checks, in order: `valueMissing`, `typeMismatch`, `patternMismatch`, `tooShort`, `tooLong`, `rangeUnderflow`, `stepMismatch`, `rangeOverflow` and `customError`. Messages come from `this.pktStrings.get('validation')`.
- **Never call `this.internals.setValidity()` directly.** Use `applyValidity(flags, message, anchor)`. It adds the custom message and passes every flag, because the polyfill merges new flags into the old ones instead of resetting them, which leaves stale flags behind. A subclass that overrides `manageValidity()` (timepicker) must use it too.
- `setCustomValidity(message)` works like the native method. A non-empty message makes the field invalid with `customError` and wins over a built-in message, whose flag stays set. An empty string clears it. The message is stored on the host, so it survives value changes, re-renders and form reset.
- The host exposes `validity`, `validationMessage`, `willValidate`, `checkValidity()` and `reportValidity()`. `src/base-elements/custom-validity.test.ts` runs the API against every form element.

## Disabled

- The browser calls `formDisabledCallback(disabled)` when an ancestor `<fieldset disabled>` (or the host's own `disabled` attribute) changes the disabled state. The base class stores it, and `isDisabled` combines it with the `disabled` property.
- **Render and guard interaction from `this.isDisabled`, never `this.disabled`.** Native inner inputs are disabled by the fieldset anyway, but Punkt's own state isn't: wrapper and label classes, tile classes, and non-native controls like the select-only combobox (a `div` with `tabindex`) would stay active inside a disabled fieldset.
- Never assign to `disabled` from the callback. It is reflected, so the host's own attribute would keep it disabled when the fieldset is enabled again.
- The browser calls the callback synchronously when the host's own `disabled` attribute changes. Lit reflects attributes after `render()` and drops state changes made during reflection, so the base class reflects `disabled` itself in `willUpdate()`. Keep that line, and don't read `isDisabled` in a subclass's `willUpdate()` before calling `super.willUpdate()`.

## Reset and initial state

- On the first update, `willUpdate()` copies the initial `value` to `defaultValue`. A subclass that picks a value itself on the first update decides whether it counts as the default. Set it before `super.willUpdate()` to make it the default (select's `options` attribute), or after to leave `defaultValue` as it was (select's first `<option>`).
- `firstUpdated()` sets the ARIA states (`required`, `disabled`, `checked`), writes the initial form value and runs the first validation.
- The browser calls `formResetCallback()` when the form resets. It clears `touched` and the options' `selected`, restores checkboxes and radios to their default checked state without events, sets `value` back to `defaultValue` through `valueChanged()`, and resets `ariaInvalid`.
