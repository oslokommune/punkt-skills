# Build and Lint

The React library build (`vite.config.ts`), its checks, and the lint and format setup. The root commands are in [checklists.md](checklists.md#before-you-finish).

## Build output

- `npm run build` is `tsc && vite build && node scripts/bundle-shared-types.js`. The last step bundles `shared-types` and `shared-utils` into `dist/` and rewrites the import paths in the `.d.ts` files.
- `dist/punkt-react.js` is the ESM entry. Every source module is its own file next to it (`preserveModules`), so `sideEffects: false` lets bundlers drop what isn't imported, and each file keeps its `'use client'` directive.
- Bundled dependencies (`date-fns`, `@date-fns/tz`, `classnames`) land in `dist/node_modules/`, and npm includes them in the tarball. The peer dependencies stay external.
- `dist/punkt-react.cjs` is a single CommonJS file for `require()`.
- `exports` in `package.json` only exposes `.`, so the file layout inside `dist/` is not public API.
- `build.target` lowers Safari and iOS to 15, so the output runs on older iPhones. `npm run check-browser-support -w @oslokommune/punkt-react` fails if anything newer slips through, and the PR workflow runs it together with the [tree-shaking check](testing.md#tree-shaking-check).

## Lint

`eslint.config.mjs` uses `@eslint-react` (`recommended-typescript`), `typescript-eslint`, `eslint-plugin-react-hooks` and `eslint-config-prettier`. Run it with `npm run lint-react`.

- `src/routes/**`, `dist/**` and `dist-app/**` are ignored.
- Off: `react-hooks/exhaustive-deps` and `@eslint-react/exhaustive-deps`. Also off while React 18 is supported, because they suggest React 19 syntax: `@eslint-react/no-forward-ref`, `no-context-provider` and `no-use-context`.
- `no-restricted-syntax` warns on `import React from 'react'` and `import * as React`.
- Test files, `setupTests.ts` and `test-utils.tsx` turn off `no-console`, `no-unused-vars` and `no-explicit-any`.

## Format

`packages/react/.prettierrc` sets `printWidth: 120`. The root config's 100 doesn't apply here. Format the files you touched with `npx prettier --write <files>`, which picks up the package config. Extra reformatting in React files is fine.
