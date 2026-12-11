# Forms

Behaviour shared by Punkt's form fields. For when to validate and how to word errors, see [validation-and-errors.md](../punkt-form-design/validation-and-errors.md) in punkt-form-design.

## Contents

- Field sizes
- Fields outside the form
- Custom validation
- Option groups
- Counter and fieldset
- Dropdowns in modals, cards and scroll containers

## Field sizes

Form fields take `inputSize` (React) / `input-size` (Elements):

| Value      | Use                                                                 |
| ---------- | ------------------------------------------------------------------- |
| `"medium"` | Default. Standard forms: the right choice unless you have a reason  |
| `"small"`  | Dense interfaces such as toolbars, filter bars and table rows       |
| `"xsmall"` | Very tight spaces where a small field is still too tall             |

Supported by checkbox, checkbox group, combobox, datepicker, radio button, radio group, search input, phone input, select, textarea, textinput and timepicker. Checkboxes and radio buttons without `inputSize` inherit the size of the surrounding group or Input Wrapper.

```jsx
<PktTextinput label="Search" id="q" inputSize="small" />
```

```html
<pkt-textinput label="Search" id="q" input-size="small"></pkt-textinput>
```

Keep one size for fields that sit next to each other. Smaller fields have smaller touch targets, so prefer `"medium"` on touch-first interfaces.

## Fields outside the form

A field does not have to sit inside its `<form>`. Set `form` to the form's `id`, and the browser submits the field with that form:

```jsx
<form id="application" onSubmit={handleSubmit} />

<PktTextinput id="name" name="name" label="Name" form="application" />
<PktRadioButton id="p1" name="priority" value="normal" label="Normal" form="application" />
<PktRadioButton id="p2" name="priority" value="express" label="Express" form="application" />
```

Radio buttons linked to the same form form one group, inside or outside it, and form reset works the same way. Supported by checkbox, combobox, datepicker, fileupload, phone input, radio button, select, textarea, textinput and timepicker. Button also takes `form`, to submit or reset a form it sits outside of.

## Custom validation

Form fields validate like native fields: `required`, `minlength` and `maxlength`, `min`, `max` and `step`, and `pattern` on textinput and phone input. For a rule of your own, call `setCustomValidity()` as on a native field. A non-empty message makes the field invalid and stops the form from submitting. An empty string clears it. The message stays until you clear it, also when the value changes.

```js
const field = document.querySelector('pkt-textinput#username')
field.setCustomValidity(taken ? 'Brukernavnet er opptatt' : '')
```

Every Elements form field also has `validity`, `validationMessage`, `willValidate`, `checkValidity()` and `reportValidity()`. In React, textinput, textarea, select, checkbox and radio button forward `ref` to the native field, so call the same methods on `ref.current`. Combobox, datepicker, timepicker and phone input don't expose them in React: check their value yourself, for example from `onValueChange`.

Punkt does not show the message in the field by itself. Steps:

1. Put native constraints on the fields (`required`, `pattern`, `min` …).
2. Add your own rules with `setCustomValidity()`.
3. On submit, read each field's `validity` (or `checkValidity()`).
4. Show each error at its field with `hasError` and `errorMessage`. Clear both when the field becomes valid.
5. Verify: submit the empty form, then break each rule once. Every invalid field should show its own message, and a valid form should submit.

## Option groups

[Checkbox Group](checkbox-group.md) and [Radio Group](radio-group.md) work the same way. Differences, such as the type of `value` and how `required` works, are in their own files.

**The group is the form field.** Put `name`, `value`, `onChange`, `onBlur`, `required` and form-library bindings on the group, not on the options. The group element has `name`, a readable and writable `value` and `focus()` (React: on `ref`; Elements: on the element), and its events carry the group as `event.target`.

- The group only gives defaults. `name`, `inputSize` and other props set on an option win.
- `hasTile` and `hasError` on the group turn the state on for every option. An option can turn them on itself, but cannot turn them off when the group has turned them on.
- `disabled` on the group cannot be overridden by an option, like `<fieldset disabled>`.
- In a controlled group (`value` set) the group decides what is checked. `checked` on an option is ignored, with a warning in development.
- Options keep submitting their own form values, so `FormData` is the same with and without the group.
- In Elements the options' own events stop at the group, so a listener on the group or the form gets one event per change, with the group as target. Listeners on an option still fire. In React the options' own `onChange` still runs. Setting `value` from code fires no events.

React Hook Form works with `register` on the group, `Controller` with `{...field}` spread on the group, `Controller` with `onValueChange={field.onChange}`, or `register` on each option. Formik-style handlers that read `event.target.name` and `event.target.value` get the group's name and value.

```jsx
<PktRadioGroup label="Transport" {...register('transport', { required: true })}>
  <PktRadioButton id="bus" value="bus" label="Bus" />
  <PktRadioButton id="train" value="train" label="Train" />
</PktRadioGroup>
```

### An "Other" option with a text field

Put the text field inside the group, right after the "Other" option, and show it while "Other" is selected. It has its own `name`, is submitted as a separate field, and doesn't change the group's value or validation.

```jsx
const [transport, setTransport] = useState('')

<PktRadioGroup name="transport" label="Transport" value={transport} onValueChange={setTransport}>
  <PktRadioButton id="transport-bus" value="bus" label="Bus" />
  <PktRadioButton id="transport-other" value="other" label="Other" />
  {transport === 'other' && (
    <PktTextinput id="transport-other-text" name="transport-other" label="What else?" />
  )}
</PktRadioGroup>
```

```html
<pkt-checkbox-group id="alerts" name="alerts" label="Alerts">
  <pkt-checkbox id="alerts-sms" value="sms" label="SMS"></pkt-checkbox>
  <pkt-checkbox id="alerts-other" value="other" label="Other"></pkt-checkbox>
  <pkt-textinput id="alerts-other-text" name="alerts-other" label="What else?" hidden disabled></pkt-textinput>
</pkt-checkbox-group>
<script>
  const group = document.getElementById('alerts')
  const text = document.getElementById('alerts-other-text')
  group.addEventListener('change', (event) => {
    if (event.target !== group) return
    text.hidden = text.disabled = !group.value.includes('other')
  })
</script>
```

- In Elements, hide the field with `hidden` and `disabled` together, so it isn't submitted while hidden. `hidden` works on Punkt elements because Punkt CSS sets `[hidden] { display: none !important }`.
- In Elements the text field's own events pass through the group like through a `fieldset`, so check `event.target === group`. In React the group's `onChange` fires only for its options.
- A Radio Group's `value` is a string: compare with `group.value === 'other'`.

## Counter and fieldset

The components that use Input Wrapper (Text Input, Textarea, Datepicker and others) treat `counter` and `hasFieldset` as tri-state: unset means a sensible default, explicit `false` always turns it off. Input Wrapper itself takes them as plain booleans.

- In Text Input and Textarea the character counter appears on its own once `counterMaxLength` is set. Pass `counter={false}` to hide it, or `counter` to force it on. The visible number is `aria-hidden`, and a live region announces only when the limit is exceeded. Datepicker's counter is described in [datepicker.md](datepicker.md).
- `hasFieldset` renders `fieldset`/`legend` instead of `div`/`label`. Use it when the label should not be a `<label>`, for example when it describes several inputs.

## Dropdowns in modals, cards and scroll containers

Combobox, datepicker, timepicker and phone input open their dropdown with `position: fixed`, so it shows on top of the edges of a modal, a card or any container with `overflow: hidden` or `auto`. The dropdown stays in place in the DOM. It opens below the field and flips above it when only that side has room. When neither side has room, it opens on the side with more room and scrolls. It follows the field when the page or a container scrolls, and hides while the field is scrolled out of view.

An ancestor with `transform`, `filter`, `perspective`, `backdrop-filter`, `contain: paint` or `layout`, or `will-change: transform` traps `position: fixed`. Inside such an ancestor the dropdown flips and shrinks to fit the ancestor's visible area instead. Don't put these properties on a modal or its content.

Escape closes an open dropdown and nothing else: a surrounding modal stays open until the next Escape. Only one dropdown is open at a time: opening one closes any other open combobox, datepicker, timepicker or phone input dropdown on the page.
