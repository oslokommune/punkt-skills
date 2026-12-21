# Colors & Theming

The colour maps, how to use a colour in SCSS, component tokens, and colouring icons. The token list itself is in [punkt-css: Colors](../punkt-css/colors.md).

## Contents

- The colour maps
- Using a colour: `color-token()`
- Component tokens
- Icon colours

## The colour maps

All in `abstracts/variables/_colors.scss`:

- **`$pkt-colors`**: brand colours, plus the deprecated `grays-gray-*`. Same in both modes.
- **`$pkt-semantic-color-modes`**: the source of every semantic token, as a `(light, dark)` pair of `$pkt-colors` names. `null` as the dark value means the same in both modes.

  ```scss
  $pkt-semantic-color-modes: (
    surface-strong-blue: (brand-blue-1000, null),
    text-body-default: (brand-dark-blue-1000, brand-neutrals-200),
  );
  ```

  Add a token here and decide its dark value at the same time.
- **`$pkt-semantic-colors`** and **`$pkt-semantic-colors-dark`**: derived from the pairs, `token -> colour`, one per mode, each holding every token. They keep the shape consumers read with `map.get()` and configure with `@use … with ()`. Never add tokens to them, and never change their shape: a pair-shaped public map breaks consumers silently.
- **`$colors`**: deprecated legacy tokens behind the old `.bg-*`/`.txt-*` classes.

`base/_colors-tokens.scss` emits the light map on `:root`, the tokens whose dark value differs under `[data-mode="dark"]`, and the light scope (see [Dark Mode](dark-mode.md)). `base/_colors-utilities.scss` generates the `.pkt-color-*` classes from the brand and semantic maps.

## Using a colour: `color-token()`

```scss
@use '../abstracts/functions';

.pkt-component {
  color: functions.color-token('text-body-default');
  // => color: var(--pkt-color-text-body-default, #2a2859);
}
```

This is the default for new and changed code; recently reworked partials (`_tag.scss`, `_card.scss`, `_section.scss`) use nothing else. The fallback comes from the map so it can't go stale, and an unknown name stops the build. It accepts semantic tokens and brand colours: use a semantic token whenever one exists. Inside an interpolated context (a `var()` fallback, a gradient, a mixin argument) wrap it: `#{functions.color-token('…')}`. The fallback is always the light value.

Existing `var(--pkt-color-…)` declarations are equivalent at runtime; convert them when you touch the rule. Never use `map.get(variables.$pkt-semantic-colors, …)` for a colour: it bakes in the light value and ignores dark mode.

## Component tokens

Skins set component-scoped custom properties that the base rules read (see [Skins](component-patterns.md#skins)).

`elements/_button.scss` is the special case: its `$-skins` map writes the generic `--pkt-color-button-*` properties per skin and per mode. `primary`, `secondary` and `tertiary` point at the global `button-{variant}-*` semantic tokens; the colour variants (green, blue, beige, yellow, red) have no design tokens and use brand colours directly.

## Icon colours

**Inline icons use `--fg-color`, not `color`.** Punkt's SVG icons have `fill="var(--fg-color, #2A2859)"` built in, so an icon stays dark blue whatever the text colour. Set `--fg-color: currentColor` on the icon so it follows the text in every state, or set it next to `color`. When debugging, check the computed `fill` on the `<path>`, not the `<svg>`.

**Dark mode has a fallback in `components/_icon.scss`.** Under `[data-mode=dark]` the root `<svg>` of a `.pkt-icon` gets `fill: var(--fg-color, currentColor)`, so an icon nobody coloured follows the text. It matches only roots whose fill falls back to `#2A2859`, and sets `fill`, not `--fg-color`:

- A few icons (`alert-circle`, `face-sad` and others) give inner `<g>` elements their own fallback colour. A global `--fg-color` would flatten them into one colour; a `fill` on the root leaves them alone.
- The Oslo logo (`fill="none"`) and the animations (no `fill`) must not get a fill.
- A `--fg-color` that a component or consumer sets on an ancestor still wins, which a `--fg-color` set on the icon would override.

**Icons in `background-image` can't be coloured.** An SVG in `url()` renders in isolation: no custom property reaches it. Don't switch to `mask-image` either: a CDN URL needs CORS and a `data:` URI is blocked by the CSP Punkt recommends. For simple shapes, draw the icon with `clip-path: polygon()` on a pseudo-element and colour it with `background-color`. `$check-medium-shape` and `$minus-sign-shape` in `elements/_checkbox-radio.scss` are the reference.
