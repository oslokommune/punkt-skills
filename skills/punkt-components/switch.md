# Switch

An on/off toggle for a setting that takes effect at once. It is not its own component: it is [Checkbox](checkbox.md) with `isSwitch`, so every Checkbox prop, event and form behaviour applies. Switches can also sit in a [Checkbox Group](checkbox-group.md). When to use a switch instead of a checkbox or radio buttons: [choosing-inputs.md](../punkt-form-design/choosing-inputs.md).

**React:** `PktCheckbox isSwitch` · **Elements:** `<pkt-checkbox isSwitch>` (from `pkt-checkbox.js`) · **Dark mode:** yes

The props you usually need: `isSwitch`, `id` (required in React), `label`, `name`, `checked` or `defaultChecked`, `labelPosition` (`"right"` default, or `"left"`), `disabled`, and `onChange` / `change`. The label and the whole switch column are clickable, and `checkHelptext` is the accessible description.

## Example

```jsx
import { PktCheckbox } from '@oslokommune/punkt-react'

<PktCheckbox
  isSwitch
  id="notifications"
  name="notifications"
  label="Varsle meg på e-post"
  checked={notify}
  onChange={(e) => setNotify(e.target.checked)}
/>
```

```html
<pkt-checkbox isSwitch id="autosave" name="autosave" label="Lagre automatisk" labelPosition="left" defaultChecked></pkt-checkbox>
```
