# Phone Input

Phone Input collects a phone number with its country code. The user picks the country code from a searchable list or types it, then types the number. The field always starts at `+47`.

## Availability

| Package        | Available | Tag / Import                                                                                   |
| -------------- | --------- | ---------------------------------------------------------------------------------------------- |
| React          | Yes       | `<PktPhoneInput>` — `import { PktPhoneInput } from '@oslokommune/punkt-react'`                 |
| Elements       | Yes       | `<pkt-phoneinput>` — `import '@oslokommune/punkt-elements/dist/pkt-phoneinput.js'`             |
| Elements (CDN) | Yes       | `<script src="https://punkt-cdn.oslo.kommune.no/20/elements/pkt-phoneinput.js" type="module">` |

Dark mode: Yes

**Note:** The React component is pure React, not a wrapper around the web component.

## Value

The value is the full number: the country code followed by the number without spaces or separators, e.g. `+4712345678`. That is what the form submits under `name` and what `change` reports. The field the user types in keeps their own spacing (`123 45 678`).

- A value with a known country code (`+4612345678`) sets both fields.
- A value without `+` (`12345678`) gets the code from `countryCode`, `+47` unless set.
- An empty number gives an empty value, whatever the country code is.

Calling codes are shared by several countries (+1, +7, +44, +47 and more). The list is keyed on the country, so picking Svalbard keeps Svalbard checked, but the value is `+47…` either way.

## Interaction

- **Typing the code:** the country code field is editable. Digits filter the list by calling code (`4` shows +40 to +49x). Letters search country names. Tab or a click elsewhere accepts an exact calling code and restores the previous one otherwise. Enter picks the first match. Escape restores the previous code.
- **Picking from the list:** a click on the code or the chevron opens the list, scrolled to the selected country. The search field at the top searches names and codes. Choosing a country moves focus to the number field.
- **Pasting a full number:** typing or pasting `+46 70 123 45 67` into the number field moves `+46` to the country code field.
- **A number in the code field:** more than three digits can't be a calling code, so once typing stops for a moment the number moves to the number field (and a leading `+46` becomes the code). This catches the iPhone keyboard's number suggestion when the code field has focus.
- **Autofill:** the number field gets `autocomplete="tel"`. When a browser fills in the full number with its calling code, the code moves to the code field. The code field has autofill off: the iPhone fills it with a code the user typed earlier, not the number's code. The iPhone only fills in the national number when it's from the phone's own country, so the selected code stays.

The country list shows on top of the edges of modals, cards and `overflow` containers, closes when
another dropdown opens, and Escape closes it without closing a surrounding modal. See "Dropdowns in
modals, cards and scroll containers" in SKILL.md.

## Usage guidelines

**Use phone input when:**

- The number may be foreign, or the country code must be stored with it

**Avoid phone input when:**

- Only Norwegian numbers are accepted — use Text Input with `type="tel"`

**Content guidelines:**

- Name the number the user should give ("Mobilnummer"), not just "Telefon"
- The component does not validate number length or format. Validate on submit and explain the rule in the help text

## Props / Attributes

| Prop (React)       | Attribute (Elements) | Type                                  | Default    | Description                                                            |
| ------------------ | -------------------- | ------------------------------------- | ---------- | ---------------------------------------------------------------------- |
| `id`               | `id`                 | string                                | —          | Unique identifier (required in React)                                  |
| `label`            | `label`              | string                                | —          | Label above the field (required in React)                              |
| `name`             | `name`               | string                                | `id`       | Form field name                                                        |
| `form`             | `form`               | string                                | —          | `id` of the `<form>` the field belongs to, when it sits outside it     |
| `value`            | `value`              | string                                | —          | Full number, e.g. `+4712345678`                                        |
| `defaultValue`     | —                    | string                                | —          | Initial value, uncontrolled (React only)                               |
| `countryCode`      | `country-code`       | string                                | `"+47"`    | Starting country code. A code in `value` wins                          |
| `placeholder`      | `placeholder`        | string                                | —          | Hint in the number field                                               |
| `autoComplete`     | `autocomplete`       | string                                | `"tel"`    | Applies to the number field (`tel`); the code field is always `off`             |
| `readOnly`         | `readonly`           | boolean                               | `false`    | Read only                                                              |
| `required`         | `required`           | boolean                               | `false`    | The number is required                                                 |
| `pattern`          | `pattern`            | string                                | —          | Regular expression the number must match, like the native `pattern` attribute. Checks the number field, without the country code |
| `disabled`         | `disabled`           | boolean                               | `false`    | Disables both fields                                                   |
| `helptext`         | `helptext`           | string                                | —          | Help text below the label                                              |
| `helptextDropdown` | `helptextDropdown`   | string                                | —          | Expandable help text                                                   |
| `hasError`         | `hasError`           | boolean                               | `false`    | Error state                                                            |
| `errorMessage`     | `errorMessage`       | string                                | —          | Error message below the field                                          |
| `requiredTag`      | `requiredTag`        | boolean                               | `false`    | Show "Må fylles ut" tag                                                |
| `optionalTag`      | `optionalTag`        | boolean                               | `false`    | Show "Valgfritt" tag                                                   |
| `tagText`          | `tagText`            | string                                | —          | Custom tag next to the label                                           |
| `fullwidth`        | `fullwidth`          | boolean                               | `false`    | Fill the parent instead of the fixed field width                       |
| `inline`           | `inline`             | boolean                               | `false`    | Inline layout                                                          |
| `useWrapper`       | `useWrapper`         | boolean                               | `true`     | Show label and help text                                               |
| `inputSize`        | `input-size`         | `"xsmall"` \| `"small"` \| `"medium"` | `"medium"` | Field height and width (260/280/312px); the country list follows it    |
| `ariaDescribedby`  | `aria-describedby`   | string                                | —          | ID of an element describing the field                                  |
| `strings`          | `strings`            | TPktStringsOverride                   | —          | Overrides text. See [Strings](strings.md)                              |

## Events

| Event (React)   | Event (Elements) | Description                                                           |
| --------------- | ---------------- | --------------------------------------------------------------------- |
| `onChange`      | `change`         | The full number changed. In React `e.target.value` is the full number |
| `onValueChange` | `value-change`   | The full number (`string` in React, `CustomEvent.detail` in Elements) |
| —               | `input`          | Each keystroke in the number field (Elements)                         |
| `onFocus`       | `focus`          | Focus enters the component from outside                               |
| `onBlur`        | `blur`           | Focus leaves the component                                            |

## Examples

```jsx
<PktPhoneInput id="mobile" name="mobile" label="Mobilnummer" required />

<PktPhoneInput id="phone" label="Telefon" defaultValue="+4612345678" />

const [phone, setPhone] = useState('')
<PktPhoneInput id="phone" label="Telefon" value={phone} onValueChange={setPhone} />
```

```html
<pkt-phoneinput id="mobile" name="mobile" label="Mobilnummer" required></pkt-phoneinput>

<pkt-phoneinput id="phone" label="Telefon" country-code="+46"></pkt-phoneinput>
```

React Hook Form works with `register`: `<PktPhoneInput id="phone" label="Telefon" {...register('phone')} />`.

## Language

Country names come from the `countries` strings namespace and hidden search words from `countryAliases` (Holland, England, UK, USA). Norwegian is built in, and Punkt ships English as `pktCountryNamesEn` and `pktCountryAliasesEn`. The list is sorted by the closest `lang` attribute (Norwegian if none). The search ignores accents, so `cote` finds Côte d'Ivoire, and also matches ISO codes (`gb`) and calling codes. An English field also needs the component's own texts:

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

In Elements, set the same object on the `strings` property, or pass it to `setPktStrings()` for the whole app. See [Strings](strings.md).

## Accessibility

- The country code field is a combobox named "Landkode, {label}". The label belongs to the number field.
- Arrow down moves into the list, Escape closes it, and Home, End and the arrow keys move between countries. Tab leaves the list for the number field, Shift+Tab for the country code. Typing letters in the list jumps to the first country whose name starts with them.
- Flags are emoji and hidden from screen readers, so an option reads "+47 Norge". On Windows they show as two-letter codes; the calling code and name are always there.
- "Ingen treff i søket" is announced in a polite live region. The number of matches is not announced, like Combobox.
- Wrap English names in `lang="en"`, which also makes screen readers pronounce them in English.
