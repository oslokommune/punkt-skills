# Radio Button

One option among mutually exclusive choices. Always group radio buttons with [Radio Group](radio-group.md), which gives them the fieldset, a shared name and a group value. Which input to choose: [choosing-inputs.md](../punkt-form-design/choosing-inputs.md).

**React:** `PktRadioButton` · **Elements:** `<pkt-radiobutton>` · **Dark mode:** yes

## Props / Attributes

| Prop (React)     | Attribute (Elements) | Type                                  | Default      | Description                                                                          |
| ---------------- | -------------------- | ------------------------------------- | ------------ | ------------------------------------------------------------------------------------ |
| `id`             | `id`                 | string                                | **required** | Unique id                                                                            |
| `label`          | `label`              | string                                | **required** | Label                                                                                |
| `value`          | `value`              | string                                | `"on"`       | Value submitted with the form. As natively, `value=""` submits an empty string                                                        |
| `name`           | `name`               | string                                | —            | Shared by the radios in a group. Inherited from Radio Group when unset               |
| `form`           | `form`               | string                                | —            | `id` of the `<form>` the field belongs to, when it sits outside it                   |
| `checked`        | `checked`            | boolean                               | `false`      | Controlled checked state                                                             |
| `defaultChecked` | `defaultChecked`     | boolean                               | `false`      | Initially checked (uncontrolled)                                                     |
| `checkHelptext`  | `checkHelptext`      | string                                | —            | Help text below the label, exposed as the accessible description                     |
| `hasTile`        | `hasTile`            | boolean                               | `false`      | Bordered tile, clickable edge to edge                                                |
| `inputSize`      | `input-size`         | `"small"` \| `"medium"` \| `"xsmall"` | —            | Size. Unset inherits from the surrounding group or Input Wrapper (medium outside one) |
| `disabled`       | `disabled`           | boolean                               | `false`      | Disables the radio                                                                   |
| `hasError`       | `hasError`           | boolean                               | `false`      | Error state                                                                          |
| `requiredTag` / `optionalTag` | `requiredTag` / `optionalTag` | boolean           | `false`      | Tag next to the label                                                                |
| `tagText`        | `tagText`            | string                                | —            | Custom tag next to the label                                                         |

## Events

| Event (React) | Event (Elements) | Description                    |
| ------------- | ---------------- | ------------------------------ |
| `onChange`    | `change`         | This radio became selected     |

Like a native radio, `change` fires only on the radio that becomes selected. Setting `checked` from code fires no event.

## Form behaviour

Radio buttons behave like native `<input type="radio">` in both frameworks:

- `required` on one radio makes the whole group (same `name` and form) required. It is met once any radio in the group is selected.
- Form reset restores the default selection (`defaultChecked`).
- Inside `<fieldset disabled>` the radios are disabled and left out of the form data.
- A radio without `name` is its own group.

Examples are in [radio-group.md](radio-group.md#examples).
