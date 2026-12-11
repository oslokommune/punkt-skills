# Breakpoints

Punkt's breakpoint scale, the responsive class suffixes, and the `bp()` and `cq()` SCSS mixins.

## Contents

- Breakpoint scale
- Responsive classes
- Adding your own breakpoints
- SCSS breakpoint mixin
- SCSS container query mixin

## Breakpoint scale

| Name         | Min width | Pixels  |
| ------------ | --------- | ------- |
| `mobile`     | 0         | 0       |
| `tablet`     | 48rem     | ~768px  |
| `tablet-big` | 64rem     | ~1024px |
| `laptop`     | 80rem     | ~1280px |

`mobile` is the base: unsuffixed classes are the mobile style, and there are no `mobile-up` classes. In plain CSS, write your own `@media (min-width: 48rem)` with these values.

## Responsive classes

Each family has variants for `tablet`, `tablet-big` and `laptop` that apply from that width up. The separator differs per family:

| Family          | Example                                      | Note |
| --------------- | -------------------------------------------- | ---- |
| Typography      | `.pkt-txt-36--tablet-up`, `.pkt-font-bold--tablet-up` | |
| Spacing         | `.mb-size-24--laptop-up`                     | Needs [`pkt-spacing-responsive`](getting-started.md#responsive-spacing) |
| Grid cell spans | `.pkt-cell--span6-tablet-up`                 | |
| Grid gaps       | `.pkt-grid--gap-size-32-tablet-up`           | |
| Visibility      | `.pkt-hide-tablet-up`, `.pkt-show-laptop-up` | |

```html
<h1 class="pkt-txt-36 pkt-txt-54--tablet-up">Heading</h1>
<div class="pkt-cell pkt-cell--span12 pkt-cell--span6-tablet-up">...</div>
```

## Adding your own breakpoints

Requires the SCSS setup. Punkt generates the responsive classes from `$breakpoints`, so adding an entry gives you classes for it. The config must be in its own file, for the reason given in [Adding your own values](spacing.md#adding-your-own-values):

```scss
// punkt-config.scss
@use 'sass:map';
@use '@oslokommune/punkt-css/dist/scss/abstracts/variables' as v;

v.$breakpoints: map.merge(v.$breakpoints, ('phablet': 36rem));
```

```scss
// main.scss
@use 'punkt-config';
@use '@oslokommune/punkt-css/dist/scss/pkt';
```

`@use ... with` doesn't work here: Sass refuses to configure a module that is already loaded, and reading the default loads it. A new breakpoint gives typography, grid and visibility classes at once, and spacing classes only if `pkt-spacing-responsive` is also imported.

## SCSS breakpoint mixin

```scss
@use '@oslokommune/punkt-css/dist/scss/abstracts/mixins/breakpoints' as *;

.my-component {
  padding: 1rem;

  @include bp('tablet-up') {
    padding: 2rem;
  }
}
```

| Call | Matches |
|---|---|
| `bp('tablet-up')`, `bp('tablet-big-up')`, `bp('laptop-up')` | From that width up (most common) |
| `bp('mobile')`, `bp('tablet')`, `bp('tablet-big')` | Only that tier (`tablet` is 768 to 1023px) |
| `bp('laptop')` | Same as `bp('laptop-up')`: laptop is the top tier |
| `bp('mobile-to-tablet')`, `bp('mobile-to-laptop')`, `bp('tablet-to-tablet-big')`, `bp('tablet-to-laptop')` | From the first up to just below the second |
| `bp(50rem)` | Any value: `min-width: 50rem` |

`bp('phablet')`, `bp('phablet-up')` and `bp('desktop-up')` stop the build with a Sass `@error`. Other range names are deprecated; see [Upgrading](upgrading.md).

## SCSS container query mixin

`cq()` writes a container query, with a media query of the same width as fallback where container queries aren't supported:

```scss
@use '@oslokommune/punkt-css/dist/scss/abstracts/mixins/container-queries' as *;

.parent {
  container-type: inline-size;
  container-name: my-container;
}

.child {
  @include cq('my-container', 48rem) {
    /* when the container is at least 48rem wide */
  }
}
```
