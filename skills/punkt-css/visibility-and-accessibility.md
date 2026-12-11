# Visibility & Accessibility

Classes that hide and show content per breakpoint, hide it visually only, or add a skip link.

## Visibility classes

| Class                       | Effect                           |
| --------------------------- | -------------------------------- |
| `.pkt-hide`                 | `display: none`                  |
| `.pkt-show`                 | `display: block`                 |
| `.pkt-hide-{breakpoint}-up` | Hidden from that breakpoint up   |
| `.pkt-show-{breakpoint}-up` | Shown from that breakpoint up    |

Breakpoints: `tablet`, `tablet-big`, `laptop`. Combine a base class with a suffixed one:

```html
<p class="pkt-hide-tablet-up">Mobile only</p>
<p class="pkt-hide pkt-show-tablet-up">From tablet up</p>
<p class="pkt-hide pkt-show-tablet-up pkt-hide-laptop-up">Tablet and tablet-big only</p>
```

The `hidden` attribute also works on Punkt's custom elements: Punkt sets `[hidden]:not([hidden='until-found']) { display: none !important }`, which beats the `display` rules on hosts such as `pkt-textinput`.

## Screen-reader-only text: `.pkt-sr-only`

Hides content visually and keeps it for screen readers, for example a heading that names a navigation landmark or a label the layout makes visually redundant.

```html
<h2 class="pkt-sr-only">Navigasjon</h2>
```

Don't use it for skip links: it stays hidden on focus too. Use `.pkt-skiplink`.

## Skip link: `.pkt-skiplink`

Hidden until focused, then shown fixed in the top left corner.

```html
<a href="#main-content" class="pkt-skiplink">Hopp til hovedinnhold</a>
<pkt-header>...</pkt-header>
<main id="main-content">...</main>
```

Make it the first focusable element on the page, and give the target a matching `id`.
