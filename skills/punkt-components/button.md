# Button

Performs an action on the page: submit, save, start, confirm. Navigation to another page is a [Link](link.md); see [choosing-components.md](../punkt-ux-design/choosing-components.md) for the line between them and [button-placement.md](../punkt-ux-design/button-placement.md) for order and placement.

**React:** `PktButton` · **Elements:** `<pkt-button>` · **Dark mode:** yes

## Variants

| Skin        | Use                                                         |
| ----------- | ----------------------------------------------------------- |
| `primary`   | The main action. Once per view                              |
| `secondary` | Alternative or less important actions                       |
| `tertiary`  | Actions that should not draw attention, such as "Avbryt"    |

`color` overrides the skin. Keep the default Oslo blue and use a colour only when it carries meaning: `red` for destructive actions ("Slett"), `green` to confirm success ("Fullfør"). The other colours are for special cases: `blue`, `blue-outline`, `green-outline`, `green-dark`, `green-dark-outline`, `beige-light`, `beige-dark-outline`, `yellow`, `yellow-outline`, `red-outline`.

Sizes: `medium` is the default; `large` adds emphasis; `small` for tight spaces such as tables and compact forms; `xsmall` for very dense tables and specialist systems.

Avoid `icon-only` unless there is no alternative, and avoid disabled buttons: say what is missing instead.

## Props / Attributes

| Prop (React)        | Attribute (Elements)   | Type                                                                                           | Default        | Description                                  |
| ------------------- | ---------------------- | ---------------------------------------------------------------------------------------------- | -------------- | -------------------------------------------- |
| `skin`              | `skin`                 | `"primary"` \| `"secondary"` \| `"tertiary"`                                                   | `"primary"`    | Visual weight                                |
| `size`              | `size`                 | `"xsmall"` \| `"small"` \| `"medium"` \| `"large"`                                             | `"medium"`     | Size                                         |
| `color`             | `color`                | See above                                                                                      | —              | Overrides `skin`                             |
| `variant`           | `variant`              | `"label-only"` \| `"icon-left"` \| `"icon-right"` \| `"icon-only"` \| `"icons-right-and-left"` | `"label-only"` | Icon placement                               |
| `iconName`          | `iconName`             | string (icon name)                                                                             | —              | Icon, see [icon.md](icon.md)                 |
| `secondIconName`    | `secondIconName`       | string (icon name)                                                                             | —              | Second icon for `icons-right-and-left`       |
| `iconPath`          | `iconPath`             | string                                                                                         | —              | Own icon SVG path                            |
| `secondIconPath`    | `secondIconPath`       | string                                                                                         | —              | Own path for the second icon                 |
| `type`              | `type`                 | `"button"` \| `"submit"` \| `"reset"`                                                          | `"button"`     | Native button type                           |
| `form`              | `form`                 | string                                                                                         | —              | `id` of a form the button sits outside of    |
| `fullWidth`         | `full-width`           | boolean                                                                                        | `false`        | Full width of the container                  |
| `fullWidthOnMobile` | `full-width-on-mobile` | boolean                                                                                        | `false`        | Full width on small screens only             |
| `isLoading`         | `isLoading`            | boolean                                                                                        | `false`        | Shows a spinner and blocks clicks and form submission. Stays focusable, with `aria-busy` and `aria-disabled` |
| `disabled`          | `disabled`             | boolean                                                                                        | `false`        | Disables the button                          |
| `state`             | `state`                | `"normal"` \| `"focus"` \| `"hover"` \| `"active"`                                             | —              | Forces a visual state, for documentation only |

The loading animation comes from the Punkt CDN. Override it per button with `loadingAnimationPath` or for the whole page with `window.pktAnimationPath`.

## Events

| Event (React) | Event (Elements) | Description           |
| ------------- | ---------------- | --------------------- |
| `onClick`     | `click`          | The button was clicked |

## Examples

```jsx
import { PktButton } from '@oslokommune/punkt-react'

<PktButton type="submit">Send søknad</PktButton>

<PktButton skin="secondary" variant="icon-left" iconName="download">
  Last ned
</PktButton>

<PktButton color="red" isLoading={deleting}>Slett</PktButton>
```

```html
<pkt-button skin="secondary" variant="icon-left" iconName="download" full-width-on-mobile>
  Last ned
</pkt-button>
```
