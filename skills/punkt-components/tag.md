# Tag

A short label for a status or category, optionally with an icon or a close button (for example a removable filter).

**React:** `PktTag` · **Elements:** `<pkt-tag>` · **Dark mode:** only the default `gray` skin; the others keep their light look

## Skins

Each colour has a strong and a `-light` variant; blue also has `blue-pale`.

| Skin                         | Use                                         |
| ---------------------------- | ------------------------------------------- |
| `gray` (default)             | Neutral; the only skin with dark mode       |
| `gray-light`                 | Quieter neutral                             |
| `blue-dark`                  | Strong emphasis, light text on a dark fill  |
| `blue`, `blue-light`, `blue-pale` | Blue, lighter, faintest                |
| `green`, `green-light`       | Positive status or category                 |
| `red`, `red-light`           | Negative status or warning                  |
| `yellow`, `yellow-light`     | Attention or pending                        |
| `beige`, `beige-light`       | Neutral alternative                         |

## Props / Attributes

| Prop (React) | Attribute (Elements) | Type                                  | Default         | Description                                                   |
| ------------ | -------------------- | ------------------------------------- | --------------- | ------------------------------------------------------------- |
| `skin`       | `skin`               | See Skins                             | `"gray"`        | Colour                                                        |
| `size`       | `size`               | `"small"` \| `"medium"` \| `"large"`  | `"medium"`      | Size                                                          |
| `textStyle`  | `textStyle`          | `"normal-text"` \| `"thin-text"`      | `"normal-text"` | Text weight                                                   |
| `iconName`   | `iconName`           | string (icon name)                    | —               | Icon in the tag                                               |
| `closeTag`   | `closeTag`           | boolean                               | `false`         | Shows a close button                                          |
| `type`       | `type`               | `"button"` \| `"submit"` \| `"reset"` | `"button"`      | Button type when closable                                     |
| `ariaLabel`  | `ariaLabel`          | string                                | —               | Accessible name                                               |
| `state`      | `state`              | `"hover"` \| `"focus"` \| `"active"`  | —               | Forces a visual state, for documentation and visual tests only |

## Events

| Event (React) | Event (Elements) | Description                                                     |
| ------------- | ---------------- | --------------------------------------------------------------- |
| `onClose`     | `close`          | The close button was clicked. Needs `closeTag`. Doesn't bubble  |

In React, `onClick` on a closable tag is replaced by the close handler: use `onClose`. Deprecated: Elements event `on-close` → `close`.

## Slots

| Slot    | Description |
| ------- | ----------- |
| default | Tag text    |

## Example

```jsx
<PktTag skin="green" iconName="check">Godkjent</PktTag>

{filters.map((f) => (
  <PktTag key={f.id} closeTag onClose={() => removeFilter(f.id)}>{f.label}</PktTag>
))}
```
