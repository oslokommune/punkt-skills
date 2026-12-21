# Dark Mode

Turning on dark mode for a page or section, and what changes with it.

## Activation

`data-mode="dark"` on any element puts everything inside it in dark mode:

```html
<body data-mode="dark">...</body>
```

The dark scope also sets `color-scheme: dark`, so native controls (date pickers, number spinners, scrollbars) go dark too.

The page background is `<body>`'s `background-default`, so it goes dark too ([body defaults](typography-and-layout.md#body-and-heading-defaults)). A dark section paints nothing: give it a background yourself, or its light text sits on the light page.

```html
<section data-mode="dark" class="pkt-color-bg-background-default p-size-32">...</section>
```

### Light mode inside dark mode

`data-mode="light"` brings back light-mode values inside a dark scope, including links, buttons and form fields. Use it for content that has no dark design. Some components do this themselves, for example the `beige` and `blue` accordion skins.

```html
<body data-mode="dark">
  <div data-mode="light" class="pkt-color-bg-background-default pkt-color-txt-text-body-default p-size-32">
    ...
  </div>
</body>
```

The light scope resets tokens, not text colour: text inherits the colour already computed in the dark parent. Set the colour on the light element itself (`pkt-color-txt-text-body-default` above).

## What changes

Under `[data-mode="dark"]`, semantic tokens that need a different value get one. Anything that uses them, through `var(--pkt-color-…)` or a `pkt-color-*` class, adapts with no extra CSS:

```css
.my-card {
  background-color: var(--pkt-color-background-card);
  color: var(--pkt-color-text-body-default);
  border: 1px solid var(--pkt-color-border-default);
}
```

| Tokens | In dark mode |
| --- | --- |
| `background-*`, `text-*`, `border-default`, `border-subtle`, `border-states-*` except focus, `input-*`, `tag-*`, `button-*`, `spinner-*` | Change where needed |
| `surface-subtle-default`, `surface-default-default`, `surface-strong-default` | Change: these are the surfaces meant to go dark |
| Every other `surface-*` | Stay the same |
| Coloured `border-*`, `border-states-focus`, `text-body-dark`, `input-text-error` | Stay the same, by design |
| `brand-*` and their helper classes | Never change |

This is why semantic tokens beat brand tokens: the token carries the dark mode decision.

Icons in the default dark blue follow the text colour in dark mode. Multi-colour icons keep their colours, and a `--fg-color` you set still wins.

To target dark mode explicitly in your own CSS:

```css
[data-mode='dark'] .my-element {
  /* dark-only overrides */
}
```
