# Upgrading

Removals and deprecations that still show in the source. The consumer-facing migration notes are in [punkt-css: Upgrading](../punkt-css/upgrading.md).

## Punkt 19

- **Breakpoints `phablet` and `desktop` were removed** from `$breakpoints`. `bp()` lists the old names in `$-removed-in-19` and stops with an `@error` that points to `bp-up()`. Use `bp-up()` with a literal value when a component needs a threshold outside the map. The container and grid width modifiers `--phablet` and `--desktop` were kept: they are widths, not breakpoints.
- **`--mobile-up` classes were removed.** Generator loops skip the `0` tier (see [Generating responsive classes](breakpoints.md#generating-responsive-classes)).
- **Spacing tokens `size-5`, `size-15`, `size-30`, `size-50`, `size-52`, `size-60`, `size-75` and `size-100` were removed**, as were the standalone `gap-size-*` classes. `map.get` on a removed key returns `null` and silently drops the declaration.

## Deprecated, still in the source

- **Breakpoint ranges** `mobile-to-phablet`, `phablet-to-tablet-big` and `tablet-big-to-laptop` still work but `@warn`. They are listed in `$-removed-in-later-version` in `abstracts/mixins/_breakpoints.scss`. Don't use them in new code.
- **`grays-gray-*`** in `$pkt-colors` and the **`$colors`** map behind `.bg-*`/`.txt-*`: kept for consumers, never used in new styles.
- **Spacing half-steps** `size-10` and `size-20`: kept because teams use them, not for new component styles.
