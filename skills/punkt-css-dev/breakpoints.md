# Breakpoints & Responsive

Which responsive tool to use where, the `bp()`, `bp-up()` and `cq()` mixins, and how to generate responsive utility classes. Breakpoint values and `bp()` names are listed in [punkt-css: Breakpoints](../punkt-css/breakpoints.md); the source is `abstracts/variables/_breakpoints.scss`.

## Contents

- Which tool
- Container queries in components
- `bp()` and `bp-up()`
- Generating responsive classes
- When a component can't be its own container

## Which tool

| You are styling | Use |
|---|---|
| A component's own layout | A container query: `cq()` or native `@container` |
| Page layout, grid, utility classes | `bp()` with a name (`bp('tablet-up')`) |
| A loop over `$breakpoints` | `bp-up($value)` |

Write mobile first: base styles unsuffixed, overrides from a breakpoint up. Don't write raw `@media` for a breakpoint; the one exception is the table below.

## Container queries in components

`cq($name, $min-width)` (`mixins/_container-queries.scss`) emits `@container $name (min-width: …)`, with a media query of the same width as fallback where container queries aren't supported:

```scss
@use '../abstracts/mixins/container-queries' as *;

.pkt-component__wrapper {
  container: component / inline-size;
}

@include cq('component', 48rem) {
  .pkt-component__content {
    flex-direction: row;
  }
}
```

Native `@container` is fine when you need `max-width` or a range (`components/_pagination.scss` uses `@container pkt-pagination (max-width: …)`). A container can't query itself, and can't take its width from its content; see [Card and pagination](component-notes.md#card-and-pagination-container-width).

## `bp()` and `bp-up()`

`bp()` takes a **name**: `bp('tablet-up')`, `bp('tablet')`, `bp('mobile-to-tablet')`. `bp('phablet')`, `bp('phablet-up')` and `bp('desktop-up')` stop the build with an `@error` (see [Upgrading](upgrading.md)).

`bp-up()` takes a **value** and is what loops over `variables.$breakpoints` need. For `0` (`mobile`) it emits no media query at all, just the content. Don't pass a value to `bp()` instead: `bp('#{$bp-value}')` falls through to the generic branch and emits `@media screen and (min-width: 0)`.

## Generating responsive classes

Put the breakpoint loop **outside** and `bp-up()` outside the value loop:

```scss
@each $bp-name, $bp-value in variables.$breakpoints {
  @if $bp-value != 0 {
    @include bp-up($bp-value) {
      @each $name, $value in $some-map {
        .u-#{$name}--#{$bp-name}-up {
          prop: $value;
        }
      }
    }
  }
}
```

- **Skip the `0` tier**, or you emit `--mobile-up` copies of the base class.
- **Breakpoint outermost.** With the value loop outside, output is ordered by value instead of breakpoint, so the widest value wins instead of the narrowest breakpoint: `mb-size-32--tablet-up mb-size-16--laptop-up` would give 32px at laptop.
- **Don't merge the remaining `@media` blocks** to save bytes. Merging means reordering, which moves rules away from the near-identical text they compress against and makes the gzipped file larger.

Put new responsive utility loops in `base/_spacing-responsive.scss` or `base/_grid-responsive.scss` (see [Directory Structure](directory-structure.md#what-lives-where-in-base)).

## When a component can't be its own container

An element with `display: table` can't be a query container, and Punkt can't add a wrapper without changing markup consumers rely on. So `elements/_table.scss` writes its responsive rules once as the private `-responsive` mixin and includes them twice: in a viewport media query, and in an unnamed `@container` query that matches the nearest container a consumer has set up.

```scss
@media screen and (max-width: map.get(variables.$breakpoints, 'tablet')) {
  @include -responsive;
}

@container (max-width: #{map.get(variables.$breakpoints, 'tablet')}) {
  @include -responsive;
}
```

`cq()` doesn't fit: it uses the container query *instead of* the media query when supported, so a table without a container around it would never switch.
