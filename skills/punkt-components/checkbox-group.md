# Checkbox Group

Wraps checkboxes in a fieldset with label, help text and error message, and gives them a shared name, size and value. Switches (`isSwitch`) can be in the group, also mixed with checkboxes. The group is the form field: how groups work, form libraries and an "Other" option with a text field are in [forms.md](forms.md#option-groups).

**React:** `PktCheckboxGroup` · **Elements:** `<pkt-checkbox-group>` (also registers `<pkt-checkbox>`) · **Dark mode:** yes

## Props / Attributes

| Prop (React)                  | Attribute (Elements)          | Type                                  | Default        | Description                                                                                       |
| ----------------------------- | ----------------------------- | ------------------------------------- | -------------- | ------------------------------------------------------------------------------------------------- |
| `label`                       | `label`                       | string                                | **required**   | Group label, rendered as the `legend`                                                             |
| `id`                          | `id`                          | string                                | —              | Group id. Also the fallback `name` for the checkboxes                                             |
| `name`                        | `name`                        | string                                | —              | Given to checkboxes without their own `name`. Falls back to `id`, then to a generated name        |
| `value`                       | `value`                       | `string[]`                            | —              | Values of the checked checkboxes in DOM order, like `FormData.getAll(name)`. Disabled checkboxes are left out. The Elements attribute is comma-separated |
| `defaultValue`                | —                             | `string[]`                            | —              | React only: initially checked values of an uncontrolled group. Elements uses the `value` attribute |
| `layout`                      | `layout`                      | `"vertical"` \| `"horizontal"`        | `"vertical"`   | Direction of the checkboxes                                                                       |
| `inputSize`                   | `input-size`                  | `"small"` \| `"medium"` \| `"xsmall"` | `"medium"`     | Size. Checkboxes inherit it unless they set their own                                             |
| `hasTile`                     | `hasTile`                     | boolean                               | `false`        | Every checkbox as a tile                                                                          |
| `required`                    | `required`                    | boolean                               | `false`        | At least one checkbox must be checked (see below)                                                 |
| `disabled`                    | `disabled`                    | boolean                               | `false`        | Disables every checkbox, like `<fieldset disabled>`                                               |
| `hasError`                    | `hasError`                    | boolean                               | `false`        | Error state on the group and every checkbox                                                       |
| `errorMessage`                | `errorMessage`                | string (React: also JSX)              | —              | Shown below the checkboxes when `hasError` is set                                                 |
| `helptext`                    | `helptext`                    | string (React: also JSX)              | —              | Help text above the checkboxes. Elements also takes a `helptext` slot                             |
| `helptextDropdown`            | `helptextDropdown`            | string (React: also JSX)              | —              | Expandable help text                                                                              |
| `useWrapper`                  | `useWrapper`                  | boolean                               | `true`         | `false` hides label and help text visually; the group keeps its accessible name                   |
| `requiredTag` / `optionalTag` | `requiredTag` / `optionalTag` | boolean                               | `false`        | Tag next to the label                                                                             |
| `tagText`                     | `tagText`                     | string                                | —              | Custom tag next to the label                                                                      |

## Events

| Event (React)   | Event (Elements) | Description                                                                                         |
| --------------- | ---------------- | --------------------------------------------------------------------------------------------------- |
| `onChange`      | `change`         | The user changed the selection. `event.target` is the group, `event.target.value` its `string[]`    |
| —               | `input`          | Fired by the group just before `change`, with the value already updated                             |
| `onValueChange` | `value-change`   | The new `string[]`. React: a callback. Elements: `CustomEvent` with `detail`                        |
| `onFocus`       | `focus`          | Focus enters the group, not when it moves between checkboxes                                        |
| `onBlur`        | `blur`           | Focus leaves the group, not when it moves between checkboxes                                        |

## Required

HTML has no "at least one" rule for checkboxes, so while none is checked, every checkbox gets the custom validity message "Velg minst ett alternativ" (`validation.checkboxGroupValueMissing` in [strings.md](strings.md)). The flag is `validity.customError`, not `valueMissing`, in both frameworks. On submit the browser focuses the first checkbox. A checkbox with its own `required` must still be checked.

## Examples

```jsx
import { PktCheckbox, PktCheckboxGroup } from '@oslokommune/punkt-react'

const [rooms, setRooms] = useState([])

<PktCheckboxGroup name="rooms" label="Romtype" value={rooms} onValueChange={setRooms} required>
  <PktCheckbox id="single" value="single" label="Enkeltrom" />
  <PktCheckbox id="double" value="double" label="Dobbeltrom" />
  <PktCheckbox id="alerts" value="alerts" label="Send meg varsler" isSwitch />
</PktCheckboxGroup>
```

```html
<pkt-checkbox-group id="rooms" name="rooms" label="Romtype" value="single,double" required>
  <pkt-checkbox id="single" value="single" label="Enkeltrom"></pkt-checkbox>
  <pkt-checkbox id="double" value="double" label="Dobbeltrom"></pkt-checkbox>
</pkt-checkbox-group>
```
