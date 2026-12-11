# Grid System

Containers that constrain width, and the 12-column grid with its cells.

## Contents

- Container: `.pkt-container`
- Grid: `.pkt-grid`
- Cell: `.pkt-cell`

For whole-page layouts built from these, see [Layout](typography-and-layout.md#layout).

## Container: `.pkt-container`

A centred wrapper with horizontal padding.

- **Padding:** `padding-inline` 1rem (16px), 2rem (32px) from tablet
- **Max width:** 79.25rem (1268px), which leaves 1204px for content: the content width on oslo.kommune.no and of `pkt-footer`, so page content and footer line up
- **Centring:** `margin-inline: auto`

| Modifier       | Max width       | Applies from |
| -------------- | --------------- | ------------ |
| `--full`       | 100%            | always       |
| `--phablet`    | 36rem (576px)   | 36rem        |
| `--tablet`     | 48rem (768px)   | 48rem        |
| `--tablet-big` | 64rem (1024px)  | 64rem        |
| `--laptop`     | 80rem (1280px)  | 80rem        |
| `--desktop`    | 100rem (1600px) | 100rem       |

Below its "applies from" width the container is 100% wide. These are widths, not breakpoints: there are no `phablet` or `desktop` breakpoints.

Alignment: `--left`, `--center` (default), `--right`. `--left` and `--right` use physical `margin-left`/`margin-right`, so they don't flip in right-to-left text.

```html
<div class="pkt-container">...</div>                        <!-- 1204px content, centred -->
<div class="pkt-container pkt-container--tablet">...</div>  <!-- narrow, for article text -->
<div class="pkt-container pkt-container--full">...</div>    <!-- full width -->
```

## Grid: `.pkt-grid`

- **Columns:** `repeat(12, 1fr)`
- **Gap:** 1rem (16px), 2rem (32px) from tablet
- **Width:** 100%, centred with `margin-inline: auto`

Modifiers:

- **Width:** the same six as the container (`--full`, `--phablet`, `--tablet`, `--tablet-big`, `--laptop`, `--desktop`)
- **Alignment:** `--left`, `--center`, `--right`
- **Padding:** `--padding` adds `padding-inline` equal to the gap
- **Gap:** `--gap-{size}` (both), `--colgap-{size}`, `--rowgap-{size}`, with `{size}` from the [spacing scale](spacing.md#the-scale). Responsive: append `-{breakpoint}-up`.

```html
<div class="pkt-grid pkt-grid--gap-size-8">...</div>
<!-- No gap on mobile, 32px from tablet -->
<div class="pkt-grid pkt-grid--gap-size-0 pkt-grid--gap-size-32-tablet-up">...</div>
```

## Cell: `.pkt-cell`

Span classes only work on an element that also has `.pkt-cell` (`pkt-cell pkt-cell--span6`, never `pkt-cell--span6` alone).

- **Span:** `--span{n}`, n from 1 to 12. A cell spans 1 column by default, so give mobile an explicit `--span12` when cells should stack.
- **Responsive span:** `--span{n}-{breakpoint}-up`
- **Horizontal alignment:** `--left`, `--center`, `--right`
- **Vertical alignment:** `--top`, `--center-vertical`, `--bottom`

```html
<!-- Full width on mobile, half from tablet, a third from laptop -->
<div class="pkt-grid">
  <div class="pkt-cell pkt-cell--span12 pkt-cell--span6-tablet-up pkt-cell--span4-laptop-up">…</div>
  <div class="pkt-cell pkt-cell--span12 pkt-cell--span6-tablet-up pkt-cell--span4-laptop-up">…</div>
  <div class="pkt-cell pkt-cell--span12 pkt-cell--span6-tablet-up pkt-cell--span4-laptop-up">…</div>
</div>
```

A wrapper between grid and cells breaks the layout unless it has `.pkt-contents` (see [Helper Classes](helper-classes.md#display-contents)).
