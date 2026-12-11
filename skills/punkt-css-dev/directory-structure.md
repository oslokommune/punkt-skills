# Directory Structure

Where files live in `packages/css`, the entry points, the `_index.scss` order, and the rule against cross-folder `@use`.

## Contents

- Package layout
- Entry points
- Index files and the base order
- What lives where in `base/`
- No cross-folder `@use`

## Package layout

```
packages/css/
├── src/scss/
│   ├── abstracts/       # Variables, mixins, functions, placeholders. Emit no CSS
│   ├── normalise/       # Reset
│   ├── base/            # Fonts, colour tokens, typography, link, grid, utilities, a11y helpers
│   ├── elements/        # HTML-level controls: button, checkbox-radio, form, hr, image, input (also select), list, section, table
│   ├── components/      # Everything else: accordion, alert, card, header, modal, tabs…
│   └── pkt*.scss        # Entry points (no underscore)
├── src/components/pkt/  # Astro recipe components
├── src/pages/           # Astro dev pages
├── src/layouts/         # Layout.astro, FocusLayout.astro
├── src/html/            # Example generation for dist/html
├── src/main.scss        # Dev site styles (all of pkt plus dev page classes)
└── scripts/             # build.js, build-html.mjs
```

## Entry points

| File | Contents |
|---|---|
| `pkt.scss` | `@forward`s normalise, base, elements, components |
| `pkt.layer.scss` | `pkt` inside `@layer punkt` |
| `pkt-base.scss`, `pkt-elements.scss`, `pkt-components.scss`, `pkt-normalise.scss` | One group each |
| `pkt-tokens.scss` | `oslo-sans` and `colors-tokens` |
| `pkt-utilities.scss` | `colors-utilities`, `spacing`, `visibility`. Its colour classes need `pkt-tokens` |
| `pkt-grid.scss` | `containers`, `grid`, `grid-responsive`, `layouts` |
| `pkt-spacing-responsive.scss` | `spacing-responsive`. In neither `pkt` nor `pkt-base` |
| `pkt-spacing-responsive.layer.scss` | The same inside `@layer punkt` |
| `pkt-docs.scss` | Everything plus docs-only styles, for the docs site |

The `.layer` entries use `@include meta.load-css(…)` inside `@layer punkt`, because Sass doesn't allow `@use` inside `@layer`. Keep all of Punkt in that single layer: split across layers, Punkt's own files would compete with each other.

## Index files and the base order

Every folder has an `_index.scss` that `@forward`s its partials. Register new partials there; add components in alphabetical order.

`base/_index.scss` is ordered on purpose. Don't sort it:

```
tokens      oslo-sans, colors-tokens
reset       defaults
typography  typography, link
grid        containers, grid, grid-responsive, layouts
utilities   colors-utilities, spacing, visibility
a11y        accessibility
```

Utilities come last so they still beat component styles by source order once their `!important` is removed, which is planned. Sorted alphabetically, that would break silently.

## What lives where in `base/`

- `_link.scss` holds the whole `.pkt-link` component. It sits in `base/` so the `a` rules load before `elements/_button.scss`, and `<a class="pkt-btn">` still gets button styling. Details in [Component Notes](component-notes.md#link).
- `_spacing-responsive.scss` and `_grid-responsive.scss` hold the per-breakpoint utility variants, so each can be left out of an entry with one `@forward`. Spacing already is: `base/_index.scss` forwards only `grid-responsive`. Put new responsive utility loops in these files.
- `_defaults.scss` holds the element resets and `.pkt-contents` (`display: contents`). Components use `.pkt-contents` as a slot wrapper, so it must load whenever components do.
- `_colors.scss` forwards `_colors-tokens.scss` (the custom properties and dark and light scopes) and `_colors-utilities.scss` (the `.pkt-color-*` classes). New tokens go in the variables map (see [Colors & Theming](colors-and-theming.md)); new helper classes in `_colors-utilities.scss`.
- `$content-max-width` (in `abstracts/variables/_index.scss`) sets both `.pkt-container` and `.pkt-footer__inner`, so page content and footer line up. Change it there, never in one of them.

## No cross-folder `@use`

`@use '../abstracts/…'` is always fine: abstracts emit no CSS. `@use` of a partial that emits CSS from another folder copies that CSS into every bundle the importer belongs to. `pkt.css` hides the problem, because it loads each module once; the duplicate shows up only in the per-bundle files, such as `pkt-components.css`.

There are no cross-folder `@use`s in `components/` or `elements/`. If a component needs another folder's styles, put that component's class in the markup, or move the shared declarations into a mixin in `abstracts/`.
