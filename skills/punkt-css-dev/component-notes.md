# Component Notes

Internals of specific components that are easy to break. Read the section for the component you are changing.

## Contents

- Link
- Checkbox and radio
- Button height
- Select chevron
- Card and pagination: container width

## Link

`base/_link.scss` holds the whole `.pkt-link` component: `a`, `.pkt-link-button`, their states, `.pkt-link__icon`, `--icon-left`/`--icon-right` and the dark mode icon filters.

- `button.pkt-link` shares the `a` rules through `button:where(.pkt-link:not(.pkt-btn))`, which keeps the specificity of `a`, and resets the button's font. `.pkt-btn` and `.pkt-link-button` are left out because Helptext and the header put `pkt-link` on their own buttons.
- Normalise's `[type='button']:-moz-focusring` outline (0,2,0) beats the shared focus rule, so the button turns it off in its own rule.
- In `--icon-left`/`--icon-right` the icon sits on the first text line, offset by `(1lh - var(--pkt-link-icon-size)) / 2`. A component that resizes `.pkt-link__icon` must set `--pkt-link-icon-size` to the same size, as breadcrumbs and `.pkt-icon--inherit` do, or the icon drifts off the line. The offset counts from the top of the link, so a `p` inside it (MDX wraps link text on its own line in one) gets `margin-block: 0` through `:where(p)`.
- The visited colour excludes `.pkt-linkcard`, `.pkt-btn` and `.pkt-tabs__link` by name (see [States](states.md#avoid-naming-other-components-in-not)).

## Checkbox and radio

`elements/_checkbox-radio.scss`.

**Click area.** `.pkt-input-check__input` is a flex row of `input` and `label`, and only the label is clickable. The label reaches back over the control's column with a negative `margin-inline-start` and matching `padding-inline-start`, sized by `--pkt-input-check-control-size`, so clicks below a short control still hit it. The control keeps `position: relative; z-index: 1` so its own hover and focus still work. Don't use an absolutely positioned overlay instead: it blocks text selection in the label and helptext.

**Sizes** are custom properties, so the nearest ancestor wins: `.pkt-input-check--{medium,small,xsmall}` on the control or `.pkt-inputwrapper--{medium,small,xsmall}` on a group's wrapper. Each `var()` falls back to the medium value. The label and helptext use `get-text-style` and take `font-size` and `line-height` from the properties.

The private `-size` mixin takes the **tile height** as a spacing token (`size-56`/`size-48`/`size-40`) and derives `--pkt-input-check-tile-padding-block` as `(height − 24px) / 2`. Pass heights, not paddings: the design specifies heights. The control's vertical margin evens out the box sizes (checkbox 24px, radio 20px plus a 2px ring drawn outside the box, switch 26px), so all three tiles have the same height. Measure the radio by its ring, not its box.

**Vertical alignment.** The label's first line is centred on the control: `--pkt-input-check-control-height` is 24px (radio 20px, switch 26px via `:has`), and whichever of label and control is shorter gets half the difference as top offset. Wrapped labels and helptext still read from the top.

**Width.** Only the tile grows the label (`flex-grow: 1` in a fixed 22.5rem tile). Non-tile checkboxes and radios deliberately have no width rule: consumers lay options out horizontally and rely on the box being as wide as its content.

## Button height

Buttons grow with their content. Each size sets `min-height` to the design height (36/42/48/64px), and the private `-padding()` function in `elements/_button.scss` derives `padding-block` from height, line height and border, so one line fills the design height exactly. `.pkt-btn` sets `height: max-content`, so flex and grid parents don't stretch it.

A component that gives a button its own `height` must also set `min-height: 0`. To change a button's text size, use `get-text-style`, not `get-text`: a larger line height makes the button taller.

## Select chevron

`<select>` has no pseudo-elements, so its chevron in `elements/_input.scss` is two `linear-gradient` stroke layers in `currentColor`. Never set a single `background-position` or `background-size` on a select. Change `--pkt-select-chevron-size`, `--pkt-select-chevron-offset` or `--pkt-select-chevron-shift` (the hover nudge) instead; `--pkt-select-chevron-color` defaults to `currentColor`.

## Card and pagination: container width

Both are query containers, which brings two traps:

- A container can't query itself. Put `container-type` on an inner element and style that element's children (Card: `.pkt-card__container`).
- A container's width can't come from its content, so in a shrink-to-fit parent it collapses to its `min-width`. Card gives itself a preferred width with a zero-height `::before` outside the container, `display: grid; grid-template-columns: minmax(0, 25rem)`: that adds to the max-content width but not the min-content width, so it never overflows. Pair it with `min-width: min(14rem, 100%)`. Pagination does the same with `--pkt-pagination-preferred-width` (40rem). Don't use `contain-intrinsic-inline-size`: it sets the min-content width too, so flex items overflow on phones.
