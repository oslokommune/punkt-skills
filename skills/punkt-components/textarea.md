# Textarea

Longer free text over several lines, such as descriptions, comments or messages. For one line, use [Text Input](textinput.md).

**React:** `PktTextarea` · **Elements:** `<pkt-textarea>` · **Dark mode:** yes

## Props / Attributes

| Prop (React)       | Attribute (Elements) | Type                                  | Default      | Description                                                                              |
| ------------------ | -------------------- | ------------------------------------- | ------------ | ---------------------------------------------------------------------------------------- |
| `id`               | `id`                 | string                                | **required** | Unique id                                                                                |
| `label`            | `label`              | string                                | **required** | Label. Elements doesn't enforce it, but without it the field has no name                 |
| `name`             | `name`               | string                                | `id`         | Form field name                                                                          |
| `form`             | `form`               | string                                | —            | `id` of the `<form>` the field belongs to, when it sits outside it                       |
| `value`            | `value`              | string                                | —            | Value                                                                                    |
| `placeholder`      | `placeholder`        | string                                | —            | Hint when empty. Never the only instruction                                              |
| `rows`             | `rows`               | number                                | —            | Visible rows                                                                             |
| `cols`             | `cols`               | number                                | —            | Visible width in characters. `fullwidth` wins                                            |
| `minLength`        | `minlength`          | number                                | —            | Minimum characters for the field to be valid                                             |
| `maxLength`        | `maxlength`          | number                                | —            | Maximum characters; the browser stops input there. For a counter that doesn't block, use `counterMaxLength` |
| `counter`          | `counter`            | boolean                               | derived      | Character counter ([forms.md](forms.md#counter-and-fieldset))                            |
| `counterMaxLength` | `counterMaxLength`   | number                                | —            | Limit shown by the counter                                                               |
| `readOnly`         | `readonly`           | boolean                               | `false`      | Can be read and focused but not changed. Still submitted                                 |
| `autoComplete`     | `autocomplete`       | string                                | `"off"`      | Native autocomplete                                                                      |
| `required`         | `required`           | boolean                               | `false`      | Field is required                                                                        |
| `disabled`         | `disabled`           | boolean                               | `false`      | Disables the field                                                                       |
| `helptext`         | `helptext`           | string                                | —            | Help text below the label                                                                |
| `helptextDropdown` | `helptextDropdown`   | string                                | —            | Expandable help text                                                                     |
| `hasError`         | `hasError`           | boolean                               | `false`      | Error state                                                                              |
| `errorMessage`     | `errorMessage`       | string (React: also JSX)              | —            | Error message below the field                                                            |
| `requiredTag` / `optionalTag` | `requiredTag` / `optionalTag` | boolean           | `false`      | Tag next to the label                                                                    |
| `tagText`          | `tagText`            | string                                | —            | Custom tag next to the label                                                             |
| `inputSize`        | `input-size`         | `"xsmall"` \| `"small"` \| `"medium"` | `"medium"`   | Field size                                                                               |
| `fullwidth`        | `fullwidth`          | boolean                               | `false`      | Full width                                                                               |
| `inline`           | `inline`             | boolean                               | `false`      | Flows with the page content                                                              |
| `useWrapper`       | `useWrapper`         | boolean                               | `true`       | Shows label, help text and wrapper                                                       |
| `hasFieldset`      | `hasFieldset`        | boolean                               | derived      | Fieldset and legend instead of a label                                                   |
| `ariaDescribedby`  | `aria-describedby`   | string                                | —            | `id` of an element that describes the field                                              |
| `ariaLabelledby`   | `aria-labelledby`    | string                                | —            | `id` of an element that labels the field                                                 |

React forwards `ref` to the native `<textarea>`. Deprecated (React): `autocomplete` → `autoComplete`.

## Events

| Event (React) | Event (Elements) | Description           |
| ------------- | ---------------- | --------------------- |
| `onChange`    | `change`         | The value changed     |
| —             | `value-change`   | Elements only: the new value in `detail` |

## Example

```jsx
<PktTextarea
  id="comment"
  name="comment"
  label="Kommentar"
  helptext="Maks 500 tegn"
  counterMaxLength={500}
  rows={5}
/>
```
