# Astro Dev Pages

The Astro recipe components that render Punkt's markup without React or Elements, and the dev pages that show them.

## Contents

- Recipe components
- Dev pages
- Layouts

## Recipe components

`src/components/pkt/*.astro` render the same markup as the React and Elements components. They are the third implementation in `packages/conformance` (React, Elements and Astro must produce identical DOM), `punkt-css` publishes them in `dist/astro`, and `scripts/build-html.mjs` renders their examples to `dist/html`. A component gets `dist/html` examples when its spec has `isHTML: true` and the docs have a preview file in `apps/docs-astro/src/components/Preview/previewJson/`.

Rules:

- **Props mirror the React props:** same camelCase names, same defaults from the `*_DEFAULTS` constant in `shared-types`. The conformance tests pass the same props to all three.
- **`Props` extends the shared base type** that React and Elements extend (`interface Props extends IPktTagBase`). Leave out what HTML can't do with `Omit` (`Omit<IPktLoaderBase, 'delay'>`), so the gap shows in the type. Astro-only props (`text`, `closed`, `id`) go in the interface, typed from `shared-types` or `astro/types` (`HTMLAttributes<'span'>['role']`), never as hand-written unions.
- **Texts come from `shared-strings`** through the `strings` prop, never hard-coded and never as separate text props: `const s = resolveStrings(['forms'], Astro.props.strings)`. Components that wrap Inputwrapper pass `strings` on to it.
- **Icons are `<PktIcon>`** (`src/components/PktIcon.astro`), which renders an empty `<pkt-icon>` that the `pkt-icon` element script fills in. The tests fail if a component renders an icon any other way.
- **Generate an id when none is given:** `id = crypto.randomUUID()`, like React's `useGeneratedId`.
- **Parent-to-child state** (groups, accordion) goes through `AsyncLocalStorage` around `Astro.slots.render('default')`; see `check-group.ts` and `accordion-context.ts`.
- **Imports from `shared-types`, `shared-strings` and `shared-utils` are allowed.** The build copies them into `dist/astro/lib` and rewrites the imports; `shared-utils` files are found by following the imports, so a new util needs no build change.
- **Client scripts are not part of the recipe.** The tests and `dist/html` strip them.
- Type-check with the Astro VS Code extension (`astro-build.astro-vscode`), which flags wrong props in components and pages.

## Dev pages

`src/pages/{name}.astro`, served by `npm run dev-css`. Render the recipe component rather than hand-written HTML. A real page, `src/pages/backlink.astro`:

```astro
---
import Layout from '../layouts/Layout.astro'
import Backlink from '../components/pkt/Backlink.astro'
---

<Layout title="Punkt CSS - Backlink">
  <main class="page-main pkt-container pkt-container--laptop">
    <h1>Backlink</h1>
    <p>Rendret fra <code>src/components/pkt/Backlink.astro</code>.</p>

    <section class="component">
      <h2>Standard</h2>
      <Backlink />
    </section>

    <section class="component">
      <h2>Egen tekst og lenke</h2>
      <Backlink href="#" text="Start-/transport-/landingsside" />
    </section>
  </main>
</Layout>
```

- One `.component` section per variant group, with an `<h2>`. Larger pages loop over arrays of skins, sizes and states (see `src/pages/button.astro`).
- `.component__block-example` lays examples out in a wrapping row; `.component__example` stacks them in a column. Both are defined in `src/main.scss`.
- Show default, every skin, every size, every forced state (`--hover`, `--focus`, `--active`) and combined modifiers. Check the page with the dark mode toggle.
- Add the page to the `<select id="dev-header__select">` in `src/layouts/Layout.astro` by hand.

## Layouts

- **`Layout.astro`**: the dev shell. Loads `../main.scss` (all of `pkt.scss` plus the dev page classes), the `pkt-icon` element script, a dev header with the page select and a dark mode toggle, and a table of contents built from the page's `<h2>` and `<h3>`.
- **`FocusLayout.astro`**: a bare page with `pkt-docs.scss` and no header, for isolated views. Takes a `title` prop.
