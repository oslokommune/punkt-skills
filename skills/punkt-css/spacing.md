# Spacing

The `size-*` spacing scale, the margin and padding classes built from it, and how to add your own values.

## Contents

- The scale
- Margin and padding classes
- Responsive spacing classes
- SCSS usage
- Adding your own values

## The scale

These 19 values mirror Figma. Use them for all spacing.

| Token      | Value    | Pixels |
| ---------- | -------- | ------ |
| `size-0`   | 0        | 0      |
| `size-2`   | 0.125rem | 2px    |
| `size-4`   | 0.25rem  | 4px    |
| `size-6`   | 0.375rem | 6px    |
| `size-8`   | 0.5rem   | 8px    |
| `size-12`  | 0.75rem  | 12px   |
| `size-16`  | 1rem     | 16px   |
| `size-24`  | 1.5rem   | 24px   |
| `size-32`  | 2rem     | 32px   |
| `size-40`  | 2.5rem   | 40px   |
| `size-48`  | 3rem     | 48px   |
| `size-56`  | 3.5rem   | 56px   |
| `size-64`  | 4rem     | 64px   |
| `size-72`  | 4.5rem   | 72px   |
| `size-80`  | 5rem     | 80px   |
| `size-88`  | 5.5rem   | 88px   |
| `size-96`  | 6rem     | 96px   |
| `size-104` | 6.5rem   | 104px  |
| `size-128` | 8rem     | 128px  |

Two half-steps also exist, `size-10` (10px) and `size-20` (20px). They are not in the docs and stay only because teams use them; pick a scale value in new code.

## Margin and padding classes

Format: `{type}{direction}-{size}`, for example `mb-size-24`. All use `!important`.

- **Type:** `m` (margin), `p` (padding)
- **Direction:** `t`, `r`, `b`, `l`, `x` (inline), `y` (block), or none (all sides)

The direction letters are physical names, but the classes compile to logical properties (`mb-` is `margin-block-end`, `px-` is `padding-inline`), so spacing follows the writing direction.

```html
<p class="mb-size-24">Paragraph with 24px bottom margin</p>
<div class="p-size-16">16px padding on all sides</div>
<section class="my-size-32">32px above and below</section>
```

There is no `gap` class. Use the grid's `pkt-grid--gap-size-*` or set `gap` in your own CSS.

## Responsive spacing classes

Add `--{breakpoint}-up` (`tablet`, `tablet-big`, `laptop`) to apply spacing from that width:

```html
<p class="mb-size-16 mb-size-32--tablet-up">16px on mobile, 32px from tablet</p>
<div class="px-size-12 px-size-24--laptop-up">…</div>
```

**These classes need `pkt-spacing-responsive`,** which `pkt.min.css` does not include. See [Responsive spacing](getting-started.md#responsive-spacing) for the CDN, `@layer` and SCSS lines.

## SCSS usage

Requires the SCSS setup.

```scss
@use 'sass:map';
@use '@oslokommune/punkt-css/dist/scss/abstracts/variables';

.my-element {
  padding: map.get(variables.$spacing, 'size-24');
  margin-block-end: map.get(variables.$spacing, 'size-16');
}
```

`map.get` on a key that isn't in `$spacing` returns `null`, and Sass drops the declaration without an error. Check the name if a spacing value seems to have no effect.

## Adding your own values

Punkt generates the classes from `$spacing`, so adding an entry gives you its classes. The config **must be in its own file**: Sass runs every `@use` before the rest of a file, so a merge next to `@use 'pkt'` runs after Punkt has generated its classes, with no error and no effect.

```scss
// punkt-config.scss
@use 'sass:map';
@use '@oslokommune/punkt-css/dist/scss/abstracts/variables' as v;

v.$spacing: map.merge(v.$spacing, ('size-52': 3.25rem, 'size-200': 12.5rem));
```

```scss
// main.scss
@use 'punkt-config';
@use '@oslokommune/punkt-css/dist/scss/pkt';
```

`map.merge` keeps Punkt's own entries, so components keep every value they depend on. The order of `$spacing` decides which class wins when two of the same type sit on one element. The same pattern works for `$breakpoints`.
