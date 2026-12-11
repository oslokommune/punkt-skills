# Component Implementation Rules

How a Punkt React component is written. The root `.claude/CLAUDE.md` has the repo-wide naming rules and path aliases. Rules shared with Elements are in [cross-framework.md](../punkt-elements-dev/cross-framework.md).

## Contents

- Files and exports
- Component template
- Required patterns
- 'use client' and Server Components
- Server rendering
- Form fields
- Forbidden

## Files and exports

```text
src/components/{dir}/
  {Name}.tsx          component and its IPkt{Name} interface
  {Name}.test.tsx
  types.ts            optional: larger type definitions
  {Part}.tsx          optional: compound component parts
```

- Export the component from `src/components/index.ts`, and its interface as a type from `src/components/interfaces.ts`. `src/index.ts` re-exports `./components`.
- The package is pure React. It has no runtime dependency on `lit`, `@lit/react` or `@oslokommune/punkt-elements`. Never wrap a web component: code or tutorials that use `createComponent` don't apply here.

## Component template

```tsx
import classNames from 'classnames'
import { forwardRef, type HTMLAttributes, type ReactNode } from 'react'
import { EXAMPLE_DEFAULTS, type IPktExampleBase } from 'shared-types'

export interface IPktExample extends IPktExampleBase, HTMLAttributes<HTMLDivElement> {
  children?: ReactNode
}

export const PktExample = forwardRef<HTMLDivElement, IPktExample>(
  ({ size = EXAMPLE_DEFAULTS.size, skin = EXAMPLE_DEFAULTS.skin, className, children, ...props }, ref) => {
    const classes = classNames('pkt-example', size && `pkt-example--${size}`, skin && `pkt-example--${skin}`, className)

    return (
      <div {...props} ref={ref} className={classes}>
        {children}
      </div>
    )
  },
)

PktExample.displayName = 'PktExample'
```

`EXAMPLE_DEFAULTS` and `IPktExampleBase` stand for the component's own exports in `shared-types/{name}.ts` ([shared types](../punkt-elements-dev/cross-framework.md#shared-types-and-defaults)).

## Required patterns

1. **`forwardRef` and `displayName`.** The package supports React 18 (`peerDependencies` `>=18.3.1 <20`), where `ref` is not passed to function components as a prop. That is why `@eslint-react/no-forward-ref` is off. Add `useImperativeHandle` only when the component exposes a handle (`PktCalendarHandle`).
2. **The interface extends the shared base and the root element's native attributes.** `Omit` the keys that clash: `IPktButton extends IPktButtonBase, Omit<ButtonHTMLAttributes<HTMLButtonElement>, 'type' | 'disabled' | 'color'>`.
3. **Defaults come from `{NAME}_DEFAULTS` in the destructuring.** No literals and no `defaultProps`.
4. **`className` goes last in the class list, and `...props` is spread onto the root element.**
5. **Compose classes with `classnames` (bundled) or an array with `.filter(Boolean).join(' ')`.** Follow the file you are in.
6. **Use named imports from `react`.** ESLint warns on `import React` and `import * as React`.

## 'use client' and Server Components

- Put `'use client'` at the top of every module that uses hooks, context, event handlers or browser APIs.
- Leave it out of components that only render markup (the table parts, `PktHeading`, `PktLink`, `PktStepper`). In the Next.js App Router they then render as Server Components.
- Keep it on a component that reads a `window.pkt*` global and passes the value on as a prop (`PktButton`). As a Server Component, the value would be fixed at server render and ignore an override set in the browser.
- Never use `export *` in a `'use client'` file, because Next.js rejects it.
- `src/components/server-components.test.ts` guards all of this ([testing.md](testing.md#server-component-guard)).

## Server rendering

Components must render with `renderToString` in Node, where `window`, `document` and DOM classes like `HTMLInputElement` don't exist. Nothing shims them. `src/components/ssr.test.tsx` and `hydration.test.tsx` render every exported component this way.

- **Use browser globals in effects and event handlers, not during render.** Default parameters, `useState` initializers and `useMemo` all run during render.
- **When a render-time read is unavoidable, guard it** and fall back to the value the browser gets by default, so server and client markup match: `typeof window !== 'undefined' ? window.pktAnimationPath : ANIMATION_DEFAULT_PATH`. Falling back to `undefined` or `0` changes the server markup and causes hydration mismatches.
- **A value the server can't know** (viewport or element width) uses the server value during hydration too, then switches. `useSyncExternalStore(subscribeNever, () => false, () => true)` is `true` on the server and while hydrating, and React renders again with `false` right after. Model: `useElementWidth`.
- **Module-level code** is only for `window.pkt*` defaults, behind `typeof window !== 'undefined'`, in the module that reads the value. The ESM build is one file per module with `sideEffects: false`, so bundlers drop modules nobody imports, module-level code included.
- **Declare each `window.pkt*` global** (`declare global { interface Window { … } }`) in the module that uses it, never only in a test file. Test files are left out of the type declarations, so the build's type output breaks.
- **Generated ids come from `useGeneratedId(idProp)`.** Never create random values (`uuidish()`, `Math.random()`, `Date.now()`) during render. The server and the client get different values, and React doesn't patch mismatched attributes when hydrating.
- **Look up a DOM API needed in a callback when the callback runs** (`setNativeInputValue` in `src/utils/nativeInputValue.ts`).

## Form fields

The `aria-describedby`, error message, input wrapper and form owner rules are in [cross-framework.md](../punkt-elements-dev/cross-framework.md#form-fields-aria-describedby-and-the-input-wrapper). In React:

- Pass the consumer's `ariaDescribedby` to `describedByIds()`, so it is kept.
- Compare the props with the Elements class (`PktInputElement` and the component) when you touch a React form component. A prop Elements has but React lacks does nothing in React, and nothing fails.

## Forbidden

- Inline styles and CSS or SCSS files in component directories. Styling goes in `packages/css/src/scss/` (punkt-css-dev skill).
- Default values written as literals ([shared types](../punkt-elements-dev/cross-framework.md#shared-types-and-defaults)).
- Norwegian string literals ([UI strings](../punkt-elements-dev/cross-framework.md#ui-strings)).
