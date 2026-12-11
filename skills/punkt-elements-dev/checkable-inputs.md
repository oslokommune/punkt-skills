# Checkable Inputs and Option Groups

`pkt-checkbox` and `pkt-radiobutton` extend `PktInputElement` ([form-integration.md](form-integration.md)) and use its checkable path. `pkt-checkbox-group` and `pkt-radio-group` extend `PktOptionGroupElement`. The behaviour both frameworks share is in [cross-framework.md](cross-framework.md#option-groups).

## valueChecked

Checkboxes and radios call `valueChecked(value)` on user interaction. **Don't use `valueChanged()` or `onChange()` for them.** It does nothing until `touched` is set, so set `this.touched = true` first, as `checkbox.ts` and `radiobutton.ts` do. It:

1. unchecks the other radios with the same `name` and form owner
2. updates `checked`, then calls `syncCheckedState()`, which sets `ariaChecked`, the form value (the `value` string when checked, `'on'` without a value, `null` when unchecked), the `--checked` custom state and the inner `<input>`
3. revalidates (the whole name group for radios)
4. dispatches `input`, `change` and `value-change`, after the checked state is updated, like native inputs. The inner input's own `input` event is stopped.

It doesn't call `reportValidity()`. Like native inputs, validity updates on change and is reported on submit.

Setting `checked`, `value`, `required` or `name` from code is picked up in `updated()`, which runs `syncCheckedState()` and revalidates **without dispatching events**, the same as setting `checked` on a native input.

## Native parity

Checkbox and radio behave like plain HTML. `src/base-elements/checkable-native-parity.test.ts` and `packages/e2e/tests/native-parity.spec.ts` (which compares against plain HTML on the same page) guard it.

- `required` on a checkbox gives `valueMissing` while unchecked.
- `required` on a radio makes the whole name group (same `name` and form owner) required. The requirement is met when any radio in the group is checked, and every radio in the group reports the same validity.
- `change` fires only on the radio that becomes checked, never on the one that is unchecked.
- Form reset restores the default checked state (`defaultChecked`, or `checked` in the markup) and fires no events.
- A radio without `name` gets `name = id`, its own group. This fallback is deliberate: without a name there is no way to know what belongs together.
- The inner `<input type="radio">` has `form=""`, so it has no form owner and would share a native group with every inner radio of the same name on the page. Its name is therefore `internalName`: `{name}-internal` outside a form and `{name}-internal-{form key}` with a form owner (the form's `id`, or a generated key). Radios linked with the `form` attribute get the same key as the radios inside that form, so arrow keys and unchecking stay within the real group. `formAssociatedCallback()` re-renders when the form owner changes.

## Option groups

The groups are not form-associated: the options keep submitting their own values. A group renders `pkt-input-wrapper` with `hasFieldset`, forwards its default and `helptext` slots to it (`forwardSlots(this, [null, 'helptext'])`), and provides a context (`radio-group-context.ts`, `checkbox-group-context.ts`) that the options consume as `groupContext`.

- **Name:** `PktInputElement` reads `this.optionGroup?.name` in `willUpdate()`. An option whose `name` is empty or came from a fallback (`name = id`, or an earlier group name) takes the group's name.
- **Required:** a radio group passes `required` through the context, and `isRequired` includes it in the name-group check. A checkbox group never passes `required`. It calls `setGroupValidity(message)` on every option instead, which `manageValidity()` adds as `customError` (together with `valueMissing` when the option itself is required).
- **Disabled:** the group passes `disabled` to the wrapper, which sets `disabled` on the fieldset. The options pick it up through `formDisabledCallback()`.
- **Value:** `value` is an accessor that reads the options' checked state. Options added after `value` was set get the stored value.
- **Events:** the group listens in its constructor, before any consumer listener, for the options' `change`, `input`, `value-change`, `focus` and `blur`. It stops them with `stopImmediatePropagation()` and fires its own with the group as target. `focus` and `blur` come from native `focusin` and `focusout`.
- **Tests:** `src/tests/option-contexts.ts` runs the same option test alone and in a group. Use it for any behaviour the option must keep in both places.
