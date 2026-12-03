# Checklist: Adding a New Element

1. Read the component spec in `component-specs/{name}.spec.ts` (older ones are still `.json`) for required props, types, and modifiers.
2. Decide the base class:
   - `PktElementWithSlot` for display components that accept children
   - `PktElement` for display components without children
   - `PktInputElement` for form inputs
   - `PktOptionsInputElement` for select/combobox-style inputs
   - `PktShadowElement` only if Shadow DOM encapsulation is explicitly needed
3. Create the component directory: `src/components/{name}/`.
4. Create the implementation file `{name}.ts`:
   - Define types and interface (`IPkt*`, `T*`)
   - Extend the correct base class with `<Interface>` and `implements Interface`
   - Place children with `${slotContent(this)}` / `${slotContent(this, 'name')}` in the template
   - Initialize `PktOptionsSlotController` in the constructor if the component accepts `<option>` children
   - Use `classMap()` for dynamic CSS classes
   - Use `ref()` for DOM references
   - Add `export default` at the bottom
   - Add safe custom element registration after the class: `try { customElement('pkt-{name}')(PktClassName) } catch (e) { console.warn('Forsøker å definere <pkt-{name}>, men den er allerede definert') }`
5. Create `index.ts`:
   - Import the class
   - Re-export the class + all types
   - Add default export
6. Register the component in the barrel export: `src/components/index.ts`.
7. Register the component in the test registry: `src/tests/component-registry.ts`.
8. Create `{name}.test.ts`:
   - Define a typed test config extending `BaseTestConfig`
   - Create a component-specific test helper using `createElementTest()`
   - Test rendering, properties, states, events
   - Include at least one `axe` accessibility test
9. Verify the CSS classes exist in `@oslokommune/punkt-css` — if not, create them using the punkt-css-dev skill.
10. Run `npm run build` to verify compilation. The build entry is picked up from the component directory automatically.
11. Run `npm run test:run` to verify tests pass.
12. Add the element to its conformance test in `packages/conformance/src/tests/` and run
    `npm run test-conformance`. If the spec has `isHTML: true`, the Astro component in
    `packages/css/src/components/pkt/` must produce the same markup.
