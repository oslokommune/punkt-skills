# Dev Pages

The React package has a Vite and React Router dev app (`npm run dev-react` from the root) with one page per component in `src/routes/`. Model: `src/routes/alert.tsx`.

## Adding a page

1. Create `src/routes/{name}.tsx` with a default-exported component.
2. Add it to the router children in `src/main.tsx`: `{ path: '/{name}', element: <Name /> }`.
3. Add it to the navigation list in `src/routes/root.tsx`: `{ path: '/{name}', label: 'Name' }`. Add `hideHeader: true` for full-page layouts (header-full). That also hides the table of contents.

## Page conventions

- The outer element is `<main className="page-main pkt-container">`, and each demo variant sits in `<section className="component">`.
- Iterate prop variants from the spec (`import AlertSpec from 'componentSpecs/alert.spec'`) or from the shared-types value lists.
- Headings get ids automatically and fill the table of contents (`src/dev-components/DevTableOfContents.tsx`, using `shared-utils/heading-ids`). The first `<h1>` is the title, and `<h2>` and `<h3>` are entries. Set an `id` yourself only when you need a stable anchor.
- The e2e tests use a `<section data-section="test">` at the bottom of `<main>`, with the same content as the Elements dev page (root `.claude/CLAUDE.md`, "E2E Tests").
- `src/routes/` is not linted, and `npm run check-strings` allows Norwegian text in `src/routes/` and `src/dev-components/`.
