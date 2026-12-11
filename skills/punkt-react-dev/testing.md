# Testing

Unit tests run in Vitest with jsdom and Testing Library. This file covers what Punkt requires from React tests and the checks that guard server rendering and bundle size. The commands are in [checklists.md](checklists.md#before-you-finish).

## Unit tests

`{Name}.test.tsx` sits next to the component. Test names are in English (conformance and e2e test names are in Norwegian). Cover:

- default rendering, and the BEM class for every prop variant
- `className` passthrough
- the ref: `createRef()` gives `ref.current` as an instance of the root element
- interactions with `@testing-library/user-event`
- controlled and uncontrolled behaviour, where the component has both
- at least one `jest-axe` test (`expect(await axe(container)).toHaveNoViolations()`)

Helpers:

- `src/utils/test-utils.tsx` re-exports Testing Library with a `render` that adds `asFragmentWithoutComments()`.
- `src/utils/option-contexts.tsx` runs an option test alone and inside a group ([compound-components.md](compound-components.md#option-groups)).

## Server rendering and hydration tests

Two tests run every `Pkt*` export through server rendering, and new components are picked up automatically:

- `src/components/ssr.test.tsx` runs in the Node environment (`// @vitest-environment node`). It fails if `renderToString` throws, for example on a `window` read during render.
- `src/components/hydration.test.tsx` renders to a string, hydrates it in jsdom, and fails on any hydration error or mismatch, for example random ids.

Both use the cases in `src/utils/serverRenderCases.tsx`. If a component needs props or a parent to render at all, add it to `requiredProps` or `parents` there. `setupTests.ts` runs in the Node environment too, so keep its DOM mocks behind `typeof window !== 'undefined'`. The rules these tests enforce are in [component-implementation-rules.md](component-implementation-rules.md#server-rendering).

## Server Component guard

`src/components/server-components.test.ts` starts at `src/index.ts` and follows imports until it reaches a file with `'use client'`. Every module on the way is a server module in the Next.js App Router. The test fails if such a module:

- imports a React API that Server Components lack (`useState`, `createContext` …), checked against React's own `react-server` build
- defines an event handler (`onClick={…}`)
- reads `window` or `document`

A failure usually means a component that needs `'use client'` is missing it, or that a server module imports runtime code from a client module. Example: the package exports the `FileItem` class from `fileupload/types.ts`, so that file is a server module. The fileupload context (`createContext`) therefore lives in its own `'use client'` file, `FileUploadContext.ts`.

## Tree-shaking check

`npm run check-tree-shaking -w @oslokommune/punkt-react` runs after a build. It bundles `export { PktButton } from '@oslokommune/punkt-react'` with Vite and fails if the result is over 10 KB or contains components the entry doesn't import. The React PR workflow runs it.
