# Typography & Layout

Text classes, heading sizes, the typography mixins, and the page shell with its layout patterns.

## Contents

- Body and heading defaults
- Typography classes
- Responsive typography
- Recommended heading sizes
- SCSS typography mixins
- Layout

Text alignment, truncation and link classes are in [Helper Classes](helper-classes.md).

## Body and heading defaults

`<body>` gets Oslo Sans (`'Oslo Sans', arial, sans-serif`), 1rem, light weight (300), line height 1.75rem, `color: var(--pkt-color-text-body-default)` and `background-color: var(--pkt-color-background-default)`. The background has zero specificity, so your own `background` on `body` wins. It follows dark mode on `<html>` or `<body>`, and it covers a background set on `<html>`.

`h1` to `h6` are reset to 1rem and regular weight (400), and `h1` to `h4` lose their margins. A heading without a `pkt-txt-*` class looks like slightly bolder body text.

## Typography classes

`.pkt-txt-{size}` is regular weight; `.pkt-txt-{size}-{weight}` sets another weight.

- **Sizes:** 12, 14, 16, 18, 20, 22, 24, 26, 28, 30, 36, 40, 54
- **Weights:** no suffix = regular (400), `-light` (300), `-medium` (500), `-bold` (700)

`.pkt-txt-48` and `.pkt-txt-70` also exist, but only in regular and outside the documented scale. `.pkt-txt-48-medium` does nothing: write `pkt-txt-48 pkt-font-medium`.

```html
<p class="pkt-txt-16-light">Body text</p>
<h2 class="pkt-txt-36">Section heading</h2>
<span class="pkt-txt-14-medium">Small label</span>
```

Weight only, without changing size: `.pkt-font-light`, `.pkt-font-regular`, `.pkt-font-medium`, `.pkt-font-bold`. A weight class beats the weight in a `.pkt-txt-*` class regardless of class order.

## Responsive typography

Add `--{breakpoint}-up` (`tablet`, `tablet-big`, `laptop`) to apply a class from that width:

```html
<h1 class="pkt-txt-36 pkt-txt-54--tablet-up">Page title</h1>
```

A responsive text class resets the weight from its breakpoint. Weight classes have the same suffixes, so repeat the weight class for every responsive text class:

```html
<!-- Bold at every width. Without pkt-font-bold--tablet-up it turns light from tablet up -->
<p class="pkt-txt-16-light pkt-txt-20-light--tablet-up pkt-font-bold pkt-font-bold--tablet-up">…</p>
```

## Recommended heading sizes

| Level   | Mobile               | From tablet                     |
| ------- | -------------------- | ------------------------------- |
| h1      | `.pkt-txt-36`        | `.pkt-txt-54--tablet-up`        |
| h2      | `.pkt-txt-26`        | `.pkt-txt-36--tablet-up`        |
| h3      | `.pkt-txt-22`        | `.pkt-txt-30--tablet-up`        |
| h4      | `.pkt-txt-18-medium` | `.pkt-txt-24-medium--tablet-up` |
| h5      | not specified        | `.pkt-txt-22-medium`            |
| Ingress | `.pkt-txt-20-light`  | `.pkt-txt-24-light--tablet-up`  |
| Body    | `.pkt-txt-16-light`  | same                            |

## SCSS typography mixins

Requires the SCSS setup.

```scss
@use '@oslokommune/punkt-css/dist/scss/abstracts/mixins/typography' as *;
@use '@oslokommune/punkt-css/dist/scss/abstracts/mixins/breakpoints' as *;

.lead {
  @include get-text('pkt-txt-20-light');

  @include bp('tablet-up') {
    @include get-text-size('pkt-txt-24');
  }
}
```

`get-text` sets size, weight, line height and letter spacing. `get-text-size` sets everything except the weight, so use it at a breakpoint to keep the weight set earlier.

## Layout

### Page shell: `.pkt-layout`

```html
<div class="pkt-layout">
  <header>...</header>
  <main>...</main>
  <footer>...</footer>
</div>
```

The three direct children become grid rows: header and footer take their own height, main stretches, so the footer stays at the bottom of the viewport. Headers and footers (`<pkt-header>`, `<pkt-footer>`) handle their own full-width background and padding: never wrap them in a container.

### Layout patterns

Use `.pkt-container` and `.pkt-grid` inside `<main>` to control width and columns (see [Grid System](grid-system.md)).

**Basic page.** Content is 1204px wide at most, the same width as the footer content:

```html
<div class="pkt-layout">
  <pkt-header>...</pkt-header>
  <main class="pkt-container">
    <h1 class="pkt-txt-36 pkt-txt-54--tablet-up">Page title</h1>
    <p class="pkt-txt-16-light">Content goes here.</p>
  </main>
  <pkt-footer>...</pkt-footer>
</div>
```

**Narrow article:** `<main class="pkt-container pkt-container--tablet">`.

**Sidebar.** Stacked on mobile, side by side from laptop:

```html
<main class="pkt-container">
  <div class="pkt-grid">
    <nav class="pkt-cell pkt-cell--span12 pkt-cell--span3-laptop-up">Side navigation</nav>
    <article class="pkt-cell pkt-cell--span12 pkt-cell--span9-laptop-up">Main content</article>
  </div>
</main>
```

**Landing page with full-width sections.** Leave `<main>` unconstrained and put a container in each section:

```html
<main>
  <section class="pkt-color-bg-surface-subtle-gray py-size-64">
    <div class="pkt-container">
      <h2 class="pkt-txt-26 pkt-txt-36--tablet-up">Hero section</h2>
    </div>
  </section>
  <section class="py-size-64">
    <div class="pkt-container">
      <div class="pkt-grid">
        <div class="pkt-cell pkt-cell--span12 pkt-cell--span4-tablet-up">Card 1</div>
        <div class="pkt-cell pkt-cell--span12 pkt-cell--span4-tablet-up">Card 2</div>
        <div class="pkt-cell pkt-cell--span12 pkt-cell--span4-tablet-up">Card 3</div>
      </div>
    </div>
  </section>
</main>
```

**Dashboard or web app.** Full-width container, no gap, navigation column:

```html
<main class="pkt-container pkt-container--full">
  <div class="pkt-grid pkt-grid--full pkt-grid--gap-size-0">
    <aside class="pkt-cell pkt-cell--span12 pkt-cell--span2-tablet-up pkt-color-bg-surface-subtle-gray">
      App navigation
    </aside>
    <div class="pkt-cell pkt-cell--span12 pkt-cell--span10-tablet-up p-size-24 p-size-32--laptop-up">
      Dashboard content
    </div>
  </div>
</main>
```

`p-size-32--laptop-up` needs `pkt-spacing-responsive` (see [Responsive spacing](getting-started.md#responsive-spacing)).
