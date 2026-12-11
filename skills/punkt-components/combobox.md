# Combobox

Text field with a dropdown list: the user filters by typing, picks one or several options, and can add their own values. When to use it instead of radio buttons, select or checkboxes: [choosing-inputs.md](../punkt-form-design/choosing-inputs.md).

**React:** `PktCombobox` · **Elements:** `<pkt-combobox>` · **Dark mode:** yes

## Contents

- Props / Attributes
- Option object
- Events
- Testing
- Examples

## Props / Attributes

| Prop (React)       | Attribute (Elements) | Type                                         | Default        | Description                                                          |
| ------------------ | -------------------- | -------------------------------------------- | -------------- | -------------------------------------------------------------------- |
| `id`               | `id`                 | string                                       | **required**   | Unique id                                                            |
| `label`            | `label`              | string                                       | —              | Label above the field                                                |
| `name`             | `name`               | string                                       | —              | Form field name                                                      |
| `form`             | `form`               | string                                       | —              | `id` of the `<form>` the field belongs to, when it sits outside it   |
| `options`          | `options`            | `Array<Option>`                              | `[]`           | Current options (see below)                                          |
| `defaultOptions`   | `default-options`    | `Array<Option>`                              | `[]`           | Initial options; the component doesn't change this list             |
| `value`            | `value`              | `string` \| `string[]`                       | —              | Selected value: a string, or an array with `multiple`                |
| `defaultValue`     | —                    | `string` \| `string[]`                       | —              | React only: initial value of an uncontrolled field                   |
| `multiple`         | `multiple`           | boolean                                      | `false`        | Several selections, shown as tags                                    |
| `maxlength`        | `maxlength`          | number                                       | —              | Max number of selections with `multiple`                             |
| `tagPlacement`     | `tag-placement`      | `"inside"` \| `"outside"`                    | —              | Where the tags sit with `multiple`                                   |
| `typeahead`        | `typeahead`          | boolean                                      | `false`        | Completes the text from the options                                  |
| `includeSearch`    | `include-search`     | boolean                                      | `false`        | Search field inside the dropdown                                     |
| `searchPlaceholder`| `search-placeholder` | string                                       | `"Søk…"`       | Placeholder of that search field. Prefer `strings` ([strings.md](strings.md)) |
| `allowUserInput`   | `allow-user-input`   | boolean                                      | `false`        | Lets the user add their own values                                   |
| `displayValueAs`   | `display-value-as`   | `"label"` \| `"value"` \| `"prefixAndValue"` | `"label"`      | How the selected value is shown                                      |
| `placeholder`      | `placeholder`        | string                                       | —              | Hint when empty                                                      |
| `helptext`         | `helptext`           | string                                       | —              | Help text below the label                                            |
| `helptextDropdown` | `helptextDropdown`   | string                                       | —              | Expandable help text                                                 |
| `required`         | `required`           | boolean                                      | `false`        | Field is required                                                    |
| `disabled`         | `disabled`           | boolean                                      | `false`        | Disables the field                                                   |
| `hasError`         | `hasError`           | boolean                                      | `false`        | Error state, sets `aria-invalid`                                     |
| `errorMessage`     | `errorMessage`       | string                                       | —              | Error message, added to `aria-describedby`                           |
| `requiredTag` / `optionalTag` | `requiredTag` / `optionalTag` | boolean          | `false`        | Tag next to the label                                                |
| `tagText`          | `tagText`            | string                                       | —              | Custom tag next to the label                                         |
| `fullwidth`        | `fullwidth`          | boolean                                      | `false`        | Full width                                                           |
| `inputSize`        | `input-size`         | `"xsmall"` \| `"small"` \| `"medium"`        | `"medium"`     | Field height; the option list follows it                             |
| `ariaDescribedby`  | `aria-describedby`   | string                                       | —              | `id` of an extra element describing the field                        |

With no options, the list shows an empty-list banner. Hide it with `strings={{ listbox: { empty: '' } }}`. The dropdown shows on top of modal and container edges: see [forms.md](forms.md#dropdowns-in-modals-cards-and-scroll-containers).

## Option object

```ts
{
  value: string           // submitted value (required)
  label?: string          // display text
  prefix?: string         // text before the label
  description?: string
  disabled?: boolean
  selected?: boolean      // pre-selected
  tagSkinColor?: string   // any Tag skin (see tag.md); default "blue-light"
}
```

## Events

| Event (React)   | Event (Elements) | Description                                                                                  |
| --------------- | ---------------- | -------------------------------------------------------------------------------------------- |
| `onChange`      | `change`         | The selection changed                                                                        |
| `onValueChange` | `value-change`   | The new value. React: `string[]`. Elements: `detail` is a string, or an array with `multiple` |
| —               | `search`         | Elements only: the search text changed. `detail` is the text. Doesn't bubble                 |

## Testing

The `role="combobox"` element is the field to click. The `role="listbox"` element is `<ul class="pkt-listbox__options">` with id `{id}-listbox`; the search field and banners sit beside it inside `.pkt-listbox`, which has `pkt-listbox__open` while open.

## Examples

```jsx
import { PktCombobox } from '@oslokommune/punkt-react'

<PktCombobox
  id="districts"
  name="districts"
  label="Bydeler"
  multiple
  maxlength={3}
  helptext="Velg opptil tre bydeler"
  options={[
    { value: 'frogner', label: 'Frogner' },
    { value: 'gamle-oslo', label: 'Gamle Oslo' },
    { value: 'grorud', label: 'Grorud' },
  ]}
  onValueChange={setDistricts}
/>
```

`options` is an array, so in Elements set it as a property:

```html
<pkt-combobox id="districts" name="districts" label="Bydeler" multiple include-search></pkt-combobox>
<script>
  document.querySelector('#districts').options = [
    { value: 'frogner', label: 'Frogner' },
    { value: 'gamle-oslo', label: 'Gamle Oslo' },
  ]
</script>
```
