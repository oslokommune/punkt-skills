# Helper Classes

Text alignment and truncation, `display: contents`, link classes and forced-state classes.

## Text alignment

| Class             | Effect               |
| ----------------- | -------------------- |
| `.pkt-txt-start`  | `text-align: left`   |
| `.pkt-txt-center` | `text-align: center` |
| `.pkt-txt-end`    | `text-align: right`  |

## Text truncation

- `.pkt-truncate-text`: one line, cut off with an ellipsis. Needs a block or inline-block element.
- `.pkt-txt-nowrap`: one line, not cut off.

## Display contents

`.pkt-contents` sets `display: contents`: the element's children act as children of its parent. Use it for a wrapper that must not affect layout, such as one between a grid and its cells:

```html
<div class="pkt-grid">
  <div class="pkt-contents">
    <div class="pkt-cell pkt-cell--span6">Cell 1</div>
    <div class="pkt-cell pkt-cell--span6">Cell 2</div>
  </div>
</div>
```

## Links

`.pkt-link` styles an inline link with underline and action colours for every state.

```html
<a href="/om-oss" class="pkt-link">Om oss</a>

<a href="/tilbake" class="pkt-link pkt-link--icon-left">
  <pkt-icon name="chevron-thin-left"></pkt-icon>
  Tilbake
</a>
```

`--icon-left` and `--icon-right` place an icon before or after the text.

`.pkt-link` on a `<button>` gives it the link's colour, underline and states, and inherits font, line height and letter spacing from the text around it. A button is an inline block, so a long button text moves to its own line instead of wrapping with the surrounding text. Use `<a>` when the target is a URL.

## Forced states

Every interactive component has a modifier class per state for docs, demos and screenshots: `--hover`, `--focus`, `--active` and `--visited`, on the element that would otherwise match `:hover`, `:focus`/`:focus-visible`/`:focus-within`, `:active` or `:visited`.

```html
<a class="pkt-link pkt-link--hover" href="#">Hover</a>
<button class="pkt-btn pkt-btn--secondary pkt-btn--focus">Focus</button>
<div class="pkt-input__container pkt-input__container--focus">
  <input class="pkt-input pkt-input--focus" />
</div>
```

Put the class on every element that would match the state: a container with focus styling needs its own `--focus`, and an element with two blocks needs both blocks' classes. Never use them for real interaction.
