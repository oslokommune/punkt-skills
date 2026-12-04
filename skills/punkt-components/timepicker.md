# Timepicker

Timepicker lets the user select a time of day. The user can type hours and minutes directly or pick from a scrollable dropdown. Well suited for forms where the time matters for the next step.

## Availability

| Package        | Available | Tag / Import                                                                                       |
| -------------- | --------- | -------------------------------------------------------------------------------------------------- |
| React          | Yes       | `<PktTimepicker>` — `import { PktTimepicker } from '@oslokommune/punkt-react'`                     |
| Elements       | Yes       | `<pkt-timepicker>` — `import '@oslokommune/punkt-elements/dist/pkt-timepicker.js'`                 |
| Elements (CDN) | Yes       | `<script src="https://punkt-cdn.oslo.kommune.no/20/elements/pkt-timepicker.js" type="module">` |

Dark mode: Yes

**Note:** The React timepicker (`PktTimepicker`) is a pure React component — not a Lit/Web Component wrapper. It does not depend on `@oslokommune/punkt-elements` at runtime. It uses standard React props and callbacks (e.g. `onChange`, `onValueChange`).

## Variants

| Variant                     | Use                                                           |
| --------------------------- | ------------------------------------------------------------- |
| Standard                    | Text fields for hours and minutes with a clock button that opens a scrollable dropdown |
| Hide picker (`hidePicker`)  | Only the text fields and a static clock icon — no dropdown    |
| Step arrows (`stepArrows`)  | Previous/next buttons on each side to step through times      |

## Usage guidelines

**Use timepicker when:**

- The user needs to enter a time as part of a form
- The time matters for the next step in a process
- You want to offer both free-text input and a visual picker
- The user needs to choose within a constrained time range (min/max)

**Avoid timepicker when:**

- The user only needs to choose between a few fixed times — use Select or Radio Button instead
- The time is not significant for the task

**Content guidelines:**

- Use label and help text to explain the expected format and any restrictions (e.g. time range, step interval)
- Describe what should be selected — avoid unclear labels like "Tid"

## Props / Attributes

| Prop (React)             | Attribute (Elements)     | Type                                  | Default    | Description                                                                                       |
| ------------------------ | ------------------------ | ------------------------------------- | ---------- | ------------------------------------------------------------------------------------------------- |
| `id`                     | `id`                     | string                                | —          | Unique identifier. Required in React; Elements generates one                                      |
| `name`                   | `name`                   | string                                | —          | Form field name; falls back to `id`                                                               |
| `form`                   | `form`                   | string                                | —          | `id` of the `<form>` the field belongs to, when it sits outside it                                |
| `label`                  | `label`                  | string                                | —          | Label displayed above the field. Required in React                                                |
| `value`                  | `value`                  | string                                | —          | Value in `HH:MM` format                                                                           |
| `defaultValue`           | `defaultvalue`           | string                                | —          | Value at start and after a form reset (`HH:MM`). Gives an uncontrolled field in React             |
| `min`                    | `min`                    | string                                | —          | Earliest valid time (`HH:MM`)                                                                     |
| `max`                    | `max`                    | string                                | —          | Latest valid time (`HH:MM`)                                                                       |
| `step`                   | `step`                   | number                                | `60`       | Step in seconds: a whole number of minutes that divides an hour, or exactly `3600`                |
| `hidePicker`             | `hide-picker`            | boolean                               | `false`    | Hides the clock button; shows a static icon                                                       |
| `stepArrows`             | `step-arrows`            | boolean                               | `false`    | Shows prev/next step buttons instead of the dropdown                                              |
| `helptext`               | `helptext`               | string                                | —          | Help text below the label                                                                         |
| `helptextDropdown`       | `helptextdropdown`       | string                                | —          | Expandable help text content                                                                      |
| `helptextDropdownButton` | `helptextdropdownbutton` | string                                | —          | Deprecated. Use `strings`, see [Strings](strings.md)                                              |
| `disabled`               | `disabled`               | boolean                               | `false`    | Disables the timepicker                                                                           |
| `required`               | `required`               | boolean                               | `false`    | Field is required                                                                                 |
| `fullwidth`              | `fullwidth`              | boolean                               | `false`    | Field takes full width                                                                            |
| `inputSize`              | `input-size`             | `"xsmall"` \| `"small"` \| `"medium"` | `"medium"` | Field height                                                                                      |
| `hasError`               | `haserror`               | boolean                               | `false`    | Shows error state                                                                                 |
| `errorMessage`           | `errormessage`           | string                                | —          | Error message shown below the field                                                               |
| `requiredTag`            | `requiredtag`            | boolean                               | `false`    | Show "Required" tag next to label                                                                 |
| `requiredText`           | `requiredtext`           | string                                | —          | Deprecated. Use `strings`, see [Strings](strings.md)                                              |
| `optionalTag`            | `optionaltag`            | boolean                               | `false`    | Show "Optional" tag next to label                                                                 |
| `optionalText`           | `optionaltext`           | string                                | —          | Deprecated. Use `strings`, see [Strings](strings.md)                                              |
| `tagText`                | `tagtext`                | string                                | —          | Custom tag text next to label                                                                     |
| `useWrapper`             | `usewrapper`             | boolean                               | `true`     | Show label, help text, and wrapper                                                                |
| `hasFieldset`            | `hasfieldset`            | boolean                               | —          | Use `fieldset` and `legend` instead of `label`, when hours and minutes are described as one group |
| `inline`                 | `inline`                 | boolean                               | `false`    | Inline layout                                                                                     |
| `strings`                | `strings`                | TPktStringsOverride                   | —          | Overrides text for this component. See [Strings](strings.md)                                      |
| `ariaDescribedby`        | `aria-describedby`       | string                                | —          | ID of element describing the field                                                                |

## Events

| Event (React)   | Event (Elements) | Description                                                                                                                                                                         |
| --------------- | ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `onChange`      | `change`         | Fires when a new time is committed or the field is cleared. `e.target.value` contains the `HH:MM` string                                                                            |
| `onValueChange` | `value-change`   | Returns the committed `HH:MM` string, or `''` when cleared (`string` in React, `CustomEvent.detail` in Elements)                                                                    |
| —               | `input`          | Elements: fires on each keystroke or arrow-key step while editing. React has no `onInput`                                                                                           |
| `onFocus`       | `focus`          | Fires once when focus enters the component from outside                                                                                                                             |
| `onBlur`        | `blur`           | Fires once when focus leaves the component entirely                                                                                                                                 |
| —               | —                | `toggleHelpText` is dispatched by the inner input wrapper with `bubbles: false`. `pkt-timepicker` does not re-dispatch it, and React `PktTimepicker` has no `onToggleHelpText` prop |

## Accessibility

- Label must always be visible — if hidden visually, use `pkt-sr-only` for screen reader access
- The hour and minute fields use `role="spinbutton"` with `aria-valuemin`, `aria-valuemax`, `aria-valuenow`, and `aria-valuetext`
- Each spinbutton's `aria-label` includes the component label, so VoiceOver announces e.g. "15, Timer, Møtetidspunkt" — matching native `<input type="time">` behavior
- The timepicker must work without a mouse: type digits directly, navigate between hour/minute with Arrow Left/Right, adjust values with Arrow Up/Down, open the dropdown with the clock button, navigate options with arrow keys, select with Enter, close with Esc
- The helptext is linked to both spinbuttons via `aria-describedby`, so it is announced wherever focus lands
- If the field has an error, the error message is added to `aria-describedby` on both spinbuttons, paired with `aria-invalid`
- The popup clock button has `aria-haspopup="listbox"` and `aria-expanded`

## Examples

### React

```jsx
import { PktTimepicker } from '@oslokommune/punkt-react'

{/* Basic timepicker */}
<PktTimepicker
  label="Møtetidspunkt"
  id="meeting-time"
  name="meeting-time"
  requiredTag
  required
/>

{/* With min, max, and step (5-minute intervals between 08:00–16:00) */}
<PktTimepicker
  label="Arbeidstid"
  id="work-time"
  name="work-time"
  min="08:00"
  max="16:00"
  step={300}
  helptext="Velg tidspunkt i 5-minutters intervaller"
/>

{/* Step arrows variant */}
<PktTimepicker
  label="Starttidspunkt"
  id="start-time"
  name="start-time"
  stepArrows
/>

{/* Hide picker variant */}
<PktTimepicker
  label="Påminnelse"
  id="reminder-time"
  name="reminder-time"
  hidePicker
/>

{/* Controlled with onChange */}
<PktTimepicker
  label="Tidspunkt"
  id="controlled-time"
  value={time}
  onChange={(e) => setTime(e.target.value)}
/>
```

### Elements

```html
<pkt-timepicker
  label="Møtetidspunkt"
  id="meeting-time"
  name="meeting-time"
  required-tag
  required
></pkt-timepicker>

<pkt-timepicker
  label="Arbeidstid"
  id="work-time"
  name="work-time"
  min="08:00"
  max="16:00"
  step="300"
  helptext="Velg tidspunkt i 5-minutters intervaller"
></pkt-timepicker>

<pkt-timepicker
  label="Starttidspunkt"
  id="start-time"
  name="start-time"
  step-arrows
></pkt-timepicker>

<pkt-timepicker
  label="Påminnelse"
  id="reminder-time"
  name="reminder-time"
  hide-picker
></pkt-timepicker>
```
