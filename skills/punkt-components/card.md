# Card

Groups related content (text, image, tags, actions) so users can scan and compare items. A card is either fully clickable (`clickCardLink`) or holds its own buttons and links, never both. For a card that is just one link with a title and icon, use [Link card](linkcard.md).

**React:** `PktCard` · **Elements:** `<pkt-card>` · **Dark mode:** yes, except the `white`, `blue`, `green` and `beige` skins

## Variants

| Skin             | Use                                                                         |
| ---------------- | --------------------------------------------------------------------------- |
| `gray` (default) | Gray background                                                             |
| `outlined`       | Border, no background. The image is inset with padding                      |
| `transparent`    | No background and no padding. Text lines up with the image edges            |
| `white`          | White background, for coloured surfaces. Light only                         |
| `blue`, `green`, `beige` | Coloured background to highlight content. Light only               |

Light-only skins render `data-mode="light"`, so the card keeps its light colours inside a `data-mode="dark"` area.

Layout: `vertical` (default) suits several cards side by side; `horizontal` uses the width, and stacks (image above text) when the card itself is narrower than 36rem. The card fills its parent's width.

Images get a fixed height that steps up with the card's width and are cropped from the centre, so cards of the same width line up whatever the source images are. Set `imageAspect` to use an aspect ratio instead.

With `clickCardLink` the heading becomes a link covering the whole card, followed by an `arrow-link` icon. The whole card is one tab stop.

## Props / Attributes

| Prop (React)       | Attribute (Elements) | Type                                                                        | Default      | Description                                                  |
| ------------------ | -------------------- | --------------------------------------------------------------------------- | ------------ | ------------------------------------------------------------ |
| `heading`          | `heading`            | string                                                                      | —            | Title                                                        |
| `headingLevel`     | `headingLevel`       | `1` to `6`                                                                  | `3`          | Heading level. Use the same level for all cards in a group   |
| `subheading`       | `subheading`         | string                                                                      | —            | Text below the heading                                       |
| `skin`             | `skin`               | See Variants                                                                | `"gray"`     | Visual style                                                 |
| `layout`           | `layout`             | `"vertical"` \| `"horizontal"`                                              | `"vertical"` | Layout                                                       |
| `image`            | `image`              | `{ src: string, alt?: string }`                                             | —            | Image. Set `alt` only when the image carries meaning         |
| `imageAspect`      | `imageAspect`        | `"auto"` \| `"1-1"` \| `"4-3"` \| `"3-2"` \| `"16-9"` \| `"19-10"`          | —            | Aspect ratio instead of the fixed height                     |
| `zoom`             | `zoom`               | boolean                                                                     | `false`      | Zooms the image slightly on hover                            |
| `clickCardLink`    | `clickCardLink`      | string                                                                      | —            | URL that makes the whole card a link. The heading is the link text |
| `openLinkInNewTab` | `openLinkInNewTab`   | boolean                                                                     | `false`      | Opens the card link in a new tab                             |
| `metaLead`         | `metaLead`           | string                                                                      | —            | Bold metadata, such as an author                             |
| `metaTrail`        | `metaTrail`          | string                                                                      | —            | Normal-weight metadata, such as a date                       |
| `tags`             | `tags`               | `Array<{ text: string, skin?: string, iconName?: string, ariaLabel?: string }>` | —        | Tags on the card. `skin` takes the [Tag](tag.md) skins; prefer `-light`       |
| `tagPosition`      | `tagPosition`        | `"top"` \| `"bottom"`                                                       | `"top"`      | Where the tags sit                                           |
| `ariaLabel`        | `ariaLabel`          | string                                                                      | —            | Accessible name. Defaults to the heading or subheading       |

Removed: `padding`, `imageShape`, `borderOnHover`, `restrictImageHeight`; `skin="outlined-beige"` → `outlined` ([upgrading.md](upgrading.md)).

## Slots

| Slot    | Description         |
| ------- | ------------------- |
| default | Content of the card |

## Examples

```jsx
import { PktCard } from '@oslokommune/punkt-react'

<PktCard
  heading="Barnehageplass"
  clickCardLink="/barnehage/sok"
  image={{ src: '/bilder/barnehage.jpg' }}
  tags={[{ text: 'Ny', skin: 'green-light' }]}
/>

<PktCard heading="Nyhet" layout="horizontal" metaLead="Bymiljøetaten" metaTrail="15.01.2026">
  <p>Kort sammendrag av saken.</p>
</PktCard>
```

`image` and `tags` are objects, so in Elements set them as properties:

```html
<pkt-card heading="Barnehageplass" clickCardLink="/barnehage/sok"></pkt-card>
<script>
  const card = document.querySelector('pkt-card')
  card.image = { src: '/bilder/barnehage.jpg' }
  card.tags = [{ text: 'Ny', skin: 'green-light' }]
</script>
```
