# Phone Input

A phone number with its country code. The user picks the code from a searchable list or types it, then types the number. It starts at `+47`. For Norwegian numbers only, use [Text Input](textinput.md) with `type="tel"`.

**React:** `PktPhoneInput` · **Elements:** `<pkt-phoneinput>` · **Dark mode:** yes

## Contents

- Value
- Interaction
- Props / Attributes
- Events
- Language
- Examples

## Value

The value is the country code plus the number with no spaces, for example `+4712345678`. That is what the form submits under `name` and what `change` reports. The visible number field keeps the user's own spacing.

- A value with a known code (`+4612345678`) sets both fields.
- A value without `+` (`12345678`) gets the code from `countryCode`.
- An empty number gives an empty value, whatever the code.

Several countries share a calling code (+1, +7, +44, +47 …). The list is keyed by country, so picking Svalbard keeps Svalbard selected, but the value is `+47…` either way.

The component doesn't check the number's length or format. Set `pattern` or validate on submit, and explain the rule in the help text. Name the number you ask for ("Mobilnummer"), not just "Telefon".

## Interaction

- Digits in the code field filter the list by calling code; letters search country names. Enter picks the first match, Escape restores the previous code.
- A click on the code or chevron opens the list. Picking a country moves focus to the number field.
- Typing or pasting `+46 70 123 45 67` into the number field moves `+46` to the code field. Browser autofill of a full number does the same.
- The list shows on top of modal and container edges: see [forms.md](forms.md#dropdowns-in-modals-cards-and-scroll-containers).

## Props / Attributes

| Prop (React)       | Attribute (Elements) | Type                                  | Default      | Description                                                         |
| ------------------ | -------------------- | ------------------------------------- | ------------ | ------------------------------------------------------------------- |
| `id`               | `id`                 | string                                | **required** | Unique id                                                           |
| `label`            | `label`              | string                                | **required** | Label. The code field is named "Landkode, {label}"                  |
| `name`             | `name`               | string                                | `id`         | Form field name                                                     |
| `form`             | `form`               | string                                | —            | `id` of the `<form>` the field belongs to, when it sits outside it  |
| `value`            | `value`              | string                                | —            | Full number, for example `+4712345678`                              |
| `defaultValue`     | —                    | string                                | —            | React only: initial value, uncontrolled                             |
| `countryCode`      | `country-code`       | string                                | `"+47"`      | Starting code. A code in `value` wins                               |
| `placeholder`      | `placeholder`        | string                                | —            | Hint in the number field                                            |
| `pattern`          | `pattern`            | string                                | —            | Regular expression for the number, without the country code         |
| `required`         | `required`           | boolean                               | `false`      | The number is required                                              |
| `readOnly`         | `readonly`           | boolean                               | `false`      | Read only                                                           |
| `disabled`         | `disabled`           | boolean                               | `false`      | Disables both fields                                                |
| `autoComplete`     | `autocomplete`       | string                                | `"tel"`      | For the number field; the code field always has autofill off        |
| `helptext`         | `helptext`           | string                                | —            | Help text below the label                                           |
| `helptextDropdown` | `helptextDropdown`   | string                                | —            | Expandable help text                                                |
| `hasError`         | `hasError`           | boolean                               | `false`      | Error state                                                         |
| `errorMessage`     | `errorMessage`       | string                                | —            | Error message below the field                                       |
| `requiredTag` / `optionalTag` | `requiredTag` / `optionalTag` | boolean           | `false`      | Tag next to the label                                               |
| `tagText`          | `tagText`            | string                                | —            | Custom tag next to the label                                        |
| `inputSize`        | `input-size`         | `"xsmall"` \| `"small"` \| `"medium"` | `"medium"`   | Height and width (260, 280 or 312px); the list follows it           |
| `fullwidth`        | `fullwidth`          | boolean                               | `false`      | Fills the parent                                                    |
| `inline`           | `inline`             | boolean                               | `false`      | Inline layout                                                       |
| `useWrapper`       | `useWrapper`         | boolean                               | `true`       | Shows label and help text                                           |
| `ariaDescribedby`  | `aria-describedby`   | string                                | —            | `id` of an element describing the field                             |
| `strings`          | `strings`            | object                                | —            | Texts ([strings.md](strings.md))                                    |

## Events

| Event (React)   | Event (Elements) | Description                                                           |
| --------------- | ---------------- | --------------------------------------------------------------------- |
| `onChange`      | `change`         | The full number changed. In React `e.target.value` is the full number |
| `onValueChange` | `value-change`   | The full number. React: a string. Elements: `detail`                  |
| —               | `input`          | Elements only: each keystroke in the number field                     |
| `onFocus`       | `focus`          | Focus enters the component from outside                               |
| `onBlur`        | `blur`           | Focus leaves the component                                            |

## Language

Country names come from the `countries` strings and hidden search words (Holland, England, UK, USA) from `countryAliases`. Norwegian is built in; Punkt ships English as `pktCountryNamesEn` and `pktCountryAliasesEn`. The list is sorted by the closest `lang` attribute. The search ignores accents (`cote` finds Côte d'Ivoire) and also matches ISO codes and calling codes. An English field needs the component's own texts too, and `lang="en"` so screen readers pronounce the names in English:

```jsx
import { PktPhoneInput, pktCountryAliasesEn, pktCountryNamesEn } from '@oslokommune/punkt-react'

const english = {
  countries: pktCountryNamesEn,
  countryAliases: pktCountryAliasesEn,
  listbox: { searchLabel: 'Search the list' },
  phoneinput: {
    countryCode: 'Country code',
    countryList: 'Country codes',
    searchPlaceholder: 'Search for a country',
    noResults: 'No matches',
  },
}

<div lang="en">
  <PktPhoneInput id="phone" label="Phone number" strings={english} />
</div>
```

In Elements, set the same object as the `strings` property, or pass it to `setPktStrings()` for the whole app.

## Examples

```jsx
<PktPhoneInput id="mobile" name="mobile" label="Mobilnummer" required />

const [phone, setPhone] = useState('')
<PktPhoneInput id="phone" label="Mobilnummer" value={phone} onValueChange={setPhone} />

<PktPhoneInput id="phone" label="Mobilnummer" {...register('phone')} />
```

```html
<pkt-phoneinput id="phone" name="phone" label="Mobilnummer" country-code="+46"></pkt-phoneinput>
```
