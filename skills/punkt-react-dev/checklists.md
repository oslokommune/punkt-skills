# Checklists

Copy the block you need into your task list and tick items off as you go. Run every command from the repo root.

## New component

```markdown
- [ ] Spec: read or write `component-specs/{name}.spec.ts` and register it in `component-specs/lib/typed-spec-registry.ts` (cross-framework.md#component-specs)
- [ ] shared-types: value lists, `IPkt{Name}Base`, `I{Name}SpecProps` and `{NAME}_DEFAULTS` in `shared-types/{name}.ts`, exported by name from `shared-types/index.ts`
- [ ] UI text: keys in `shared-strings/nb.ts`
- [ ] `src/components/{dir}/{Name}.tsx` from the template: `forwardRef`, `displayName`, defaults from `{NAME}_DEFAULTS` (component-implementation-rules.md)
- [ ] `'use client'` if the module uses hooks, context, event handlers or browser APIs
- [ ] Component exported from `src/components/index.ts`, interface from `src/components/interfaces.ts`
- [ ] `{Name}.test.tsx` with at least one axe test (testing.md)
- [ ] Props or a parent the component needs to render added to `requiredProps` or `parents` in `src/utils/serverRenderCases.tsx`
- [ ] CSS classes exist in `packages/css` (punkt-css-dev skill)
- [ ] Dev page `src/routes/{name}.tsx`, registered in `src/main.tsx` and `src/routes/root.tsx` (dev-pages.md)
- [ ] Elements counterpart (punkt-elements-dev skill)
- [ ] Conformance test `packages/conformance/src/tests/{name}.conformance.test.tsx`; with `isHTML`, `spec: '{name}'` and the Astro component (cross-framework.md#conformance-and-html-recipes)
- [ ] `<section data-section="test">` on both dev pages and `packages/e2e/tests/{name}.spec.ts` (root CLAUDE.md, "E2E Tests")
- [ ] Code Connect template `code-connect/react/{Name}.figma.ts` once the component exists in Figma (`code-connect/README.md`)
- [ ] Folder name differs from the docs page, or there is no docs page: path added to `EXTRA_PATHS` or `NO_DOCS_PAGE` in `apps/docs-astro/scripts/last-updated.mjs` (root CLAUDE.md, "Sist oppdatert")
- [ ] Every item in "Before you finish" passes
```

## New or changed animation

For a seasonal loader animation in `packages/assets/src/animations/`:

```markdown
- [ ] npm run svgo-animations -- {name}.svg      (optimises the file in place; plain `svgo` deletes the hidden frames)
- [ ] Compare the result with the export frame by frame at a large size, then commit the optimised file
- [ ] Under 200 KB, or the `punkt-assets` build fails (`packages/assets/CONTRIBUTING.md`, "Animasjoner")
```

## Before you finish

For every change to React, including a new component:

```markdown
- [ ] npm run lint-react
- [ ] npm run build-react                         (runs tsc as well)
- [ ] npm run check-tree-shaking -w @oslokommune/punkt-react
- [ ] npm run check-browser-support -w @oslokommune/punkt-react
- [ ] npm run test-react                          (includes the SSR, hydration and Server Component tests; read the Errors line too)
- [ ] npm run check-strings
- [ ] npm run check-code-connect                  (a prop, its values or its default changed: update the template first)
- [ ] npm run test-conformance                    (rendered DOM changed)
- [ ] npm run test-e2e -- tests/{name}.spec.ts    (behaviour changed)
- [ ] Same change needed in Elements? Run the punkt-elements-dev checklist as well
- [ ] Commit type `feat`, `fix` or `perf` only if users notice the change; otherwise `[skip sist-oppdatert]` in the description (root CLAUDE.md, "Sist oppdatert")
```

Fix every failure and rerun the failing command until all pass.

- Run the Lerna commands one at a time. Parallel runs rebuild `punkt-assets` into the same `dist/` and break each other.
- If Nx replays a cached result, see "Nx cache" in the root `.claude/CLAUDE.md`.
- `npm run type-check-react` is a faster check while you iterate.

Files named in the blocks: [cross-framework.md](../punkt-elements-dev/cross-framework.md), [component-implementation-rules.md](component-implementation-rules.md), [testing.md](testing.md), [dev-pages.md](dev-pages.md).
