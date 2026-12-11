# Select

Choose one option from a dropdown list. It wraps the native `<select>` with Punkt's label, help text and error. When a select is the right input: [choosing-inputs.md](../punkt-form-design/choosing-inputs.md).

**React:** `PktSelect` · **Elements:** `<pkt-select>` · **Dark mode:** yes

## Props / Attributes

| Prop (React)       | Attribute (Elements) | Type                                  | Default      | Description                                                                 |
| ------------------ | -------------------- | ------------------------------------- | ------------ | --------------------------------------------------------------------------- |
| `id`               | `id`                 | string                                | **required** | Unique id                                                                   |
| `label`            | `label`              | string                                | **required** | Label. Elements doesn't enforce it, but without it the field has no name    |
| `name`             | `name`               | string                                | `id`         | Form field name                                                             |
| `form`             | `form`               | string                                | —            | `id` of the `<form>` the field belongs to, when it sits outside it          |
| `value`            | `value`              | string                                | —            | Selected value. React also takes the native `<select>` value types          |
| —                  | `options`            | `Array<{ value: string, label: string, selected?: boolean, disabled?: boolean, hidden?: boolean }>` | — | Elements only: options as objects instead of `<option>` children. Wins if both are set |
| `required`         | `required`           | boolean                               | `false`      | A value is required                                                         |
| `disabled`         | `disabled`           | boolean                               | `false`      | Disables the field                                                          |
| `helptext`         | `helptext`           | string                                | —            | Help text below the label                                                   |
| `helptextDropdown` | `helptextDropdown`   | string                                | —            | Expandable help text                                                        |
| `hasError`         | `hasError`           | boolean                               | `false`      | Error state                                                                 |
| `errorMessage`     | `errorMessage`       | string (React: also JSX)              | —            | Error message below the field                                               |
| `requiredTag` / `optionalTag` | `requiredTag` / `optionalTag` | boolean           | `false`      | Tag next to the label                                                       |
| `tagText`          | `tagText`            | string                                | —            | Custom tag next to the label                                                |
| `inputSize`        | `input-size`         | `"xsmall"` \| `"small"` \| `"medium"` | `"medium"`   | Field height                                                                |
| `fullwidth`        | `fullwidth`          | boolean                               | `false`      | Full width                                                                  |
| `inline`           | `inline`             | boolean                               | `false`      | Flows with the page content                                                 |
| `useWrapper`       | `useWrapper`         | boolean                               | `true`       | Wraps the field in Input Wrapper                                            |
| `hasFieldset`      | `hasFieldset`        | boolean                               | —            | Fieldset and legend instead of a label                                      |
| `ariaDescribedby`  | `aria-describedby`   | string                                | —            | `id` of an element that describes the field                                 |
| `ariaLabelledby`   | `aria-labelledby`    | string                                | —            | `id` of an element that labels the field                                    |

React forwards `ref` to the native `<select>`.

## Events

| Event (React) | Event (Elements) | Description                                     |
| ------------- | ---------------- | ----------------------------------------------- |
| `onChange`    | `change`         | The selection changed                           |
| —             | `value-change`   | Elements only: the new value in `detail`        |

## Slots

| Slot    | Description            |
| ------- | ---------------------- |
| default | `<option>` elements    |

## Example

```jsx
<PktSelect id="district" name="district" label="Bydel" hasError={submitted && !district} errorMessage="Velg en bydel">
  <option value="">Velg bydel</option>
  <option value="frogner">Frogner</option>
  <option value="grorud">Grorud</option>
</PktSelect>
```
