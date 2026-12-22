# Colors

Punkt's colour tokens, how to use them in CSS, SCSS and HTML, and the full token list.

## Contents

- Brand and semantic tokens
- Using colours
- Semantic tokens
- Brand tokens

## Brand and semantic tokens

- **Brand tokens** say what the colour _is_: `brand-dark-blue-1000`.
- **Semantic tokens** say what it is _for_: `text-body-default`. Named `{ui-element}-{situation}-{variant/state}`.

**Use semantic tokens.** They carry the dark mode decision (see [Dark Mode](dark-mode.md)); brand tokens never change. Use a brand token only when no semantic token fits.

**Purple is reserved for keyboard focus.** Never use `--pkt-color-brand-purple-1000` for anything except the focus border shown on keyboard navigation (`:focus-visible`), and set that through `--pkt-color-border-states-focus`, not the brand token. No purple backgrounds, text, icons, other borders, charts or decoration: it would weaken the focus signal.

## Using colours

Every token is a custom property on `:root`, named `--pkt-color-{token}`. Use it the same way in CSS and SCSS:

```css
.my-element {
  color: var(--pkt-color-text-body-default);
  background-color: var(--pkt-color-background-subtle);
  border: 1px solid var(--pkt-color-border-default);
}
```

Helper classes apply one token with `!important`. `{name}` is the token name without `--pkt-color-`:

| Class                      | Property           |
| -------------------------- | ------------------ |
| `.pkt-color-bg-{name}`     | `background-color` |
| `.pkt-color-txt-{name}`    | `color`            |
| `.pkt-color-border-{name}` | `border-color`     |

```html
<div class="pkt-color-bg-surface-default-faded-green">
  <p class="pkt-color-txt-text-body-dark">Dark text on green surface</p>
  <aside class="pkt-color-border-border-green">Green border</aside>
</div>
```

Don't use the old `.bg-*` and `.txt-*` classes or the `grays-gray-*` tokens; see [Upgrading](upgrading.md#deprecated-but-still-working).

## Semantic tokens

### Background (page level)

| Token                    | Use                                        |
| ------------------------ | ------------------------------------------ |
| `background-default`     | Page background (white; dark in dark mode) |
| `background-subtle`      | Slightly tinted background                 |
| `background-card`        | Card background (light gray; dark gray)    |
| `background-transparent` | Transparent                                |

### Surface (panels, sections, buttons)

Three neutral surfaces follow the mode; use them for surfaces that should go dark:

| Token                     | Light          | Dark            |
| ------------------------- | -------------- | --------------- |
| `surface-subtle-default`  | white          | `neutrals-1000` |
| `surface-default-default` | `neutrals-100` | `neutrals-900`  |
| `surface-strong-default`  | `neutrals-200` | `neutrals-800`  |

Every other surface token is the same in both modes:

- **Default:** `surface-default-faded-green`, `surface-default-faded-red`, `surface-default-gray`, `surface-default-light-beige`, `surface-default-light-blue`, `surface-default-light-green`, `surface-default-pale-blue`, `surface-default-red`, `surface-default-yellow`
- **Strong (saturated):** `surface-strong-beige`, `surface-strong-blue`, `surface-strong-dark-blue`, `surface-strong-dark-green`, `surface-strong-gray`, `surface-strong-green`, `surface-strong-light-green`, `surface-strong-red`, `surface-strong-yellow`
- **Subtle:** `surface-subtle-gray`, `surface-subtle-light-blue`, `surface-subtle-light-red`, `surface-subtle-pale-blue`, `surface-subtle-white`

### Border

- `border-default`, `border-subtle`
- Coloured: `border-beige`, `border-blue`, `border-gray`, `border-green`, `border-light-beige`, `border-red`, `border-yellow`
- States: `border-states-active`, `border-states-disabled`, `border-states-focus` (focus ring), `border-states-hover`

### Text

| Token                  | Use                               |
| ---------------------- | --------------------------------- |
| `text-body-default`    | Body text                         |
| `text-body-dark`       | Dark text, for light backgrounds  |
| `text-body-light`      | Light text, for dark backgrounds  |
| `text-placeholder`     | Placeholder text                  |
| `text-action-normal`   | Links and actions                 |
| `text-action-hover`    | Links and actions, hover          |
| `text-action-active`   | Links and actions, active         |
| `text-action-disabled` | Links and actions, disabled       |

### Component tokens

Used by Punkt's own components; reuse them only when building a look-alike:

- `input-background-{normal,open,disabled}`, `input-border-{normal,hover,active,disabled,error}`, `input-text-{normal,hover,active,disabled,error,open}`
- `input-check-background`, `input-check-border`, `input-check-text-active`, `input-check-text-hover`
- `tag-background-{normal,hover,active,focus}`, `tag-text-{normal,hover,active,focus}`
- `button-{primary,secondary,tertiary}-{background,border,text}-{state}`
- `spinner-border-normal` (the ring), `spinner-border-blue` and `spinner-border-rainbow` (the moving segment)

## Brand tokens

Prefix `brand-`. The neutral scale runs light to dark as the numbers rise.

| Family      | Tokens and values |
| ----------- | ----------------- |
| Blue        | `blue-100` #f1fdff, `blue-200` #e5fcff, `blue-300` #d1f9ff, `blue-500` #b3f5ff, `blue-1000` #6fe9ff |
| Dark blue   | `dark-blue-700` #6a698b, `dark-blue-1000` #2a2859 |
| Warm blue   | `warm-blue-1000` #1f42aa |
| Green       | `green-400` #c7fde9, `green-1000` #43f8b6, `light-green-400` #e5ffe6, `light-green-1000` #c7f6c9, `dark-green-1000` #034b45 |
| Red         | `red-100` #fff2f1, `red-400` #ffdfdc, `red-600` #ffb4ac, `red-1000` #ff8274 |
| Yellow      | `yellow-500` #ffe7bc, `yellow-1000` #f9c66b |
| Beige       | `light-beige-1000` #f8f0dd, `dark-beige-1000` #d0bfae |
| Purple      | `purple-1000` #e0adff (keyboard focus border only) |
| Neutrals    | `neutrals-white` #ffffff, `-50` #f9f9f9, `-100` #f2f2f2, `-200` #e6e6e6, `-300` #cccccc, `-400` #b3b3b3, `-500` #9a9a9a, `-600` #808080, `-700` #666666, `-800` #4d4d4d, `-900` #333333, `-1000` #2c2c2c, `neutrals-black` #000000, `neutrals-transparent` |

So the full custom property is, for example, `--pkt-color-brand-neutrals-200`.
