# Datepicker

Lets the user type a date or pick it from a calendar: one date, several dates, or a period. Explain the format and any limits in the help text.

**React:** `PktDatepicker` · **Elements:** `<pkt-datepicker>` · **Dark mode:** yes

## Props / Attributes

| Prop (React)       | Attribute (Elements) | Type                                  | Default        | Description                                                                              |
| ------------------ | -------------------- | ------------------------------------- | -------------- | ---------------------------------------------------------------------------------------- |
| `id`               | `id`                 | string                                | **required**   | Unique id                                                                                |
| `label`            | `label`              | string                                | **required**   | Label above the field                                                                    |
| `name`             | `name`               | string                                | `id`           | Form field name                                                                          |
| `form`             | `form`               | string                                | —              | `id` of the `<form>` the field belongs to, when it sits outside it                       |
| `value`            | `value`              | string (ISO date)                     | —              | Selected value, comma-separated with `multiple` or `range`. React also takes `string[]`  |
| `multiple`         | `multiple`           | boolean                               | `false`        | Several dates                                                                            |
| `maxlength`        | `maxlength`          | number                                | —              | Max number of dates with `multiple`. `0` means no limit                                  |
| `range`            | `range`              | boolean                               | `false`        | A period, from and to                                                                    |
| `showRangeLabels`  | `show-range-labels`  | boolean                               | `false`        | From/to labels in range mode                                                             |
| `min`              | `min`                | string (ISO date)                     | —              | Earliest allowed date                                                                    |
| `max`              | `max`                | string (ISO date)                     | —              | Latest allowed date                                                                      |
| `minBehavior`      | `min-behavior`       | `"block"` \| `"disable"`              | `"block"`      | `"disable"` lets the user page past `min`. Days before it are disabled                   |
| `maxBehavior`      | `max-behavior`       | `"block"` \| `"disable"`              | `"block"`      | `"disable"` lets the user page past `max`. Days after it are disabled                    |
| `minNotice`        | `min-notice`         | string                                | —              | Text at the top of the calendar in months with days before `min`. Needs `"disable"`      |
| `maxNotice`        | `max-notice`         | string                                | —              | Text at the top of the calendar in months with days after `max`. Needs `"disable"`       |
| `excludedates`     | `excludedates`       | `string[]` (ISO dates)                | —              | Dates that can't be picked. The Elements attribute is comma-separated                    |
| `excludeweekdays`  | `excludeweekdays`    | `string[]`                            | —              | Weekdays that can't be picked (1 to 7). The Elements attribute is comma-separated           |
| `dateformat`       | `dateformat`         | string                                | `"dd.MM.yyyy"` | Format of the dates in the tags of `multiple`. The typed fields are native `<input type="date">` (text on iOS), so their format follows the browser's language |
| `weeknumbers`      | `weeknumbers`        | boolean                               | `false`        | Week numbers in the calendar                                                             |
| `withcontrols`     | `withcontrols`       | boolean                               | `false`        | Month and year dropdowns in the calendar                                                 |
| `currentmonth`     | `currentmonth`       | string (ISO date)                     | —              | Month the calendar opens on                                                              |
| `today`            | `today`              | string (ISO date)                     | —              | Overrides "today", for example in snapshot tests                                         |
| `calendarOpen`     | `calendar-open`      | boolean                               | `false`        | Calendar is open                                                                         |
| `counter`          | `counter`            | boolean                               | derived        | Date counter. Unset, it shows with `multiple` and a `maxlength` above 0. `false` hides it |
| `helptext`         | `helptext`           | string                                | —              | Help text below the label                                                                |
| `helptextDropdown` | `helptextDropdown`   | string                                | —              | Expandable help text                                                                     |
| `required`         | `required`           | boolean                               | `false`        | Field is required                                                                        |
| `disabled`         | `disabled`           | boolean                               | `false`        | Disables the datepicker                                                                  |
| `hasError`         | `hasError`           | boolean                               | `false`        | Error state                                                                              |
| `errorMessage`     | `errorMessage`       | string                                | —              | Error message below the field                                                            |
| `requiredTag` / `optionalTag` | `requiredTag` / `optionalTag` | boolean           | `false`        | Tag next to the label                                                                    |
| `tagText`          | `tagText`            | string                                | —              | Custom tag next to the label                                                             |
| `fullwidth`        | `fullwidth`          | boolean                               | `false`        | Full width                                                                               |
| `inputSize`        | `input-size`         | `"xsmall"` \| `"small"` \| `"medium"` | `"medium"`     | Field height                                                                             |
| `inline`           | `inline`             | boolean                               | `false`        | Flows with the surrounding text                                                          |
| `useWrapper`       | `useWrapper`         | boolean                               | `true`         | Shows label, help text and wrapper                                                       |
| `hasFieldset`      | `hasFieldset`        | boolean                               | derived        | Fieldset and legend instead of a label                                                   |
| `ariaDescribedby`  | `aria-describedby`   | string                                | —              | `id` of an element that describes the field                                              |

The calendar shows on top of modal and container edges: see [forms.md](forms.md#dropdowns-in-modals-cards-and-scroll-containers).

## Limits that explain themselves

By default the calendar stops paging at `min` and `max`, so the user never sees why a period is unavailable. With `minBehavior="disable"` or `maxBehavior="disable"` the user can page past the limit, the days outside it are disabled, and `minNotice` or `maxNotice` explains why. Each notice is a short plain-text sentence, shown as an info alert in size `xsmall` at the top of the calendar, only in months that have days outside the limit. The alerts sit in one status region and don't announce themselves. The notice also describes the date grid, so it is read when focus enters the grid. A date typed outside the limit is still rejected by validation.

The calendar opens on the last selected date, then `currentmonth`, then today. A start month outside `min` or `max` moves to the limit, so the calendar never opens on a month where nothing can be picked. The one exception is a `currentmonth` set outside a limit with `"disable"`, which is kept.

```tsx
<PktDatepicker
  id="per-dato"
  label="Vis data per dato"
  min="2026-11-01"
  minBehavior="disable"
  minNotice="Vi har ingen data før 1. november 2026."
/>
```

## Range behaviour

The value reads left to right, so a to-date needs a from-date. Emptying the to-field keeps the from-date. A to-date without a from-date stays while the user is still in the datepicker, so they can add a from-date, and is cleared when focus leaves. Picking a from-date after the to-date starts a new range. The calendar shows only what is complete.

## Form submission

The frameworks submit several dates differently:

- **Elements** works like `<select multiple>`: one entry per date with `multiple` or `range`, pre-filled values included (`dato=2026-06-10&dato=2026-06-20`).
- **React** sends one comma-separated entry (`dato=2026-06-10,2026-06-20`). Use `onValueChange` for a `string[]`.

## Events

| Event (React)   | Event (Elements) | Description                                                                                                         |
| --------------- | ---------------- | ------------------------------------------------------------------------------------------------------------------- |
| `onChange`      | `change`         | A date was picked. `e.target.value` is a comma-joined ISO string. With `range`, fires when the range is complete or emptied |
| `onValueChange` | `value-change`   | Every value change, also a lone from-date. React: `string[]`. Elements: `detail` is a string, or an array with `multiple` or `range` |
| `onFocus`       | `focus`          | Once when focus enters the datepicker (field, button or calendar)                                                   |
| `onBlur`        | `blur`           | Once when focus leaves it. React: `e.target` is the named hidden input, so react-hook-form's `register()` works     |

## Examples

```jsx
import { PktDatepicker } from '@oslokommune/punkt-react'

<PktDatepicker id="birthdate" name="birthdate" label="Fødselsdato" helptext="Skriv som dd.mm.åååå" required />

<PktDatepicker id="travel" name="travel" label="Reiseperiode" range min="2026-01-01" max="2026-12-31" />
```

```html
<pkt-datepicker
  id="dates"
  name="dates"
  label="Velg datoer"
  multiple
  maxlength="5"
  excludeweekdays="6,7"
></pkt-datepicker>
```
