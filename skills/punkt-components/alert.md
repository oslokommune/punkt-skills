# Alert

Status message that tells the user what happened and what to do next: information, confirmation, warning or error. For non-critical callouts and tips, use [Messagebox](messagebox.md).

**React:** `PktAlert` · **Elements:** `<pkt-alert>` · **Dark mode:** yes

## Skins

| Skin      | Use                                                            |
| --------- | -------------------------------------------------------------- |
| `info`    | Extra information that needs no immediate action               |
| `success` | Confirms that an action succeeded                              |
| `warning` | Warns about system errors or the consequences of a choice      |
| `error`   | Something went wrong. Say how to fix it                        |

Placement is a pattern, not a prop: an inline alert sits next to the content it is about, a banner alert sits above the content with a title and date, and a toast shows a short status for a while (for example auto-save). Show one alert at a time where you can. See [ui-states.md](../punkt-ux-design/ui-states.md) for which state to show when.

## Props / Attributes

| Prop (React) | Attribute (Elements) | Type                                                | Default    | Description                               |
| ------------ | -------------------- | --------------------------------------------------- | ---------- | ----------------------------------------- |
| `skin`       | `skin`               | `"info"` \| `"success"` \| `"warning"` \| `"error"` | `"info"`   | Type and colour                           |
| `title`      | `title`              | string                                              | —          | Title at the top                          |
| `date`       | `date`               | string                                              | —          | Date at the bottom                        |
| `size`       | `size`               | `"medium"` \| `"small"` \| `"xsmall"`               | `"medium"` | `small` for short messages, for example in forms; `xsmall` in compact forms |
| `closeAlert` | `closeAlert`         | boolean                                             | `false`    | Shows a close button                      |
| `ariaLive`   | `ariaLive`           | `"off"` \| `"polite"` \| `"assertive"`              | `"polite"` | How screen readers announce the alert. `"assertive"` only for critical messages |

Deprecated: `compact` → `size="small"`.

## Events

| Event (React) | Event (Elements) | Description                                                       |
| ------------- | ---------------- | ----------------------------------------------------------------- |
| `onClose`     | `close`          | The close button was clicked. The Elements event bubbles: see [modal.md](modal.md#events) |

Closed from the keyboard, the alert moves focus to the nearest focusable element after it, or before it if nothing follows. If a better place exists, such as the heading of the section the alert was in (give it `tabindex="-1"`), move focus there in `onClose` / `close`: focus you set wins. Closed with a mouse or finger, focus is left alone.

Deprecated: Elements event `on-close` → `close`.

## Slots

| Slot    | Description          |
| ------- | -------------------- |
| default | Content of the alert |

If an alert disappears on its own, make sure everyone has time to read it. When in doubt, keep it with a close button.

## Examples

```jsx
import { PktAlert } from '@oslokommune/punkt-react'

<PktAlert skin="error" title="Noe gikk galt">
  Vi fikk ikke lagret søknaden. Prøv igjen om litt.
</PktAlert>

<PktAlert skin="success" closeAlert onClose={() => setVisible(false)}>
  Endringene er lagret.
</PktAlert>

<PktAlert skin="warning" size="small">
  Feltet må fylles ut før du kan sende.
</PktAlert>
```

```html
<pkt-alert skin="success" closeAlert>
  <p>Endringene er lagret.</p>
</pkt-alert>
<script>
  document.querySelector('pkt-alert').addEventListener('close', () => saveDismissed())
</script>
```
