# Naming Conventions

Names for files, classes, Sass members and custom properties, and the rule that styles target classes, never custom elements.

## Contents

- Files
- Classes
- Select by class, never by custom element
- The custom element is a thin wrapper
- Form components: two boxes
- Sass names
- Custom properties

## Files

Partials are `_kebab-case.scss` (`_checkbox-radio.scss`); entry points have no underscore (`pkt-base.scss`); every folder has an `_index.scss`.

## Classes

BEM with the `pkt-` prefix: block `.pkt-card`, element `.pkt-card__heading`, modifier `.pkt-btn--secondary`, state `.pkt-btn--hover`, utility `.pkt-sr-only`. Modifier values match the prop values in the component spec.

## Select by class, never by custom element

Style `.pkt-timepicker`, never `pkt-timepicker`, and use a modifier class instead of an attribute like `[fullwidth]`. Only Elements renders custom elements and their attributes; React renders plain elements with classes, so such a selector silently does nothing there.

The one exception is `display` on the host: custom elements are inline by default, and React has no host to fix. It may use an attribute when the value must be right before JavaScript runs (`pkt-input-wrapper[inline] { display: inline-block }` in `components/_inputwrapper.scss`), but only for `display`.

A host box can also get in the way. A sticky box can't leave its parent, so a sticky `<header>` inside `<pkt-header>` and `<pkt-header-service>` (each exactly as tall as the header) never moved. Those hosts get `display: contents` when they hold a `--sticky` header (`:has()` in `components/_header*.scss`), and the `<header>` sticks inside the page as it does in React.

`pkt-accordion[skin='…']` in `components/_accordion.scss` predates the rule. Don't copy it.

## The custom element is a thin wrapper

`<pkt-progressbar>` wraps the real root; the markup inside the host is identical to what React renders:

```html
<!-- Elements -->
<pkt-progressbar><div class="pkt-progressbar" role="progressbar"></div></pkt-progressbar>
<!-- React -->
<div class="pkt-progressbar" role="progressbar"></div>
```

- The host gets `display` and nothing else. Every other rule targets the inner root class.
- No classes, `role` or `aria-*` on the host: a class there is invisible to React, and a duplicated `role` or `id` is an accessibility defect.
- A component whose host should be a block **must** declare `display`, or it sits inline in the flow.

`npm run test-conformance` enforces the identical inside.

## Form components: two boxes

Form components put the component class on an outer box, with the input wrapper inside it:

```
.pkt-textinput / .pkt-datepicker / .pkt-combobox-component …
  └─ .pkt-inputwrapper
       └─ .pkt-inputwrapper__fieldset
```

In Elements the class goes on the **host** (`this.classList.add('pkt-textinput')`); in React on an outer `div`. The conformance harness compares a host with classes as a `div`. `pkt-input-wrapper` is itself the `.pkt-inputwrapper` box.

With `hasFieldset` or `layout="horizontal"`, the options sit in `.pkt-inputwrapper__options` (`--horizontal` for a wrapping row). It owns the gap between options through `--pkt-inputwrapper-options-gap`, set per `.pkt-inputwrapper--{size}` so the nearest wrapper wins.

Width belongs on the outer component box, never on `.pkt-inputwrapper`: the outer box is the flex or grid item, and a percentage width further in doesn't count for shrink-to-fit sizing, so the field collapses. Key such rules on the component class (`.pkt-textarea:has(textarea…)`).

## Sass names

| Kind | Pattern | Example |
|---|---|---|
| Public variable | `$kebab-case` | `$breakpoints`, `$spacing` |
| Private variable | `$-kebab-case` | `$-skins` in `_button.scss` |
| Map keys | quoted strings | `'size-16'`, `'pkt-txt-18-medium'` |
| Public mixin, function | `kebab-case` | `bp`, `get-text`, `color-token` |
| Private mixin | `-kebab-case` | `-print-skin-as-css-vars`, `-size` |

## Custom properties

- Colour tokens: `--pkt-color-{token}` (`--pkt-color-text-body-default`), generated from the colour maps. Add a token to the map, not as a hand-written property.
- Component-scoped properties: `--pkt-{block}-{property}` (`--pkt-tag-bg`, `--pkt-select-chevron-size`, `--pkt-link-icon-size`, `--pkt-inputwrapper-options-gap`).
