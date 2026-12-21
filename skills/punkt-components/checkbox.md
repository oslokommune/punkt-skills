# Checkbox

One checkbox: a choice in a group, or a standalone confirmation such as "Jeg godtar vilkårene". Group several with [Checkbox Group](checkbox-group.md). For a toggle that takes effect at once, use [Switch](switch.md). Which input to choose: [choosing-inputs.md](../punkt-form-design/choosing-inputs.md).

**React:** `PktCheckbox` · **Elements:** `<pkt-checkbox>` · **Dark mode:** yes

Consent checkboxes are always opt-in: never pre-check them.

## Props / Attributes

| Prop (React)     | Attribute (Elements) | Type                                  | Default      | Description                                                                         |
| ---------------- | -------------------- | ------------------------------------- | ------------ | ----------------------------------------------------------------------------------- |
| `id`             | `id`                 | string                                | **required** | Unique id                                                                           |
| `label`          | `label`              | string                                | —            | Label                                                                               |
| `name`           | `name`               | string                                | —            | Form field name. Inherited from Checkbox Group when unset                           |
| `value`          | `value`              | string                                | `"on"`       | Value submitted with the form. As natively, `value=""` submits an empty string                                                       |
| `form`           | `form`               | string                                | —            | `id` of the `<form>` the field belongs to, when it sits outside it                  |
| `checked`        | `checked`            | boolean                               | `false`      | Controlled checked state                                                            |
| `defaultChecked` | `defaultChecked`     | boolean                               | `false`      | Initially checked (uncontrolled)                                                    |
| `indeterminate`  | `indeterminate`      | boolean                               | `false`      | Some but not all children checked, for "select all"                                 |
| `checkHelptext`  | `checkHelptext`      | string (React: also JSX)              | —            | Help text below the label, exposed as the accessible description                    |
| `hasTile`        | `hasTile`            | boolean                               | `false`      | Bordered tile, clickable edge to edge                                               |
| `inputSize`      | `input-size`         | `"small"` \| `"medium"` \| `"xsmall"` | —            | Size. Unset inherits from the surrounding group or Input Wrapper (medium outside one) |
| `isSwitch`       | `isSwitch`           | boolean                               | `false`      | Renders as a [switch](switch.md)                                                    |
| `labelPosition`  | `labelPosition`      | `"right"` \| `"left"`                 | `"right"`    | Label side                                                                          |
| `hideLabel`      | `hideLabel`          | boolean                               | `false`      | Hides the label visually; screen readers still read it                              |
| `disabled`       | `disabled`           | boolean                               | `false`      | Disables the checkbox                                                               |
| `required`       | `required`           | boolean                               | `false`      | This checkbox must be checked                                                       |
| `hasError`       | `hasError`           | boolean                               | `false`      | Error state only. The error text belongs to a group: for a consent box that must be ticked, wrap it in a [Checkbox Group](checkbox-group.md) and set `errorMessage` there |
| `requiredTag` / `optionalTag` | `requiredTag` / `optionalTag` | boolean           | `false`      | Tag next to the label                                                               |
| `tagText`        | `tagText`            | string                                | —            | Custom tag next to the label                                                        |

## Events

| Event (React) | Event (Elements) | Description               |
| ------------- | ---------------- | ------------------------- |
| `onChange`    | `change`         | The checked state changed |

## Form behaviour

Checkbox and switch behave like native `<input type="checkbox">` in both frameworks:

- `required` means this checkbox must be checked.
- Form reset restores the default state (`defaultChecked`, or `checked` in the markup).
- Inside `<fieldset disabled>` the checkbox is disabled and left out of the form data.
- An unchecked checkbox submits nothing. Setting `checked` from code fires no event.

In tests, check the `:checked` state (`querySelectorAll(':checked')`) rather than the `.checked` property. Elements forwards `data-testid` to the inner input; set `skipForwardTestid` to keep it on `<pkt-checkbox>`.

## Examples

```jsx
import { PktCheckbox } from '@oslokommune/punkt-react'

<PktCheckbox id="terms" name="terms" label="Jeg godtar vilkårene" required />

<PktCheckbox
  id="select-all"
  label="Velg alle"
  checked={allSelected}
  indeterminate={someSelected && !allSelected}
  onChange={handleSelectAll}
/>
```

For several checkboxes, use [Checkbox Group](checkbox-group.md).
