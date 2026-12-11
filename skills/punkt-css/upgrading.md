# Upgrading

CSS changes between Punkt majors, and tokens and classes that still work but are deprecated.

## Migration tool

From the project root:

```sh
npx @oslokommune/punkt-migrate@20 . --dry-run
```

It takes one path and scans everything under it, skipping `node_modules` and build output. A project on 18 is migrated through 19 in the same run. Drop `--dry-run` to write the changes.

Full guides: https://punkt.oslo.kommune.no/latest/grunnleggende/for-utviklere/migrering-punkt-19/ and https://punkt.oslo.kommune.no/latest/grunnleggende/for-utviklere/migrering-punkt-20/

## Punkt 20

- Icons load from `https://cdn.ikoner.oslo.kommune.no/icons/`, not punkt-cdn. Add the origin to the CSP's `connect-src` (see [CSP](getting-started.md#content-security-policy-csp)).
- `grey` is now `gray` everywhere: `pkt-section--grey` is `pkt-section--gray`.
- `pkt-link--external` is removed.
- Card: hand-written HTML needs `.pkt-card__container` around image and text, and `pkt-card--clickable` on clickable cards. The classes for card padding, image shape, border on hover and restricted image height are removed.

## Punkt 19

**Breakpoints.** `phablet` (36rem) and `desktop` (100rem) are removed; `tablet`, `tablet-big` and `laptop` keep their values.

- `bp('phablet')`, `bp('phablet-up')` and `bp('desktop-up')` stop the build with a Sass `@error`. Round up to `tablet`, pass the old value to `bp-up()` (`@include bp-up(36rem)`), or add the breakpoint back ([Adding your own breakpoints](breakpoints.md#adding-your-own-breakpoints)).
- Classes ending in `-desktop-up` have no replacement. `--mobile-up` classes are gone: they duplicated the unsuffixed class.
- The container and grid width modifiers `--phablet` and `--desktop` were kept.

**Spacing tokens.** These were removed. `map.get` on one returns `null`, and Sass silently drops the declaration.

| Token      | Pixels | Replace with |
| ---------- | ------ | ------------ |
| `size-5`   | 5px    | `size-6`     |
| `size-15`  | 15px   | `size-16`    |
| `size-30`  | 30px   | `size-32`    |
| `size-50`  | 50px   | `size-48`    |
| `size-52`  | 52px   | `size-56`    |
| `size-60`  | 60px   | `size-64`    |
| `size-75`  | 75px   | `size-72`    |
| `size-100` | 100px  | `size-104`   |

To keep one, add it back ([Adding your own values](spacing.md#adding-your-own-values)).

**Gap classes.** The standalone `gap-size-*` classes are removed with no replacement: use `pkt-grid--gap-size-*` or set `gap` in your own CSS.

## Deprecated but still working

Don't use these in new code; replace them when you touch the code.

**`grays-gray-*` tokens.** Replaced by the neutral scale. Map by value, not by number:

| Deprecated        | Use instead           |
| ----------------- | --------------------- |
| `grays-gray-100`  | `brand-neutrals-200`  |
| `grays-gray-200`  | `brand-neutrals-300`  |
| `grays-gray-300`  | `brand-neutrals-400`  |
| `grays-gray-400`  | `brand-neutrals-500`  |
| `grays-gray-500`  | `brand-neutrals-600`  |
| `grays-gray-600`  | `brand-neutrals-700`  |
| `grays-gray-700`  | `brand-neutrals-800`  |
| `grays-gray-800`  | `brand-neutrals-900`  |
| `grays-gray-900`  | none (#1a1a1a has no neutral equivalent) |
| `grays-gray-1000` | `brand-neutrals-1000` |

**`.bg-{name}` and `.txt-{name}` classes** (such as `.bg-color-blue`). Use `.pkt-color-bg-{token}` and `.pkt-color-txt-{token}` with a semantic token.

**Breakpoint ranges** `bp('mobile-to-phablet')`, `bp('phablet-to-tablet-big')` and `bp('tablet-big-to-laptop')` warn at build time and will be removed. Write the media query directly.

## Removed earlier

`.pkt-display-contents` (removed in Punkt 17): use `.pkt-contents`.
