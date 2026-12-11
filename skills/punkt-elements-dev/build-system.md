# Build System

The Elements library build (`vite.config.ts`), the dev app and the lint setup. The root commands are in [checklists.md](checklists.md#before-you-finish).

## Library build

- **Entries:** `vite.config.ts` reads `src/components/` and creates one entry per directory, plus `index`. A new component needs no registration, but every directory there needs an `index.ts` or the build fails.
- **Output:** `dist/pkt-{name}.js` (ES) and `dist/pkt-{name}.cjs`, plus one `.d.ts` per source file from `vite-plugin-dts`. Tests, `src/tests/` and `src/docs/` are excluded, so their types are never published.
- **Steps:** `npm run build` is `tsc && vite build && node scripts/bundle-shared-types.js`. The last step bundles `shared-types` and `shared-utils` into `dist/` and rewrites the import paths in the `.d.ts` files.
- **Browser target:** `build.target` lowers Safari and iOS to 15, because older Safari can't parse class static blocks. Keep it when you upgrade Vite. `npm run check-browser-support` (after a build) fails on syntax or APIs newer than Safari 15, and the PR workflow runs it.
- **Dependencies:** everything is bundled, `lit` included, so the built JS imports no packages and the CDN can serve `dist/` as is. `lit` stays in `dependencies` because the published `.d.ts` files import its types (`PktElement extends LitElement`). Packages used only by the dev app or tooling (`@lit-labs/router`, `urlpattern-polyfill`, `@types/node`) belong in `devDependencies`.

## Dev app

- `npm run dev-elements` from the root starts the dev server, which reloads the page when a component changes. `vite.config-app.ts` builds the dev app from `src/docs/` and `index.html` into `dist-app/`.
- Don't add `vite-plugin-web-components-hmr`. Its `lit` preset only registers classes that extend `LitElement` directly, which here is `PktShadowElement`. Every element then wraps the base prototype in one more `Proxy`, rendering slows down with every element, and the button demo never loads.
- The `pkt` alias points at the CSS package's source (`../css/src`), so the dev app (`@use 'pkt/scss/pkt'`) works without building `punkt-css`. Elements doesn't depend on `punkt-css` in `package.json`. Keep it that way: `punkt-css` depends on Elements for `pkt-icon.js` in its dev pages.

## Lint

`eslint.config.js` uses `eslint-plugin-lit` (recommended), `typescript-eslint` and `eslint-config-prettier`. `npm run lint-elements` runs it, and so does the PR workflow.

- `src/docs/**` is ignored.
- `no-console` is an error but allows `console.warn`, which the guarded registration uses. Test files and `test-framework.ts` turn it off.
- `@typescript-eslint/no-explicit-any` warns. `ban-ts-comment` and `no-empty-function` are off.
- `settings.lit.elementBaseClasses` tells the Lit plugin which classes are elements. Add any new base class there.
- Keep the glob in the `lint` script quoted (`eslint 'src/**/*.ts'`). Unquoted, `sh` expands `**` like `*` and most files are skipped.
- Don't run Prettier on `packages/elements`. It reformats the Lit templates far beyond your edit.
