# Text Input

One line of free text: names, e-mail, phone numbers, national ids, amounts, search. For longer text use [Textarea](textarea.md). Labels, help text, widths and optional/required marking: [labels-and-help.md](../punkt-form-design/labels-and-help.md) and [structure-and-layout.md](../punkt-form-design/structure-and-layout.md).

**React:** `PktTextinput` · **Elements:** `<pkt-textinput>` · **Dark mode:** yes

Use the right `type` (`email`, `tel`, `number` …) for the mobile keyboard, and `autoComplete` for personal data (`"off"` when asking about someone other than the user). `type="search"` gives a search field with a search icon; it covers most search needs.

## Props / Attributes

| Prop (React)       | Attribute (Elements) | Type                                  | Default      | Description                                                              |
| ------------------ | -------------------- | ------------------------------------- | ------------ | ------------------------------------------------------------------------ |
| `id`               | `id`                 | string                                | **required** | Unique id                                                                |
| `label`            | `label`              | string                                | **required** | Label                                                                    |
| `name`             | `name`               | string                                | —            | Form field name                                                          |
| `form`             | `form`               | string                                | —            | `id` of the `<form>` the field belongs to, when it sits outside it       |
| `type`             | `type`               | `"text"` \| `"email"` \| `"tel"` \| `"password"` \| `"number"` \| `"search"` \| `"url"` \| `"date"` \| `"datetime-local"` \| `"time"` \| `"month"` \| `"week"` \| `"color"` \| `"file"` | `"text"` | Native input type |
| `value`            | `value`              | string                                | —            | Value                                                                    |
| `placeholder`      | `placeholder`        | string                                | —            | Hint when empty. Never the only instruction                              |
| `prefix`           | `prefix`             | string                                | —            | Text before the field, such as a fixed code                              |
| `suffix`           | `suffix`             | string                                | —            | Text after the field, such as a unit                                     |
| `iconNameRight`    | `iconNameRight`      | string (icon name)                    | —            | Icon on the right                                                        |
| `omitSearchIcon`   | `omitSearchIcon`     | boolean                               | `false`      | No search icon with `type="search"`                                      |
| `size`             | `size`               | number                                | —            | Width in characters (native `size`), not the height                      |
| `required`         | `required`           | boolean                               | `false`      | Field is required                                                        |
| `minLength`        | `minlength`          | number                                | —            | Minimum characters                                                       |
| `maxLength`        | `maxlength`          | number                                | —            | Maximum characters                                                       |
| `pattern`          | `pattern`            | string                                | —            | Regular expression the value must match, as on a native input (text, search, url, tel, email, password) |
| `min`, `max`, `step` | `min`, `max`, `step` | number \| string                    | —            | As on a native input                                                     |
| `counter`          | `counter`            | boolean                               | derived      | Character counter ([forms.md](forms.md#counter-and-fieldset))            |
| `counterMaxLength` | `counterMaxLength`   | number                                | —            | Limit shown by the counter                                               |
| `readOnly`         | `readonly`           | boolean                               | `false`      | Can't be changed                                                         |
| `autoComplete`     | `autocomplete`       | string                                | `"off"`      | Native autocomplete                                                      |
| `inputMode`        | `inputmode`          | string                                | —            | Native `inputmode`: the on-screen keyboard, such as `numeric` for a postcode |
| `disabled`         | `disabled`           | boolean                               | `false`      | Disables the field                                                       |
| `helptext`         | `helptext`           | string                                | —            | Help text below the label                                                |
| `helptextDropdown` | `helptextDropdown`   | string                                | —            | Expandable help text                                                     |
| `hasError`         | `hasError`           | boolean                               | `false`      | Error state                                                              |
| `errorMessage`     | `errorMessage`       | string (React: also JSX)              | —            | Error message below the field                                            |
| `requiredTag` / `optionalTag` | `requiredTag` / `optionalTag` | boolean           | `false`      | Tag next to the label                                                    |
| `tagText`          | `tagText`            | string                                | —            | Custom tag next to the label                                             |
| `inputSize`        | `input-size`         | `"xsmall"` \| `"small"` \| `"medium"` | `"medium"`   | Field height                                                             |
| `fullwidth`        | `fullwidth`          | boolean                               | `false`      | Full width                                                               |
| `inline`           | `inline`             | boolean                               | `false`      | Inline field                                                             |
| `useWrapper`       | `useWrapper`         | boolean                               | `true`       | Shows label, help text and wrapper                                       |
| `hasFieldset`      | `hasFieldset`        | boolean                               | derived      | Fieldset and legend instead of a label                                   |
| `ariaDescribedby`  | `aria-describedby`   | string                                | —            | `id` of an element that describes the field                              |
| `ariaLabelledby`   | `aria-labelledby`    | string                                | —            | `id` of an element that labels the field                                 |

React forwards `ref` to the native `<input>`. Deprecated (React): `autocomplete` → `autoComplete`, `readonly` → `readOnly`.

## Events

| Event (React) | Event (Elements) | Description                               |
| ------------- | ---------------- | ----------------------------------------- |
| `onChange`    | `change`         | The value changed                         |
| —             | `value-change`   | Elements only: the new value in `detail`  |

## Examples

```jsx
import { PktTextinput } from '@oslokommune/punkt-react'

<PktTextinput id="email" name="email" label="E-post" type="email" autoComplete="email" required />

<PktTextinput
  id="phone"
  name="phone"
  label="Telefonnummer"
  type="tel"
  autoComplete="tel"
  hasError={!!phoneError}
  errorMessage={phoneError}
/>

<PktTextinput id="amount" name="amount" label="Beløp" type="number" suffix="kr" inputSize="small" />
```

```html
<pkt-textinput id="title" name="title" label="Tittel" counterMaxLength="100" requiredTag required></pkt-textinput>
```
