# Getting Started

Loading Punkt CSS from the CDN or npm, overriding it with `@layer`, and the CSP it needs.

## Contents

- Setup
- Overriding Punkt with `@layer`
- Responsive spacing
- What is in the stylesheet
- Using SCSS abstracts
- Content Security Policy (CSP)

## Setup

### CDN

```html
<link href="https://punkt-cdn.oslo.kommune.no/20/css/pkt.min.css" rel="stylesheet" />
```

This is all of Punkt: normalise, base styles, element styles and component styles. Fonts load from the CDN automatically.

### SCSS

For projects with a Sass build step. Gives access to Punkt's SCSS variables, mixins and functions.

```sh
npm add @oslokommune/punkt-css @oslokommune/punkt-assets
npm add -D sass
```

```scss
@use '@oslokommune/punkt-css/dist/scss/abstracts/variables' with (
  $font-path: '@oslokommune/punkt-assets/dist'
);
@use '@oslokommune/punkt-css/dist/scss/pkt';
```

The `$font-path` override points the font files at the assets package. It must come before anything else loads Punkt: if another file has already loaded `abstracts` or `pkt`, Sass stops with "This module was already loaded, so it can't be configured using "with"".

## Overriding Punkt with `@layer`

Put Punkt in a cascade layer and your own styles win without raising their specificity. This is the recommended way to override Punkt.

CDN, with all of Punkt already inside `@layer punkt`:

```html
<link href="https://punkt-cdn.oslo.kommune.no/20/css/pkt.layer.min.css" rel="stylesheet" />
```

```css
@layer punkt, app;

@layer app {
  .my-component {
    color: red;
  }
}
```

Declare `@layer punkt, app;` up front so the order holds whichever stylesheet the browser parses first.

SCSS: use `pkt.layer` instead of `pkt`, with the same `$font-path` line as above:

```scss
@use '@oslokommune/punkt-css/dist/scss/pkt.layer';
```

To load only parts of Punkt, import the regular files into the layer yourself, in this order:

```css
@layer punkt, app;

@import url('https://punkt-cdn.oslo.kommune.no/20/css/pkt-normalise.min.css') layer(punkt);
@import url('https://punkt-cdn.oslo.kommune.no/20/css/pkt-base.min.css') layer(punkt);
@import url('https://punkt-cdn.oslo.kommune.no/20/css/pkt-elements.min.css') layer(punkt);
@import url('https://punkt-cdn.oslo.kommune.no/20/css/pkt-components.min.css') layer(punkt);
```

Put all of Punkt in one layer. Split across layers, or partly unlayered, Punkt's own files start competing: the link styles in `pkt-base` could beat the button styles in `pkt-components`.

## Responsive spacing

Margin and padding classes with a breakpoint suffix (`mb-size-32--tablet-up`) are **not** in `pkt.min.css` or `pkt-base`. Load them after Punkt:

```html
<link href="https://punkt-cdn.oslo.kommune.no/20/css/pkt.min.css" rel="stylesheet" />
<link href="https://punkt-cdn.oslo.kommune.no/20/css/pkt-spacing-responsive.min.css" rel="stylesheet" />
```

With `@layer`, use the layered file next to `pkt.layer.min.css`:

```html
<link href="https://punkt-cdn.oslo.kommune.no/20/css/pkt.layer.min.css" rel="stylesheet" />
<link href="https://punkt-cdn.oslo.kommune.no/20/css/pkt-spacing-responsive.layer.min.css" rel="stylesheet" />
```

or, when importing files into the layer yourself:

```css
@import url('https://punkt-cdn.oslo.kommune.no/20/css/pkt-spacing-responsive.min.css') layer(punkt);
```

SCSS: add `@use '@oslokommune/punkt-css/dist/scss/pkt-spacing-responsive';` (or `pkt-spacing-responsive.layer`) after `pkt`.

## What is in the stylesheet

`pkt.min.css` is four groups, in this order: normalise (reset), base (fonts, colour tokens, typography, spacing utilities, containers, grid, layouts, visibility, accessibility helpers), elements (buttons, inputs, checkboxes, tables and other HTML controls) and components. These are groups, not CSS layers.

Entry points that ship as their own stylesheets:

| File | Contents |
|---|---|
| `pkt-tokens.min.css` | Colour custom properties, dark mode, `@font-face` |
| `pkt-utilities.min.css` | Spacing, colour and visibility helper classes. Needs `pkt-tokens` first |
| `pkt-grid.min.css` | Containers, grid, responsive span and gap classes (`pkt-cell--span6-tablet-up`) and layouts. Needs `pkt-tokens` first |
| `pkt-spacing-responsive.min.css` | Responsive margin and padding classes (see above) |
| `pkt-normalise.min.css` | Reset only |
| `pkt-base.min.css` | Base styles only |
| `pkt-elements.min.css` | Styled HTML elements only |
| `pkt-components.min.css` | Components only |

Only `pkt` and `pkt-spacing-responsive` have a `.layer.min.css` twin wrapped in `@layer punkt`. Per-component files (`components/alert.min.css`, `elements/button.min.css`) also exist; prefer the grouped entries.

## Using SCSS abstracts

With the SCSS setup you can use Punkt's variables and mixins in your own files without emitting any CSS:

```scss
@use 'sass:map';
@use '@oslokommune/punkt-css/dist/scss/abstracts/variables';
@use '@oslokommune/punkt-css/dist/scss/abstracts/mixins/breakpoints' as *;
@use '@oslokommune/punkt-css/dist/scss/abstracts/mixins/typography' as *;

.my-component {
  padding: map.get(variables.$spacing, 'size-24');

  @include bp('tablet-up') {
    padding: map.get(variables.$spacing, 'size-32');
  }
}
```

SCSS variables, mixins and functions are not available from the CDN.

## Content Security Policy (CSP)

Punkt loads fonts, styles and scripts from `https://punkt-cdn.oslo.kommune.no/`, and the icons in its components from `https://cdn.ikoner.oslo.kommune.no/` with `fetch`. A site with a CSP must allow both:

```
Content-Security-Policy:
  default-src 'self';
  font-src 'self' https://punkt-cdn.oslo.kommune.no/;
  img-src 'self' https://punkt-cdn.oslo.kommune.no/;
  script-src 'self' https://punkt-cdn.oslo.kommune.no/;
  style-src 'self' 'unsafe-inline' https://punkt-cdn.oslo.kommune.no/;
  connect-src 'self' https://punkt-cdn.oslo.kommune.no/ https://cdn.ikoner.oslo.kommune.no/;
```

`style-src` needs `'unsafe-inline'` because of SVG styling and some web component features; nonces work instead but need server-side support. Always tell users to configure CSP when setting up Punkt: a missing entry is a common cause of broken fonts, empty icons and invisible components.
