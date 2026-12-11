# Timepicker

A time of day: the user types hours and minutes or picks from a scrollable dropdown. Explain the format and any limits (range, step) in the help text.

**React:** `PktTimepicker` · **Elements:** `<pkt-timepicker>` · **Dark mode:** yes

| Variant                      | Use                                                           |
| ---------------------------- | ------------------------------------------------------------- |
| Standard                     | Hour and minute fields, and a clock button that opens a dropdown |
| `hidePicker`                 | Only the fields and a static clock icon, no dropdown          |
| `stepArrows`                 | Previous/next buttons that step through the times             |

The hour and minute fields are spinbuttons labelled with the component's label (VoiceOver reads "15, Timer, Møtetidspunkt"), described by the help text and error, and keyboard-operable with the arrow keys. The dropdown shows on top of modal and container edges: see [forms.md](forms.md#dropdowns-in-modals-cards-and-scroll-containers).

## Props / Attributes

| Prop (React)       | Attribute (Elements) | Type                                  | Default      | Description                                                                       |
| ------------------ | -------------------- | ------------------------------------- | ------------ | --------------------------------------------------------------------------------- |
| `id`               | `id`                 | string                                | **required** | Unique id. Elements generates one                                                 |
| `label`            | `label`              | string                                | **required** | Label above the field                                                             |
| `name`             | `name`               | string                                | `id`         | Form field name                                                                   |
| `form`             | `form`               | string                                | —            | `id` of the `<form>` the field belongs to, when it sits outside it                |
| `value`            | `value`              | string                                | —            | `HH:MM`                                                                           |
| `defaultValue`     | `defaultValue`       | string                                | —            | `HH:MM` at start and after a form reset. Makes the React field uncontrolled       |
| `min`              | `min`                | string                                | —            | Earliest valid time (`HH:MM`)                                                     |
| `max`              | `max`                | string                                | —            | Latest valid time (`HH:MM`)                                                       |
| `step`             | `step`               | number                                | `60`         | Seconds: whole minutes that divide an hour, or exactly `3600`                     |
| `hidePicker`       | `hide-picker`        | boolean                               | `false`      | No clock button; a static icon instead                                            |
| `stepArrows`       | `step-arrows`        | boolean                               | `false`      | Previous/next buttons instead of the dropdown                                     |
| `required`         | `required`           | boolean                               | `false`      | Field is required                                                                 |
| `disabled`         | `disabled`           | boolean                               | `false`      | Disables the timepicker                                                           |
| `helptext`         | `helptext`           | string                                | —            | Help text below the label                                                         |
| `helptextDropdown` | `helptextDropdown`   | string                                | —            | Expandable help text                                                              |
| `hasError`         | `hasError`           | boolean                               | `false`      | Error state, sets `aria-invalid` on both fields                                   |
| `errorMessage`     | `errorMessage`       | string                                | —            | Error message below the field                                                     |
| `requiredTag` / `optionalTag` | `requiredTag` / `optionalTag` | boolean           | `false`      | Tag next to the label                                                             |
| `tagText`          | `tagText`            | string                                | —            | Custom tag next to the label                                                      |
| `inputSize`        | `input-size`         | `"xsmall"` \| `"small"` \| `"medium"` | `"medium"`   | Field height                                                                      |
| `fullwidth`        | `fullwidth`          | boolean                               | `false`      | Full width                                                                        |
| `inline`           | `inline`             | boolean                               | `false`      | Inline layout                                                                     |
| `useWrapper`       | `useWrapper`         | boolean                               | `true`       | Shows label, help text and wrapper                                                |
| `hasFieldset`      | `hasFieldset`        | boolean                               | —            | Fieldset and legend, when hours and minutes are described as one group            |
| `ariaDescribedby`  | `aria-describedby`   | string                                | —            | `id` of an element describing the field                                           |
| `strings`          | `strings`            | object                                | —            | Texts ([strings.md](strings.md))                                                  |

## Events

| Event (React)   | Event (Elements) | Description                                                                        |
| --------------- | ---------------- | ---------------------------------------------------------------------------------- |
| `onChange`      | `change`         | A time was committed or the field cleared. `e.target.value` is `HH:MM`             |
| `onValueChange` | `value-change`   | The committed `HH:MM`, or `''` when cleared. React: a string. Elements: `detail`   |
| —               | `input`          | Elements only: each keystroke or arrow step while editing                          |
| `onFocus`       | `focus`          | Once when focus enters the component                                               |
| `onBlur`        | `blur`           | Once when focus leaves the component                                               |

## Examples

```jsx
import { PktTimepicker } from '@oslokommune/punkt-react'

<PktTimepicker
  id="meeting-time"
  name="meeting-time"
  label="Møtetidspunkt"
  min="08:00"
  max="16:00"
  step={300}
  helptext="Mellom 08:00 og 16:00, hvert femte minutt"
  required
/>

<PktTimepicker id="start" label="Starttidspunkt" value={time} onValueChange={setTime} stepArrows />
```

```html
<pkt-timepicker id="reminder" name="reminder" label="Påminnelse" requiredTag required hide-picker></pkt-timepicker>
```
