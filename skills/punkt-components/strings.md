# Strings and overrides

All UI text in Punkt comes from one shared catalogue that Elements and React both read. The built-in language is Norwegian Bokmål. Override text for the whole app, for a subtree (React only), or on one component.

## Contents

- Global override
- Per component
- Per subtree (React only)
- Resolution order
- Placeholders
- Namespaces
- Deprecated props

## Global override

Call `setPktStrings()` once at startup. It applies to Elements and React on the same page, and mounted components re-render.

```ts
import { setPktStrings } from '@oslokommune/punkt-react'
// or: import { setPktStrings } from '@oslokommune/punkt-elements'

setPktStrings({
  forms: { optional: 'Frivillig' },
  validation: { valueMissing: 'Du må fylle ut dette feltet' },
})
```

Repeated calls merge. Keys you don't mention keep their default.

## Per component

Every component that renders text takes a `strings` prop that wins over the global override. In Elements every element accepts `strings`, as a JavaScript property or as JSON in the attribute. When a component is built from several elements (for example `pkt-textinput`, which renders `pkt-input-wrapper`), `strings` is passed inwards automatically.

```tsx
<PktSearchInput id="sok" strings={{ searchinput: { placeholder: 'Finn ansatt…' } }} />
```

```html
<pkt-searchinput id="sok" strings='{"searchinput":{"placeholder":"Finn ansatt…"}}'></pkt-searchinput>
```

## Per subtree (React only)

```tsx
import { PktStringsProvider } from '@oslokommune/punkt-react'

<PktStringsProvider strings={{ forms: { optional: 'Kan stå tomt' } }}>
  <PktTextinput id="navn" name="navn" label="Navn" optionalTag />
</PktStringsProvider>
```

Providers can be nested: an inner provider merges on top of the outer one.

## Resolution order

Lowest to highest precedence:

1. Built-in Bokmål text
2. `setPktStrings()`
3. `PktStringsProvider` (React)
4. The component's `strings` prop
5. Deprecated single-string props such as `optionalText` and `searchPlaceholder`

## Placeholders

Text with variables uses `{name}` placeholders. Keep them when you override, or the value is missing from the rendered text.

```ts
setPktStrings({ validation: { rangeUnderflowMin: 'Kan ikke være lavere enn {min}' } })
```

Plurals use a `…One` / `…Other` pair:

```ts
setPktStrings({ fileupload: { fileLabelOne: 'dokument', fileLabelOther: 'dokumenter' } })
```

## Namespaces

The catalogue has two levels: namespace, then key.

| Namespace        | Contents                                                         |
| ---------------- | ---------------------------------------------------------------- |
| `generic`        | `from`, `to`, `close`                                            |
| `forms`          | `optional`, `required`, `readMore`                               |
| `validation`     | Validation messages for all form fields                          |
| `dates`          | Month and day names, `week`, `month`, `year`                     |
| `calendar`       | `prevMonth`, `nextMonth`                                         |
| `datepicker`     | `openPicker`, `deleteDate`                                       |
| `timepicker`     | `hours`, `minutes`, `openPicker`, `prevTime`, `nextTime`         |
| `searchinput`    | `placeholder`, `submit`                                          |
| `listbox`        | Search field, empty list, add value, max reached                 |
| `combobox`       | Status messages for selection, search and the max limit          |
| `phoneinput`     | `countryCode`, `countryList`, `searchPlaceholder`, `noResults`   |
| `countries`      | Country names keyed by ISO code (Phone Input). See below         |
| `countryAliases` | Extra search words per country (Phone Input). See below          |
| `fileupload`     | Drop zone, queue actions, preview and announcements              |
| `backlink`       | `label` (also Breadcrumbs with a single item)                    |
| `breadcrumbs`    | `ariaLabel`                                                      |
| `linkcard`       | `openInNewTab`                                                   |
| `pagination`     | `ariaLabel`, `previous`, `next`, `page`, `currentPage`           |
| `alert`          | `lastUpdated`                                                    |
| `tag`            | `remove`                                                         |
| `card`           | `tagsLabelOne`, `tagsLabelOther` (label for the tag list)        |
| `progressbar`    | `fraction`                                                       |
| `header`         | Search, menu, logo labels, user menu, menu loading and error     |

To see every key and its default, import the catalogue:

```ts
import { pktStringsNb } from '@oslokommune/punkt-react'
console.log(pktStringsNb.validation)
```

### Country names

`countries` holds the country names in Phone Input, keyed by ISO 3166-1 alpha-2 code. It is not part of `pktStringsNb`; the Norwegian defaults are exported as `pktCountryNamesNb`.

`countryAliases` holds extra search words per country that are never shown: names people type that the displayed name doesn't contain, like Holland, England and UK. The Norwegian defaults are `pktCountryAliasesNb`. A value is one word or a list, and an override replaces that country's aliases. The search also matches the ISO code (`GB`, `US`) and the calling code.

Punkt ships English names and aliases. Set both:

```ts
import { pktCountryAliasesEn, pktCountryNamesEn, setPktStrings } from '@oslokommune/punkt-react'

setPktStrings({ countries: pktCountryNamesEn, countryAliases: pktCountryAliasesEn })
```

Partial overrides work like any namespace: `{ countries: { TR: 'Turkey' } }` renames one country. The list is sorted by the language of the closest `lang` attribute (Norwegian if there is none), so set `lang="en"` on the page or around the field when the names are English.

## Deprecated props

Single-string props still work and win over every string layer, but will be removed in a later major version. Use `strings` or `setPktStrings()` in new code:

| Deprecated                                        | Use                                     |
| ------------------------------------------------- | --------------------------------------- |
| `requiredText`, `optionalText`                    | `forms.required`, `forms.optional`      |
| `helptextDropdownButton`                          | `forms.readMore`                        |
| `placeholder` on Search Input                     | `searchinput.placeholder`               |
| `searchPlaceholder` on Header                     | `header.search`                         |
| `ariaLabel` on Back link                          | `backlink.label`                        |
| Calendar `dayStrings`, `monthStrings` and similar | `dates`                                 |
