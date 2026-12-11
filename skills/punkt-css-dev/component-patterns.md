# Component Patterns

The shape of a component partial, how skins work, and the spacing rules every component follows.

## Contents

- Partial template
- Skins
- Spacing around components
- Surviving a consumer's CSS reset
- A root that falls back to another component's markup
- Motion

## Partial template

```scss
/*
 * Component
 */

@use 'sass:map';
@use '../abstracts/variables';
@use '../abstracts/functions';
@use '../abstracts/mixins/typography';
@use '../abstracts/mixins/container-queries' as *;

// Only if a custom element exists. display and nothing else
pkt-component {
  display: block;
}

.pkt-component {
  color: functions.color-token('text-body-default');
  background-color: var(--pkt-component-bg, #{functions.color-token('surface-subtle-default')});
  padding: map.get(variables.$spacing, 'size-16');

  &__title {
    @include typography.get-text('pkt-txt-18-medium');
    margin: 0 0 map.get(variables.$spacing, 'size-8');
  }

  &--compact {
    padding: map.get(variables.$spacing, 'size-8');
  }
}
```

- Spacing values are inline `map.get(variables.$spacing, 'size-…')`; caching them in private variables is rare in the source.
- State rules follow [States](states.md); dark overrides, if any, follow [Dark Mode](dark-mode.md); responsive rules follow [Breakpoints & Responsive](breakpoints.md).

## Skins

The root reads component-scoped custom properties with a default; each skin only sets the properties. From `components/_tag.scss`:

```scss
.pkt-tag {
  background: var(--pkt-tag-bg, #{functions.color-token('tag-background-normal')});
  color: var(--pkt-tag-fg, #{functions.color-token('tag-text-normal')});

  @each $-name, $-token in $-skin-backgrounds {
    &.pkt-tag--#{$-name} {
      --pkt-tag-bg: #{functions.color-token($-token)};
    }
  }
}
```

States then read the same properties (`--pkt-tag-bg-states`), so one skin modifier restyles every state.

## Spacing around components

Components have no spacing around themselves: Punkt can't know where a component is placed, so the consumer sets the space between components. The outer edge is the border box: no margin on the root, and no child margin that collapses out through it. `.pkt-hr` is the exception; its `size-8` block margin is part of the design.

Consumers must be able to set margins on the root. Utilities (`mt-size-*`) win with `!important`; a consumer's own class wins only if it loads after Punkt, so never give a root margin more specificity than one class. To zero a browser default on the root, use `:where(.pkt-x) { margin: 0 }`, which beats the browser and loses to any consumer rule (as `.pkt-input`, `.pkt-tag`, `.pkt-stepper` and `.pkt-listbox` do).

## Surviving a consumer's CSS reset

Many consumers load a reset (minireset, Tailwind preflight) that zeroes margin and padding on `p`, `ul`, `ol`, `hr`, `th` and more. Any spacing Punkt gets from browser defaults disappears under it.

Set margin and padding explicitly on every element Punkt renders or styles, `0` included where the design has none (`.pkt-breadcrumbs__list` sets `margin: 0; padding: 0`). If you style content elements, style them fully: `.pkt-messagebox__text` sets both block margins on its `p` and `ul`. Content Punkt doesn't style at all, such as paragraphs in accordion content, belongs to the consumer and their reset.

To check, inject a reset into `@layer reset` (lowest priority, so it only reaches properties Punkt leaves unset) and compare computed styles with and without it.

## A root that falls back to another component's markup

When a component renders another component's markup in some state, keep its own root class so consumer rules still apply, and exclude the fallback from its root rules with `:where(:not(...))`. Breadcrumbs with one item renders `nav.pkt-breadcrumbs.pkt-back-link`, and its root rules sit under `.pkt-breadcrumbs:where(:not(.pkt-back-link))`. A plain `:not()` would raise the rule to two classes and beat consumer rules.

## Motion

Normalise already cuts animation and transition durations under `prefers-reduced-motion: reduce`. A component whose motion matters beyond duration (movement, scroll effects) turns it off in its own `@media (prefers-reduced-motion: reduce)` block, as accordion, card and fileupload do.
