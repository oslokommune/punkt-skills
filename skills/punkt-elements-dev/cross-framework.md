# Cross-Framework Contract

Rules that Elements (`packages/elements`) and React (`packages/react`) share. Both dev skills link here, so change a shared rule in this file only.

## Contents

- Component specs
- Shared types and defaults
- UI strings
- Form fields: aria-describedby and the input wrapper
- Form owner
- Dropdowns: positioning and Escape
- Option groups
- Conformance and HTML recipes

## Component specs

`component-specs/{name}.spec.ts` is the API contract for both frameworks and the docs. Read it before you add or change a prop.

- Write a spec with `defineComponentSpec<I{Name}SpecProps>({ … })` from `component-specs/lib/define-component-spec.ts`, which type-checks prop keys and defaults. Model: `component-specs/button.spec.ts`.
- Register it in `component-specs/lib/typed-spec-registry.ts`, where `load-spec.ts` finds it.
- `type`, `values` and `default` come from shared-types (next section), never from literals.
- Each prop has a `category` from `component-specs/lib/categories.ts`: `contents`, `ui`, `functionality`, `accessibility` or `tech`. `name` and `description` are Norwegian.
- `isHTML: true` gives the component an HTML recipe (see [Conformance and HTML recipes](#conformance-and-html-recipes)). Components that need JavaScript to work, like the footer, don't get it.

## Shared types and defaults

`shared-types/{name}.ts` holds everything the spec, Elements and React share for a component. Model: `shared-types/button.ts`.

| Export | Example | Purpose |
| --- | --- | --- |
| Value list `as const` | `BUTTON_SIZES` | Allowed values, read by specs, dev pages and Preview |
| Type derived from the list | `type TPktButtonSize = (typeof BUTTON_SIZES)[number]` | Prop type in both frameworks |
| `IPkt{Name}Base` | `IPktButtonBase` | Props both frameworks accept |
| `I{Name}SpecProps` | `IButtonSpecProps` | Documented subset, guarded against keys missing from the base |
| `{NAME}_DEFAULTS` | `BUTTON_DEFAULTS` (`as const satisfies Partial<IPktButtonBase>`) | The only place a default value is written |

Rules:

- **Never write a default as a literal in a framework file.** Elements: `@property({ type: String }) size: TPktButtonSize = BUTTON_DEFAULTS.size`. React: `size = BUTTON_DEFAULTS.size` in the destructuring.
- A value that repeats across frameworks but isn't a prop default gets its own constant (`COMBOBOX_DEFAULT_TAG_SKIN` in `shared-types/combobox.ts`). Before changing a default, grep both packages for the literal.
- `shared-types/index.ts` re-exports by name, not with `export *`. Add every new export there.
- Framework interfaces build on the base. React: `IPktButton extends IPktButtonBase, Omit<ButtonHTMLAttributes<HTMLButtonElement>, 'type' | 'disabled' | 'color'>`. Elements: `IPktButton extends Omit<IPktButtonBase, …>` and widens booleans to `Booleanish`, because attributes arrive as strings.

## UI strings

All UI text lives in `shared-strings/nb.ts`. `npm run check-strings` fails on Norwegian string literals in `packages/elements/src/components`, `packages/elements/src/base-elements`, `packages/react/src/components` and `shared-utils`. Tests, Elements `src/docs/` and React `src/routes/` and `src/dev-components/` are allowed.

The catalogue:

- Exactly two levels: namespace → key → `string` or `string[]`.
- No functions. Variables are `{name}` placeholders, filled with `formatString(s.rangeUnderflowMin, { min })`.
- Plurals are a `…One` / `…Other` pair, picked with `plural(count, s.fileLabelOne, s.fileLabelOther)`. Both helpers come from `shared-strings`.
- Values are JSON-serializable, so consumers can override them from an HTML attribute.

Looking up text:

- Elements: `const s = this.pktStrings.get('searchinput')`, or `this.pktStrings.getAll(['forms', 'validation'])`. The controller sits on `PktShadowElement` and re-renders on `setPktStrings()`.
- React: `const s = usePktStrings(['searchinput'], strings)` from `src/hooks/usePktStrings.ts`, then `s.searchinput.placeholder`. It follows the global store and the nearest `PktStringsProvider`.

The `strings` prop:

- Type it in the base interface with `IPktStringsProps<'ns' | …>` from `shared-strings`, listing the namespaces the component reads (`IPktBackLinkBase` in `shared-types/backlink.ts`). Elements already has `strings` on `PktShadowElement`.
- Forward it to every Punkt component you render (`.strings=${this.strings}` in Elements, `strings={strings}` in React). Otherwise the inner component never sees the override.

Other rules:

- `shared-utils` holds no UI text. A function that reports something returns a key and the component looks it up: `shared-utils/combobox/selection-manager.ts` returns `userInfoMessage: 'tooManySelected'`. A plain React function takes the resolved strings as a parameter.
- Props marked `@deprecated` in favour of the catalogue, like `optionalText`, still win over it: `optionalText ?? s.forms.optional`. Use `??`, not `||`, so an empty string hides the text, and never give such a prop a literal default.

Adding a string: add the key to `shared-strings/nb.ts`, look it up in both frameworks, then run `npm run check-strings` and `CI=true npm run test-elements`. The `shared-strings` and `shared-utils` tests run in the Elements suite.

## Form fields: aria-describedby and the input wrapper

Form controls sit in the input wrapper (`pkt-input-wrapper` / `PktInputWrapper`), which renders the label, helptext, error message and counter.

- **Build every id from the wrapper's `forId`.** The wrapper renders `{forId}-helptext`, `{forId}-error` and `{forId}-counter-status`. If `forId` is `{id}-input` but the error id is built from `{id}`, the reference points at nothing and no test fails.
- **Put `aria-describedby` on the control itself.** On a `<label>` or a wrapping element it adds nothing to the accessible description. Build it with `describedByIds({ id, hasHelptext, hasErrorMessage, hasCounter, ariaDescribedby })` from `shared-utils/forms/described-by.ts`, with `id` equal to `forId`.
- In Elements, `hasHelptext` must include slotted helptext: `!!this.helptext || this.hasSlotContent('helptext')`.
- **Link the error message with `aria-describedby`, not `aria-errormessage`**, which screen readers support unevenly. Keep `aria-invalid` on the control. Pass `hasErrorMessage: hasError && !!errorMessage`, because the wrapper only renders `{forId}-error` when both are set.
- The wrapper sets `aria-describedby` itself only on the fieldset (`hasFieldset`). Otherwise the component alone describes its control. Forgetting it fails silently: the helptext still renders.
- `hasFieldset` with `useWrapper={false}` renders a visually hidden `<legend>`, not a `<label>`: a label cannot name a fieldset.
- Composite controls describe every focusable part. The timepicker passes `forId` `{id}-hours` and puts the same `aria-describedby` on both spinbuttons, error included. The combobox puts it on its `role="combobox"` element in both select-only (a `div`) and text-input mode.
- `counter` and `hasFieldset` are tri-state: unset means "derive a default", and explicit `false` always turns them off. Elements: `this.effectiveCounter(derived)` and `this.effectiveHasFieldset(derived)`. React: `counter ?? derived`.
- Every component forwards every wrapper prop. `packages/elements/src/components/input-wrapper/wrapper-parity.test.ts` checks the Elements and React files of each form component. To leave a prop out, add it to that file's `OMITTED` list with a reason.
- Keep the prop surface identical. A prop that Elements inherits from `PktInputElement` must exist on the React interface too, so compare with the Elements class when you touch a React form component.

## Form owner

A control belongs to the form named in its `form` attribute, or else to the closest `<form>` ancestor.

- Never find the owner with `closest('form')`. It misses controls linked with the `form` attribute.
- Never scope a query with `form.querySelectorAll()`. Query the root node and filter on `.form` instead (`radioGroupMembers()` in `packages/elements/src/base-elements/input-element.ts`).
- Elements: the host is form-associated, so the browser resolves `form` natively, and the `form` getter on `PktInputElement` follows the owner rules. Inner native controls carry `form=""` so they never submit beside the host ([form-integration.md](form-integration.md#building-an-input)). `pkt-fileupload` is not form-associated: it declares `form` as a string property and forwards it to its native inputs.
- React: simple components spread `...props` onto a native control, so `form` reaches it. Composite components that render a hidden input and listen for `reset` or `submit` (combobox, datepicker, timepicker, phoneinput) find the form with `useOwnerForm(ref, form)` and pass `form` to the hidden input.

## Dropdowns: positioning and Escape

Applies to every dropdown: listbox, calendar and time picker.

- Position it with `autoPositionPopup(anchor, popup, { matchWidth, onOtherPopupOpen })` from `shared-utils/popup-position`. It uses `position: fixed`, so the popup shows over the edges of modals, cards and `overflow` containers, flips above the field near the bottom of the window and stays where it is in the DOM.
  - Elements calls it directly. Start it when the dropdown opens, after the popup has rendered, and call the returned function when it closes and in `disconnectedCallback()`.
  - React uses `usePopupPosition(open, anchorRef, popupRef, options)`. It runs in a layout effect, so call it before any layout effect that scrolls or focuses inside the popup.
- Starting it fires `pkt-popup-open` on `document`, and every other open dropdown gets `onOtherPopupOpen`. Pass the component's quiet close there (the one an outside click uses, without refocusing), so only one dropdown is open at a time.
- An Escape that closes a dropdown calls `preventDefault()` and `stopPropagation()`, so a surrounding modal stays open. `pkt-modal` ignores an Escape with `defaultPrevented`.
- A `document` listener for that Escape uses the capture phase, so it runs before the modal's listeners and the dialog polyfill's. Only consume Escape while a dropdown is open, or the modal can't be closed from the field.
- With stacked or nested modals, Escape closes only the top one in both frameworks. `pkt-modal` handles only an Escape whose target is in its own `<dialog>`, as the nearest open one, and calls `preventDefault()` so the browser doesn't also close the modal below. Under dialog-polyfill it leaves Escape to the polyfill, which closes the top dialog and ignores `preventDefault()`.
- Outside-click listeners on `document` use the capture phase too, so a `stopPropagation()` elsewhere can't hide the click.

## Option groups

`pkt-radio-group` / `PktRadioGroup` and `pkt-checkbox-group` / `PktCheckboxGroup` work the same way in both frameworks:

- The group renders the input wrapper with `hasFieldset` and gives its options a context. Without a group, an option renders exactly as it does alone.
- An option without its own `name` takes the group's. A `name` set on the option wins.
- `hasTile` and `hasError` are OR-ed with the group's value, because Elements can't tell "not set" from `false`. The group can only turn them on.
- **The group is the form field.** Its `value` reads the options' checked state. Setting it checks the matching options without firing events, and `focus()` focuses the checked or first option.
- The options' change events reach the group's listeners with the group as target (Elements: `change`, `input` and `value-change`; React: the group's `onChange`). The group's focus and blur fire only when focus enters or leaves the group.
- A required checkbox group sets a custom validity on every option while none is checked.
- Each framework runs the same option test alone and in a group: `packages/elements/src/tests/option-contexts.ts` and `packages/react/src/utils/option-contexts.tsx`.

Framework details: [checkable-inputs.md](checkable-inputs.md#option-groups) and [React compound components](../punkt-react-dev/compound-components.md#option-groups).

## Conformance and HTML recipes

`packages/conformance` renders each component with React and with Elements, plus the Astro recipe component when the test names a spec, and fails on any difference after normalising. The details are in `packages/conformance/README.md` (Norwegian).

- Run `npm run test-conformance` after every change to rendered DOM. Both libraries are imported from source, so no build is needed.
- One file per component: `packages/conformance/src/tests/{name}.conformance.test.tsx`, calling `runConformance({ name, react, tag, spec, cases })`. Model: `tag.conformance.test.tsx`.
- For a deliberate structural difference, add a named `ignore` rule (defined in `packages/conformance/src/normalise.ts`) to the case. `knownDivergence` switches off the whole case. Use it only for a real, unresolved difference, with a precise reason.
- With `isHTML: true` in the spec, the test needs `spec: '{name}'` (`html-examples.conformance.test.ts` fails without it). The Astro component in `packages/css/src/components/pkt/` is found from the spec's `react` name (`PktCheckboxGroup` gives `CheckboxGroup.astro`). It must match React for every Preview example in `apps/docs-astro/src/components/Preview/previewJson/{name}.json`. Icons in Astro are `<pkt-icon>`.
- Host elements are unwrapped before comparing. A host that carries classes is compared as a `<div>`, which is how the form components' host class lines up with React's outer `<div>` ([css-and-styling.md](css-and-styling.md#the-host-is-a-thin-wrapper)).
- Behaviour that both frameworks share is tested with Playwright in `packages/e2e`. The rules are in the root `.claude/CLAUDE.md`, section "E2E Tests".
