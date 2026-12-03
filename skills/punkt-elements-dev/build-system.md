# Build System

## Build tool

**Vite** with `vite-plugin-dts` for TypeScript declarations. The dev server reloads the page when a component changes.

Don't add `vite-plugin-web-components-hmr`. Its `lit` preset only registers classes that extend `LitElement` directly, and here that is the shared base class `PktShadowElement`. Every new element then wraps the base prototype in one more `Proxy`, so rendering slows down with every element on the page and the button demo never loads.

## Library build (`vite.config.ts`)

Builds the component library for npm distribution:

- **Format:** ES modules (`.js`) + CommonJS (`.cjs`)
- **Entries:** Separate entry for each component + a combined `index` entry
- **Naming:** `pkt-{name}.js` / `pkt-{name}.cjs`
- **Types:** one `.d.ts` per source file via `vite-plugin-dts`. Tests (`*.test.ts`, `src/tests/`) and the dev app (`src/docs/`) are excluded, so their types are not published.
- **Browser target:** `build.target` is Vite's default except Safari and iOS, which are lowered to 15. Vite 8's default (Safari 16.4) let class static blocks through, and older Safari can't parse them, so no component loaded on older iPhones. Keep the target when upgrading Vite. `npm run check-browser-support` runs in the PR workflow and fails on syntax or APIs newer than Safari 15.
- **Dependencies:** everything is bundled, `lit` included. The built JS imports no packages, so the CDN can serve `dist/` as is. `lit` stays in `dependencies` anyway, because the published `.d.ts` files import its types (`PktElement extends LitElement`); without it, consumers' types break. Packages used only by the dev app or the tooling (`@lit-labs/router`, `urlpattern-polyfill`, `@types/node`) belong in `devDependencies`.

### Output structure

```
dist/
├── pkt-index.js              # Combined entry (all components)
├── pkt-button.js             # Individual component (ES)
├── pkt-button.cjs            # Individual component (CJS)
├── button.d.ts               # TypeScript declarations
├── pkt-select.js
├── pkt-select.cjs
├── select.d.ts
└── ...
```

### Path aliases

The Vite config maps the same aliases as `tsconfig.json`:

```typescript
resolve: {
  alias: {
    'shared-types': '../../shared-types/',
    'shared-utils': '../../shared-utils/',
    'shared-strings': '../../shared-strings/',
    '@': path.resolve(__dirname, 'src'),
    'pkt': path.resolve(__dirname, '../css/src'),
    'pktAssets': '@oslokommune/punkt-assets/dist',
    'componentSpecs': '../../component-specs/',
  }
}
```

`pkt` points at the CSS package's **source**, not its built `dist`, so the demo app (`src/index.scss`,
`@use 'pkt/scss/pkt'`) works without building `punkt-css` first. Elements does not depend on
`punkt-css` in `package.json`; keep it that way, since `punkt-css` depends on Elements for
`pkt-icon.js` in its dev pages.

## Dev app build (`vite.config-app.ts`)

Builds the documentation/demo app from `src/docs/` and `index.html`. Output goes to `dist-app/`.

## Commands

From `packages/elements/`:

```bash
npm run dev          # Vite dev server
npm run build        # tsc + vite build (library)
npm run build-app    # tsc + vite build (documentation app)
npm run preview      # Preview built documentation app
npm run type-check   # tsc --noEmit (type checking only)
npm run check-browser-support  # After build: fails on syntax or APIs that Safari 15 can't run
```

## Consumer usage

```javascript
// Import individual components (tree-shakable)
import '@oslokommune/punkt-elements/dist/pkt-button.js'
import '@oslokommune/punkt-elements/dist/pkt-select.js'

// Import all components
import '@oslokommune/punkt-elements'
```

## Adding a new component to the build

Nothing to do. `vite.config.ts` reads `src/components/` and creates one entry per directory, plus `index`:

```typescript
const components = fs
  .readdirSync(baseFolder)
  .filter((f) => fs.statSync(path.join(baseFolder, f)).isDirectory())

const entries = {
  index: baseFolder + 'index.ts',
  ...components.reduce((obj, name) => ({ ...obj, [name]: baseFolder + name }), {}),
}
```

Every directory in `src/components/` therefore needs an `index.ts`, or the build fails.
