# Abstracts

Variables, mixins, functions and placeholders in `src/scss/abstracts/`. They emit no CSS.

## Contents

- Imports
- Variables
- Mixins
- Functions
- Placeholders and `@extend`

## Imports

The standard block in a component or element partial:

```scss
@use 'sass:map';
@use '../abstracts/variables';
@use '../abstracts/functions';
@use '../abstracts/mixins/typography';
@use '../abstracts/mixins/breakpoints' as *;
@use '../abstracts/mixins/container-queries' as *;
```

Use namespaces (`variables.$spacing`, `typography.get-text()`, `functions.color-token()`); only the breakpoint and container-query mixins are imported `as *`. Some older files use `@use '../abstracts/' as *`; don't copy that.

## Variables

Read the maps in the source rather than a copy; the consumer-facing values are listed in [punkt-css](../punkt-css/SKILL.md).

| File in `abstracts/variables/` | Holds |
|---|---|
| `_breakpoints.scss` | `$breakpoints` (`mobile` is `0`) |
| `_spacing.scss` | `$spacing`, the `size-*` scale plus the half-steps `size-10` and `size-20` (not for new code) |
| `_colors.scss` | `$pkt-colors` (brand), `$pkt-semantic-color-modes` (source of semantic tokens), the derived `$pkt-semantic-colors` and `$pkt-semantic-colors-dark`, and the deprecated `$colors`. See [Colors & Theming](colors-and-theming.md) |
| `_typography.scss` | `$font-path`, `$font-family`, `$font-size`, `$font-weight`, `$line-height`, `$letter-spacing`, and `$pkt-styles`, the text styles behind `pkt-txt-*` |
| `_index.scss` | `$content-max-width`, `$icon-path`, `$border-width`, `$border-radius`, `$box-shadow` |

`map.get` on a missing key returns `null` and Sass drops the declaration without an error. A spacing or colour that seems to have no effect is usually a wrong key.

## Mixins

**Breakpoints and container queries** (`mixins/_breakpoints.scss`, `mixins/_container-queries.scss`): `bp($name)`, `bp-up($value)` and `cq($container, $min-width)`. When to use which is in [Breakpoints & Responsive](breakpoints.md).

**Typography** (`mixins/_typography.scss`), all taking a `$pkt-styles` key such as `'pkt-txt-18-medium'`:

| Mixin | Sets |
|---|---|
| `get-text` | font size, weight, letter spacing, line height |
| `get-text-style` | the same without line height (when the line height comes from elsewhere) |
| `get-text-size` | the same without weight (to change size at a breakpoint and keep the weight). Public API: consumers use it |
| `truncate-text` | `overflow: hidden; text-overflow: ellipsis; white-space: nowrap` |

`h1` to `h6` are reset to 1rem and regular weight in `base/_defaults.scss`, so components style headings with these mixins.

**Spacing utilities** (`mixins/_spacing.scss`): `spacing-utilities($suffix)` generates the margin and padding classes from `$spacing`; `base/_spacing.scss` calls it plain, `base/_spacing-responsive.scss` once per breakpoint.

## Functions

`abstracts/functions/_index.scss`:

| Function | Use |
|---|---|
| `color-token($name)` | The way to use a colour. Returns `var(--pkt-color-$name, <light value>)` and stops the build on an unknown name |
| `map-deep-get($map, $keys...)` | Nested map lookup |
| `str-replace($string, $search, $replace)`, `escape-svg($string)` | SVG data URIs |

## Placeholders and `@extend`

`%sr-only` (`abstracts/placeholders/_index.scss`) hides content visually; `.pkt-sr-only` and the icon-only button text extend it.

Extend placeholders, never classes. `@extend` appends the extending selector to every rule the extended selector appears in, so extending a busy class like `.pkt-input` bloats every one of its rules. To share field styling, put the class in the markup; to share declarations, write a mixin.
