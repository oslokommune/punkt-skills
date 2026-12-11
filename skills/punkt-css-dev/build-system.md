# Build System

How `packages/css` is built, what ends up in `dist/`, and the commands.

## Build

`npm run build` in `packages/css` runs two scripts:

1. **`scripts/build.js`** (Dart Sass, no bundler) empties `dist/`, copies `src/scss` and `src/scripts` into it, then compiles every top-level `.scss` entry and every partial in `components/` and `elements/` to a `.css` and a `.min.css`. Any new entry file at the top of `src/scss` therefore ships as its own stylesheet, and on the CDN.
2. **`scripts/build-html.mjs`** copies the Astro recipe components to `dist/astro` (with the `shared-types`, `shared-strings` and `shared-utils` files they import) and renders their examples to `dist/html`. See [Astro Dev Pages](astro-dev-pages.md).

## Output

```
dist/
├── css/
│   ├── pkt.css, pkt.min.css, pkt.layer…   # every entry point, regular and .min
│   ├── components/{name}.css, .min.css     # one per component partial
│   └── elements/{name}.css, .min.css       # one per element partial
├── scss/      # source SCSS, for consumers' @use
├── scripts/
├── astro/     # recipe components
└── html/      # rendered examples and index.json
```

## Commands

From the repo root:

| Command | Does |
|---|---|
| `npm run build-css` | Builds the package. Nx-cached: `npm run build-css -- --skip-nx-cache` forces a real build |
| `npm run watch-css` | Rebuilds on change |
| `npm run dev-css` | Astro dev site with the dev pages |
| `npm run build-css-app` | Builds the dev site |
| `npm run test-conformance` | Compares React, Elements and Astro markup |

React's dev server aliases `pkt` to `@oslokommune/punkt-css/dist`, so it shows SCSS changes only after a build.

Formatting is Prettier with `packages/css/.prettierrc` (120 columns, single quotes, no semicolons). There is no stylelint: Sass compile errors are the lint.
