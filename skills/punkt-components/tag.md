# Tag

A short label for a status or category, optionally with an icon or a close button (for example a removable filter).

**React:** `PktTag` · **Elements:** `<pkt-tag>` · **Dark mode:** only the default `gray` skin; the others keep their light look

## Skins

**Use the `-light` skins by default**: `blue-light` rather than `blue`, `green-light` rather than `green`, and so on. Set `skin` explicitly, since the component's own default is `gray`. Use a strong skin only in special cases, when one tag must stand out from the rest, such as a critical status that needs action now. Never use strong skins for a whole list or table column of tags.

| Use                                | Default skin                             | Strong skin, special cases only |
| ---------------------------------- | ---------------------------------------- | ------------------------------- |
| Neutral status or category, filter | `gray-light`                             | `gray` (component default)      |
| Information or category            | `blue-light`, or the fainter `blue-pale` | `blue`, or `blue-dark` (light text on a dark fill) |
| Positive status or category        | `green-light`                            | `green`                         |
| Negative status or warning         | `red-light`                              | `red`                           |
| Attention or pending               | `yellow-light`                           | `yellow`                        |
| Neutral alternative                | `beige-light`                            | `beige`                         |

Exception: `gray` is the only skin that adapts to dark mode, so use it for neutral tags in a service that supports dark mode.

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
<PktTag skin="green-light" iconName="check">Godkjent</PktTag>

{filters.map((f) => (
  <PktTag key={f.id} skin="gray-light" closeTag onClose={() => removeFilter(f.id)}>{f.label}</PktTag>
))}
```
