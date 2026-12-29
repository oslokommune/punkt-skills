# Checklists

Copy the block you need into your task list and tick items off as you go. Run every command from the repo root.

## New element

```markdown
- [ ] Spec: read or write `component-specs/{name}.spec.ts` and register it in `component-specs/lib/typed-spec-registry.ts` (cross-framework.md#component-specs)
- [ ] shared-types: value lists, `IPkt{Name}Base`, `I{Name}SpecProps` and `{NAME}_DEFAULTS` in `shared-types/{name}.ts`, exported by name from `shared-types/index.ts`
- [ ] UI text: keys in `shared-strings/nb.ts`
- [ ] Base class chosen (base-classes.md)
- [ ] `src/components/{name}/{name}.ts`: interface, class, defaults from `{NAME}_DEFAULTS`, guarded registration (component-implementation.md)
- [ ] `src/components/{name}/index.ts`, and the class and types added to `src/components/index.ts`
- [ ] Tag added to `src/tests/component-registry.ts`
- [ ] `{name}.test.ts` with a typed `createElementTest` helper and at least one axe test (testing.md)
- [ ] CSS classes and a host `display` rule exist in `packages/css` (punkt-css-dev skill)
- [ ] Dev page `src/docs/components/{name}.ts` (a `docs-{name}` element in `<main class="page-main pkt-container">`), imported and given a route in `src/docs/punkt-docs.ts`
- [ ] React counterpart (punkt-react-dev skill)
- [ ] Conformance test `packages/conformance/src/tests/{name}.conformance.test.tsx`; with `isHTML`, `spec: '{name}'` and the Astro component (cross-framework.md#conformance-and-html-recipes)
- [ ] `<section data-section="test">` on both dev pages and `packages/e2e/tests/{name}.spec.ts` (root CLAUDE.md, "E2E Tests")
- [ ] Code Connect template `code-connect/elements/{name}.figma.ts` once the component exists in Figma (`code-connect/README.md`)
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

For every change to Elements, including a new element:

```markdown
- [ ] npm run lint-elements
- [ ] npm run build-elements                      (runs tsc as well)
- [ ] npm run check-browser-support -w @oslokommune/punkt-elements
- [ ] CI=true npm run test-elements               (read the Errors line too)
- [ ] npm run check-strings
- [ ] npm run check-code-connect                  (a prop, its values or its default changed: update the template first)
- [ ] npm run test-conformance                    (rendered DOM changed)
- [ ] npm run test-e2e -- tests/{name}.spec.ts    (behaviour changed)
- [ ] Same change needed in React? Run the punkt-react-dev checklist as well
- [ ] Commit type `feat`, `fix` or `perf` only if users notice the change; otherwise `[skip sist-oppdatert]` in the description (root CLAUDE.md, "Sist oppdatert")
```

Fix every failure and rerun the failing command until all pass.

- Run the Lerna commands one at a time. Parallel runs rebuild `punkt-assets` into the same `dist/` and break each other.
- If Nx replays a cached result, see "Nx cache" in the root `.claude/CLAUDE.md`.
- `npm run type-check-elements` is a faster check while you iterate.

Files named in the blocks: [cross-framework.md](cross-framework.md), [base-classes.md](base-classes.md), [component-implementation.md](component-implementation.md), [testing.md](testing.md).
