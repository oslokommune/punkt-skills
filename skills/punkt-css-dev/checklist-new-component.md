# Checklist: Adding or Changing Component Styles

Copy the list and tick it off as you go.

```
- [ ] 1. Read the spec
- [ ] 2. Place the partial
- [ ] 3. Write it from the template
- [ ] 4. States and focus
- [ ] 5. Dark mode
- [ ] 6. Responsive behaviour
- [ ] 7. Spacing
- [ ] 8. Register it
- [ ] 9. Recipe component and dev page
- [ ] 10. Verify, fix, repeat
```

1. **Read the spec.** `component-specs/{name}.spec.ts` (a few old ones are `.json`). `css-class` is the root class; skins, sizes and other enumerated props become `--{value}` modifiers. Look up existing classes in [punkt-css](../punkt-css/SKILL.md) before adding new ones.
2. **Place the partial.** `src/scss/elements/` for HTML-level controls (button, input, checkbox-radio, table, list…), `src/scss/components/` for everything else. File name `_name.scss`, kebab-case. If the file is not `components/_{docs page}.scss`, add it to `EXTRA_PATHS`, or to `NO_DOCS_PAGE` if there is no docs page, in `apps/docs-astro/scripts/last-updated.mjs` (root CLAUDE.md, "Sist oppdatert").
3. **Write it from the [template](component-patterns.md#partial-template):** colours through `functions.color-token()`, spacing through `map.get(variables.$spacing, …)`, text through the `typography` mixins, a host `display` rule only if a custom element exists.
4. **States and focus.** Pseudo-class and forced-state class in one selector list; outline or ring for focus. See [States](states.md).
5. **Dark mode.** Semantic tokens usually cover it. Add overrides only where they don't, and use the light scope for skins with no dark design. See [Dark Mode](dark-mode.md).
6. **Responsive behaviour.** The component reacts to its container (`cq()` or `@container`), not the viewport. See [Breakpoints & Responsive](breakpoints.md).
7. **Spacing.** No margin on the root and nothing that leaks out through it; explicit margin and padding, `0` included, on every element the component renders. See [Spacing around components](component-patterns.md#spacing-around-components).
8. **Register it** with `@forward` in the folder's `_index.scss`.
9. **Recipe component and dev page.** Add or update `src/components/pkt/{Name}.astro` and `src/pages/{name}.astro`. See [Astro Dev Pages](astro-dev-pages.md).
10. **Verify, fix, repeat** until all of these pass:
    - `npm run build-css` from the repo root (`npm run watch-css` while you work). The build also compiles every partial on its own, so a missing `@use` fails here even if `pkt.scss` compiles. React's dev server reads the built `dist`, so rebuild before checking a change there.
    - `npm run dev-css`, open the page, and check default, every skin and size, every forced state, and dark mode.
    - Open `dist/css/components/{name}.css` (or `elements/`) and check it holds only this component's rules.
    - Markup changed: `npm run test-conformance`. A new component needs a conformance test; see `packages/conformance/README.md`.
    - Commit type `feat`, `fix` or `perf` only if users notice the change; otherwise `[skip sist-oppdatert]` in the description (root CLAUDE.md, "Sist oppdatert").
