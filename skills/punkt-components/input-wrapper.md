# Input Wrapper

Label, help text, error message, character counter and optional/required tags around a form element. Punkt's form fields already use it (through `useWrapper`, on by default), so use it directly only for a custom or third-party field. For groups of checkboxes or radio buttons, use [Checkbox Group](checkbox-group.md) or [Radio Group](radio-group.md) instead.

**React:** `PktInputWrapper` · **Elements:** `<pkt-input-wrapper>` · **Dark mode:** yes

## Props / Attributes

| Prop (React)       | Attribute (Elements) | Type                                  | Default      | Description                                                                                         |
| ------------------ | -------------------- | ------------------------------------- | ------------ | --------------------------------------------------------------------------------------------------- |
| `forId`            | `forId`              | string                                | **required** | `id` of the wrapped field; the label points to it                                                   |
| `label`            | `label`              | string                                | **required** | Label                                                                                               |
| `helptext`         | `helptext`           | string                                | —            | Help text below the label. Elements also takes a `helptext` slot, which can change after render     |
| `helptextDropdown` | `helptextDropdown`   | string                                | —            | Expandable help text                                                                                |
| `hasError`         | `hasError`           | boolean                               | `false`      | Error state                                                                                         |
| `errorMessage`     | `errorMessage`       | string (React: also JSX)              | —            | Error message below the field                                                                       |
| `ariaDescribedby`  | `ariaDescribedby`    | string                                | —            | `id` of an extra element that describes the field                                                   |
| `counter`          | `counter`            | boolean                               | `false`      | Character counter                                                                                   |
| `counterCurrent`   | `counterCurrent`     | number                                | `0`          | Current character count                                                                             |
| `counterMaxLength` | `counterMaxLength`   | number                                | —            | Maximum character count                                                                             |
| `counterPosition`  | `counterPosition`    | `"top"` \| `"bottom"`                 | `"bottom"`   | Where the counter sits                                                                              |
| `requiredTag` / `optionalTag` | `requiredTag` / `optionalTag` | boolean           | `false`      | Tag next to the label                                                                               |
| `tagText`          | `tagText`            | string                                | —            | Custom tag next to the label                                                                        |
| `hasFieldset`      | `hasFieldset`        | boolean                               | `false`      | `fieldset` and `legend` instead of `div` and `label`. The help text, and the error with `hasError`, describe the fieldset |
| `layout`           | `layout`             | `"vertical"` \| `"horizontal"`        | `"vertical"` | Direction of the options in a group. `horizontal` lets them wrap in a row                           |
| `disabled`         | `disabled`           | boolean                               | `false`      | Disabled look. With `hasFieldset`, disables every field in it like `<fieldset disabled>`            |
| `inline`           | `inline`             | boolean                               | `false`      | Flows with the page content                                                                         |
| `useWrapper`       | `useWrapper`         | boolean                               | `true`       | `false` hides label and help text visually; with `hasFieldset` the legend still names the group     |
| `size`             | `input-wrapper-size` | `"small"` \| `"medium"` \| `"xsmall"` | `"medium"`   | Size of label, help text and error. Checkboxes and radio buttons inside inherit it                  |
| `role`             | `role`               | string                                | —            | ARIA role of the wrapper. Use `hasFieldset` for real groups                                         |

How the components that use the wrapper derive `counter` and `hasFieldset`: [forms.md](forms.md#counter-and-fieldset).

## Events

| Event (React) | Event (Elements) | Description                                                                    |
| ------------- | ---------------- | ------------------------------------------------------------------------------ |
| —             | `toggleHelpText` | Elements only: the expandable help text opened or closed. `detail.isOpen`      |

## Slots

| Slot       | Description                                                  |
| ---------- | ------------------------------------------------------------ |
| default    | The field or fields to wrap                                  |
| `helptext` | Elements only. Rich help text instead of the `helptext` attribute |

## Examples

```jsx
import { PktInputWrapper } from '@oslokommune/punkt-react'

<PktInputWrapper
  forId="orgnr"
  label="Organisasjonsnummer"
  helptext="Ni siffer"
  hasError={!!error}
  errorMessage={<>Ugyldig nummer. <a href="/hjelp/orgnr">Se eksempler</a></>}
>
  <MyMaskedInput id="orgnr" name="orgnr" />
</PktInputWrapper>
```

```html
<pkt-input-wrapper forId="orgnr" label="Organisasjonsnummer" helptext="Ni siffer">
  <input type="text" id="orgnr" name="orgnr" />
</pkt-input-wrapper>
```
