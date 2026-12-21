# Dark Mode

How the dark and light scopes are generated, when a component needs its own dark rules, and how to keep a skin light. The consumer view is in [punkt-css: Dark Mode](../punkt-css/dark-mode.md).

## How it is generated

`base/_colors-tokens.scss` builds both scopes from `$pkt-semantic-color-modes` (see [Colors & Theming](colors-and-theming.md)):

- `:root` gets every token's light value.
- `:root[data-mode=dark], :root [data-mode=dark]` gets the tokens whose dark value differs, plus `color-scheme: dark`, so native controls (date pickers, spinners, scrollbars) go dark too. `color-scheme` is not set on `:root`, so pages without Punkt dark mode keep their own.
- `[data-mode=light]` resets every token whose dark value differs back to light and sets `color-scheme: light`.

Change the pair in the map, never the generated output. Components that use `color-token()` or `var(--pkt-color-…)` then adapt with no rules of their own.

The tokens paint nothing. `base/_defaults.scss` paints the page with `:where(body) { background-color: background-default }` in every mode. Without it, dark mode on `<body>` left the browser canvas white, because `color-scheme` on `<body>` doesn't reach the canvas, and axe reported light text on white. It sits on `body`, not `html`: a body background propagates to the canvas, so the colour follows `data-mode` on either element, and a consumer's own `body` background still fills the whole canvas. `:where()` keeps it at zero specificity. Nested dark sections are left alone: a component or consumer that sets `data-mode="dark"` paints its own background.

## Component dark rules

Add dark rules only for what tokens can't express, such as a shadow's opacity, or brand-coloured skins. Two placements are used:

```scss
.pkt-component {
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);

  // Next to the property: for one or two overrides
  [data-mode='dark'] & {
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.4);
  }
}

// Grouped at the end: for many, as the button skins do
@at-root [data-mode='dark'] .pkt-btn#{$css-skin} { … }
```

## Keeping a skin light inside dark mode

Some skins have no dark design and must look exactly like light mode inside `[data-mode="dark"]`. Swapping a few tokens on the component isn't enough: links, buttons and icons inside still get dark values. Use the light scope: the component markup sets `data-mode="light"`.

- The skins are listed in `shared-types`: `ACCORDION_LIGHT_ONLY_SKINS` (`shared-types/accordion.ts`, set on each row) and `CARD_LIGHT_ONLY_SKINS` (`shared-types/card.ts`, set on the `<article>`), in both React and Elements.
- Put the attribute on an element in light DOM. In Elements the global stylesheet doesn't reach into a shadow root.
- The light scope resets tokens, not `color`, and `[data-mode=light]` has no `color` rule of its own. The element with `data-mode="light"` must set `color` to `text-body-default` itself, as `.pkt-accordion-item` and `.pkt-card` do.
