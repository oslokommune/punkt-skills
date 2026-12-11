# Testing

Unit tests run in Vitest with jsdom (`vitest.config.ts`, `setupTests.ts`). This file covers the Elements test helpers and the tests that guard Punkt's rules. The commands are in [checklists.md](checklists.md#before-you-finish).

## Conventions

- Tests sit next to the component (`button/button.test.ts`). A large component can split them by area (`calendar.core.test.ts`, `calendar.accessibility.test.ts`).
- Test names are in English. Conformance and e2e test names are in Norwegian.
- Every component has at least one `jest-axe` test (`expect(await axe(container)).toHaveNoViolations()`).
- Elements render in light DOM, so query the element directly (`element.querySelector('button')`). Only `pkt-accordion` has a `shadowRoot`.
- After changing a property, `await element.updateComplete` before asserting.

## createElementTest

`createElementTest(tag, config)` from `src/tests/test-framework.ts` writes the element into a container in `document.body`, waits for `customElements.whenDefined()` and `updateComplete`, and returns `{ container, element }`.

- Config keys are written as attributes, exactly as named. `true` adds the attribute, `false`, `null` and `undefined` leave it out, and other values become quoted strings. A prop with a custom attribute name (`attribute: 'full-width'`) needs that name as the key.
- `content` is the inner HTML. Without it the element gets `Test content`, so pass `content: ''` for an empty element.
- Each test file wraps it in a typed helper with a config that extends `BaseTestConfig`. Model: `createButtonTest` in `src/components/button/button.test.ts`:

  ```ts
  const { container, element } = await createElementTest<CustomElementFor<'pkt-button'>, ButtonTestConfig>(
    'pkt-button',
    config,
  )
  ```

- The tag must be in `src/tests/component-registry.ts`, which maps tags to classes. `CustomElementName` only accepts registered tags.
- When a test expects console output, call `setupConsoleMocking({ mockError, mockWarn, mockLog })` in `beforeEach` and `restoreConsoleMocking()` in `afterEach`.

## Guard tests

These tests enforce Punkt rules across components. Keep them green, and extend them when you add behaviour they cover:

| Test | Guards |
| --- | --- |
| `src/tests/update-cycles.test.ts` | No element schedules an update from inside an update. Add a case for new lifecycle logic. |
| `src/tests/option-contexts.ts` | An option behaves the same alone and inside a radio or checkbox group. |
| `src/base-elements/custom-validity.test.ts` | `setCustomValidity()` and the validity API on every form element |
| `src/base-elements/polyfill-form-value.test.ts` | The form value survives the polyfill's disconnect cleanup. |
| `src/base-elements/checkable-native-parity.test.ts` | Checkbox and radio match native inputs (also `packages/e2e/tests/native-parity.spec.ts`) |
| `src/components/input-wrapper/wrapper-parity.test.ts` | Every form component in both frameworks forwards every wrapper prop. |

The `shared-strings` and `shared-utils` tests run in this suite too (`include` in `vitest.config.ts`).

## Running a single file

For a quick loop on one component, run `npx vitest run src/components/{name}` from `packages/elements`. Before you finish, run the whole suite from the root (`CI=true npm run test-elements`). That is the run that counts. Read its `Errors` line as well as the test counts: Vitest can pass every test and still fail the run on an unhandled error.
