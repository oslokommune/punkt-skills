# Upgrading

Breaking changes and deprecated names, per major version. Read this when code uses a prop, skin or event that the component files don't list.

## From Punkt 19 to 20

Run the migration tool from the project root. It reads the current version from `package.json` (a project on 18 is migrated through 19 in the same run), refuses to write with uncommitted changes unless you pass `--force`, and flags what it can't rewrite safely.

```sh
npx @oslokommune/punkt-migrate@20 . --dry-run
npx @oslokommune/punkt-migrate@20 .
```

The tool doesn't touch CDN links or your Content Security Policy. Change the major version in CDN URLs yourself, and add `https://cdn.ikoner.oslo.kommune.no/` to `connect-src` ([csp.md](csp.md)).

### New default skins

| Component  | Default before | Default now |
| ---------- | -------------- | ----------- |
| Card       | `outlined`     | `gray`      |
| Messagebox | `beige`        | `gray`      |
| Tag        | `blue`         | `gray`      |

The tool adds the old value where `skin` is missing, so nothing changes visually. Remove it to get the new look. In plain HTML it adds `pkt-messagebox--beige` and `pkt-tag--blue`.

### Removed

| Component | Removed                                                                       | Instead                                                                 |
| --------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| Card      | `padding`, `imageShape`, `borderOnHover`, `restrictImageHeight`               | Nothing: padding follows the skin, images are rectangular with a fixed height, clickable cards show hover with blue text and an underlined heading |
| Card      | `skin="outlined-beige"`                                                       | `skin="outlined"`                                                       |
| Link      | `external` and its icon                                                       | `rel="noopener noreferrer"`, and say in the link text where it leads    |
| Link card | `external` and its icon                                                       | Say in the text where the link leads                                    |
| Link card | `skin="beige-outline"`, `skin="no-padding"`                                   | `outlined`; the default (transparent) has no padding                    |
| All       | The spelling `grey` (Tag and Link card `skin`, tab item `tagSkin`, Combobox `tagSkinColor`, `pkt-section--grey`) | `gray`; Link card `grey-outline` becomes `outlined` |
| Icons     | `search-icon-round-*` and `search-icon-square-*`                              | Another icon from [icon.md](icon.md)                                    |

Icons now come from `https://cdn.ikoner.oslo.kommune.no/icons/` instead of the Punkt CDN. A `path` or `window.pktIconPath` pointing at the Punkt CDN still works.

Plain-HTML Card markup needs `<div class="pkt-card__container">` around the image and `.pkt-card__wrapper`, and a clickable card needs `pkt-card--clickable` on `<article>` plus `<pkt-icon class="pkt-card__link-icon" name="arrow-link">` right after `</a>` in the heading. The tool flags these.

## Deprecated, still working in Punkt 20

These still work but will be removed in a later major. The migration tool replaces them.

| Old                                                                 | New                                          |
| ------------------------------------------------------------------- | -------------------------------------------- |
| `requiredText`, `optionalText`, `helptextDropdownButton`            | `strings={{ forms: { … } }}` ([strings.md](strings.md)) |
| `placeholder` on Search Input, `searchPlaceholder` on Header        | `strings`                                    |
| `ariaLabel` on Back link, the text props on Calendar                | `strings`                                    |
| `compact` on Alert                                                  | `size="small"`                               |
| Elements `on-close` event on Alert, Messagebox and Tag              | `close`                                      |
| `skin="zebra-blue"` / `pkt-table--zebra-blue` on Table              | `skin="zebra"` / `pkt-table--zebra`          |
| `skin="normal"` and `"gray-outline"` on Link card                   | `"transparent"` and `"outlined"`             |
| `columnOne`, `columnTwo` on React Footer                            | `columns={[…]}`                              |
| `personvernOgInfoLink`, `tilgjengelighetLink`, `socialLinks` on React Footer | Nothing: the global footer supplies them. A link other than the old default is shown in the grey band |
| `userOptions`, `userMenuFooter` on Header                           | `userMenu`                                   |
| `autocomplete` on React Textarea and Textinput, `readonly` on React Textinput | `autoComplete`, `readOnly`          |
| Loader attributes `isloading`, `loadinganimationpath`               | `is-loading`, `loading-animation-path`       |
