# Link card

A card that is one link: title, optional description and icon. For images, tags or several actions, use [Card](card.md).

**React:** `PktLinkCard` · **Elements:** `<pkt-linkcard>` · **Dark mode:** yes, except the `white`, `blue`, `green` and `beige` skins

Use the `arrow-link` icon when the icon should show that the card leads somewhere, as in a list of links, not `chevron-right`. Otherwise pick an icon for the topic.

## Skins

The same skins as Card. Without `skin` the link card is transparent with no padding.

| Skin                     | Description                          |
| ------------------------ | ------------------------------------ |
| `transparent` (default)  | No background, no padding            |
| `gray`                   | Gray background                      |
| `outlined`               | Light gray border                    |
| `white`                  | White background. Light only         |
| `blue`, `green`, `beige` | Coloured background. Light only      |

Light-only skins render `data-mode="light"`, so the card keeps its light colours inside a `data-mode="dark"` area. On hover the text turns blue and the title is underlined.

Deprecated: `normal` → `transparent`, `gray-outline` → `outlined` (removed: `beige-outline`, `no-padding`, `external`; see [upgrading.md](upgrading.md)).

## Props / Attributes

| Prop (React)   | Attribute (Elements) | Type               | Default | Description                  |
| -------------- | -------------------- | ------------------ | ------- | ---------------------------- |
| `title`        | `title`              | string             | —       | Title                        |
| `href`         | `href`               | string             | —       | Where the card links         |
| `skin`         | `skin`               | See Skins          | —       | Visual style                 |
| `iconName`     | `iconName`           | string (icon name) | —       | Icon                         |
| `openInNewTab` | `openInNewTab`       | boolean            | `false` | Opens the link in a new tab  |

## Slots

| Slot    | Description              |
| ------- | ------------------------ |
| default | Description text         |

## Example

```jsx
<PktLinkCard title="Søk om barnehageplass" href="/barnehage/sok" skin="blue" iconName="arrow-link">
  Søknadsfristen er 1. mars.
</PktLinkCard>
```
