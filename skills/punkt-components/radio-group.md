# Radio Group

Wraps radio buttons in a fieldset with label, help text and error message, and gives them a shared name, size and value. Use it for every group of radio buttons. The group is the form field: how groups work, form libraries and an "Other" option with a text field are in [forms.md](forms.md#option-groups).

**React:** `PktRadioGroup` · **Elements:** `<pkt-radio-group>` (also registers `<pkt-radiobutton>`) · **Dark mode:** yes

## Props / Attributes

| Prop (React)                  | Attribute (Elements)          | Type                                  | Default      | Description                                                                                          |
| ----------------------------- | ----------------------------- | ------------------------------------- | ------------ | ---------------------------------------------------------------------------------------------------- |
| `label`                       | `label`                       | string                                | **required** | Group label, rendered as the `legend`                                                                |
| `id`                          | `id`                          | string                                | —            | Group id. Also the fallback `name` for the radios                                                    |
| `name`                        | `name`                        | string                                | —            | Given to radios without their own `name`. Falls back to `id`, then to a generated name               |
| `value`                       | `value`                       | string                                | —            | Value of the checked radio, like `RadioNodeList.value`. `''` when none is checked, `'on'` for a radio without `value`. Give every radio a non-empty `value`: an "Alle" option with `value=""` can't be told apart from no selection |
| `defaultValue`                | —                             | string                                | —            | React only: initially checked value of an uncontrolled group. Elements uses the `value` attribute    |
| `layout`                      | `layout`                      | `"vertical"` \| `"horizontal"`        | `"vertical"` | Direction of the radios                                                                              |
| `inputSize`                   | `input-size`                  | `"small"` \| `"medium"` \| `"xsmall"` | `"medium"`   | Size. Radios inherit it unless they set their own                                                    |
| `hasTile`                     | `hasTile`                     | boolean                               | `false`      | Every radio as a tile                                                                                |
| `required`                    | `required`                    | boolean                               | `false`      | One radio must be checked                                                                            |
| `disabled`                    | `disabled`                    | boolean                               | `false`      | Disables every radio, like `<fieldset disabled>`                                                     |
| `hasError`                    | `hasError`                    | boolean                               | `false`      | Error state on the group and every radio                                                             |
| `errorMessage`                | `errorMessage`                | string (React: also JSX)              | —            | Shown below the radios when `hasError` is set                                                        |
| `helptext`                    | `helptext`                    | string (React: also JSX)              | —            | Help text above the radios. Elements also takes a `helptext` slot                                    |
| `helptextDropdown`            | `helptextDropdown`            | string (React: also JSX)              | —            | Expandable help text                                                                                 |
| `useWrapper`                  | `useWrapper`                  | boolean                               | `true`       | `false` hides label and help text visually; the group keeps its accessible name                      |
| `requiredTag` / `optionalTag` | `requiredTag` / `optionalTag` | boolean                               | `false`      | Tag next to the label                                                                                |
| `tagText`                     | `tagText`                     | string                                | —            | Custom tag next to the label                                                                         |

## Events

| Event (React)   | Event (Elements) | Description                                                                                    |
| --------------- | ---------------- | ---------------------------------------------------------------------------------------------- |
| `onChange`      | `change`         | The user changed the selection. `event.target` is the group, `event.target.value` its string   |
| —               | `input`          | Fired by the group just before `change`, with the value already updated                       |
| `onValueChange` | `value-change`   | The new value. React: a callback. Elements: `CustomEvent` with `detail`                        |
| `onFocus`       | `focus`          | Focus enters the group, not when it moves between radios                                       |
| `onBlur`        | `blur`           | Focus leaves the group, not when it moves between radios                                       |

## Examples

```jsx
import { PktRadioButton, PktRadioGroup } from '@oslokommune/punkt-react'

const [transport, setTransport] = useState('')

<PktRadioGroup name="transport" label="Hvordan reiser du?" value={transport} onValueChange={setTransport} hasTile required>
  <PktRadioButton id="bus" value="bus" label="Buss" />
  <PktRadioButton id="train" value="train" label="Tog" />
</PktRadioGroup>
```

```html
<pkt-radio-group id="transport" name="transport" label="Hvordan reiser du?" value="train" required>
  <pkt-radiobutton id="bus" value="bus" label="Buss"></pkt-radiobutton>
  <pkt-radiobutton id="train" value="train" label="Tog"></pkt-radiobutton>
</pkt-radio-group>
<script>
  document.getElementById('transport').addEventListener('change', (event) => save(event.target.value))
</script>
```
