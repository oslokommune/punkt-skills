# Messagebox

Highlighted general information, tips or callouts that are not critical or time-sensitive. A status, error or confirmation is an [Alert](alert.md).

**React:** `PktMessagebox` · **Elements:** `<pkt-messagebox>` · **Dark mode:** only the default `gray` skin

The other skins have no dark variant and render `data-mode="light"`, so the box and its content keep their light colours inside a `data-mode="dark"` area.

## Props / Attributes

| Prop (React) | Attribute (Elements) | Type                                                      | Default  | Description              |
| ------------ | -------------------- | --------------------------------------------------------- | -------- | ------------------------ |
| `title`      | `title`              | string                                                    | —        | Title                    |
| `skin`       | `skin`               | `"gray"` \| `"beige"` \| `"blue"` \| `"red"` \| `"green"` | `"gray"` | Colour                   |
| `compact`    | `compact`            | boolean                                                   | `false`  | Less padding             |
| `closable`   | `closable`           | boolean                                                   | `false`  | Shows a close button     |

## Events

| Event (React) | Event (Elements) | Description                                                                 |
| ------------- | ---------------- | --------------------------------------------------------------------------- |
| `onClose`     | `close`          | The close button was clicked. The Elements event bubbles: see [modal.md](modal.md#events) |

Focus after closing works as in [Alert](alert.md#events).

Deprecated: Elements event `on-close` → `close`.

## Slots

| Slot    | Description |
| ------- | ----------- |
| default | Content     |

## Example

```jsx
<PktMessagebox title="Godt å vite" skin="blue" closable onClose={() => setVisible(false)}>
  Du kan lagre søknaden og fortsette senere.
</PktMessagebox>
```
