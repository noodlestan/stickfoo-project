# Review: `scaffold-package` (attempt 1)

**Plan:** `scaffold-metro-one`

**Iteration Id:** `scaffold-package`

**Worker Commit:** `94d574c70fff571fba0a112892c63ddd0ec7de4e`

**Reviewer Mode:** Independent critical review (read-only).

## Verdict suggestion

**INTEGRATE**

## Grade counts

| MUST | SHOULD | NITPICK | EXTREME_NITPICK |
| ---- | ------ | ------- | --------------- |
| 0    | 0      | 2       | 1               |

## Findings

| id  | grade           | rule or requirement                                                                                                                                                                                                                                                                                                                                                                                                                             | evidence (file/diff/command)                                                                                                                                          | required change                                                                         |
| --- | --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| F1  | NICE_TO_HAVE    | Repository ships `@noodlestan/tsconfig` (`vite/tsconfig-solid.json` preset) for consistent strict Vite+Solid config; the package hand-rolls its own config instead of extending it, duplicating settings and omitting stricter flags (`noUncheckedIndexedAccess`, `esModuleInterop`, `forceConsistentCasingInFileNames`, `noPropertyAccessFromIndexSignature`). No instruction or convention index states this is mandatory for this iteration. | `$APP/tsconfig.json` vs `$METRO/node_modules/@noodlestan/tsconfig/vite/tsconfig-solid.json`; `@noodlestan/tsconfig` present in `$METRO/package.json` devDependencies. | None for integration. Adopt the shared preset in the later convention-wiring iteration. |
| F2  | NICE_TO_HAVE    | TypeScript "Directory Module Structure" (`src/` is the module) plus "Barrel File Imports". `src/index.tsx` doubles as the side-effect browser mount script rather than a module barrel, and `src/app.test.tsx` imports `./app` directly. Acceptable for a single-module scaffold and the instruction explicitly prescribes these paths; no barrel currently exists so the barrel rule is not triggered.                                         | `$APP/src/index.tsx`, `$APP/src/app.test.tsx` (commit `94d574c`); instruction Step 2 names `src/app.tsx` and `src/index.tsx`.                                         | None for integration. Revisit module entry/barrel when the module gains submodules.     |
| F3  | EXTREME_NITPICK | `app.test.tsx` contains no JSX; a `.ts` extension would suffice. Purely cosmetic.                                                                                                                                                                                                                                                                                                                                                               | `$APP/src/app.test.tsx` diff (only `import`/`it`/`expect`).                                                                                                           | None; discarded.                                                                        |

Notes on discarded/rejected candidates (not counted as findings):

- `vite.config.ts` importing `defineConfig` from `vitest/config` is the documented way to type combined Vite/Vitest config; not a finding.
- `allowImportingTsExtensions` and `useDefineForClassFields` are unused/harmless in this scaffold; folded into F1 rather than raised separately.
- Running `vitest run --run` (verification command vs script) is a harmless duplicate flag.

## Confirmations

### Deliverables

| Deliverable                                                    | Status | Evidence                                                                                                                                                                                                                                              |
| -------------------------------------------------------------- | ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| HTML root with `#root` and module entry                        | PASS   | `$APP/index.html` contains `<div id="root">` and `<script type="module" src="/src/index.tsx">`.                                                                                                                                                       |
| Minimal SolidJS root component                                 | PASS   | `$APP/src/app.tsx` exports default `App` rendering a placeholder `<main><h1>Metro One</h1></main>`.                                                                                                                                                   |
| Mount entry checking `#root` exists                            | PASS   | `$APP/src/index.tsx` guards `document.getElementById('root') === null` then throws, otherwise `render(() => <App />, rootElement)`.                                                                                                                   |
| Vite config using installed `vite-plugin-solid`                | PASS   | `$APP/vite.config.ts` imports `vite-plugin-solid`, registers `solid()`, sets `test.environment: 'node'`.                                                                                                                                              |
| Strict, no-emit, bundler TS config with DOM libs and Solid JSX | PASS   | `$APP/tsconfig.json`: `strict`, `noEmit`, `moduleResolution: Bundler`, `lib: ["ESNext","DOM","DOM.Iterable"]`, `jsx: preserve`, `jsxImportSource: solid-js`, includes `src` and `vite.config.ts`. `npx tsc --project apps/one/tsconfig.json` exits 0. |
| Minimal executable smoke test, no new deps                     | PASS   | `$APP/src/app.test.tsx` (1 test), Vitest/Vite only; test asserts module exports a function, no render/product assertion (reserved for `solidjs-hello-world`).                                                                                         |
| Runnable dev/build/test/CI scripts                             | PASS   | `$APP/package.json`: `dev`, `build`, `test: vitest run`, `ci: npm run test && npm run build`; root `turbo.json` `ci` task picks it up.                                                                                                                |

### Anti-scope

| Rule                                                                         | Status | Evidence                                                                                                    |
| ---------------------------------------------------------------------------- | ------ | ----------------------------------------------------------------------------------------------------------- |
| No No Comply UI, screens, audio, metronome services, convention installation | PASS   | Commit contains only the 7 scaffold files; placeholder heading only; no product components or dependencies. |
| Preserve package metadata and pinned versions                                | PASS   | Diff on `$APP/package.json` changes only the `scripts` block; dependency versions unchanged.                |
| No render-library deps or product assertions                                 | PASS   | No new dependencies; test does not render and does not assert heading text.                                 |
| No generated output, dependency dirs, or unrelated formatting in commit      | PASS   | `git show --name-only` lists only the 7 scaffold files; no `dist/`, `node_modules/`, or lockfile.           |
| Node `>=22`, ESM, existing npm workspace                                     | PASS   | `engines.node: ">=22"`, `type: "module"`, workspace unchanged.                                              |

### Conventions

| Area                                                                              | Status | Notes                                                                                                |
| --------------------------------------------------------------------------------- | ------ | ---------------------------------------------------------------------------------------------------- |
| TypeScript structure (one component/function per file, no types/constants needed) | PASS   | One component per file; no public types or constants introduced. Module-entry nuance recorded as F2. |
| TS strict/explicit code (no `any`, no non-null, verb/boolean/plural rules)        | PASS   | No `any`, no `!`; `App` is a conventional PascalCase component.                                      |
| SolidJS props/context conventions                                                 | N/A    | No props, children, or coordinating subtree components.                                              |
| SCSS co-location/layers                                                           | N/A    | No styles added.                                                                                     |
| Unit-test naming/structure                                                        | PASS   | Description starts with `WHEN`; one unit under test; no mocks/fixtures.                              |

### Verification (reproduced read-only)

| Command                                                  | Result                                                        |
| -------------------------------------------------------- | ------------------------------------------------------------- |
| `npm run test --workspace @stickfoo/metro-one -- --run`  | PASS — 1 file / 1 test.                                       |
| `npm run build --workspace @stickfoo/metro-one`          | PASS — Vite built `dist/` (ignored).                          |
| `npx tsc --project apps/one/tsconfig.json`               | PASS — exit 0.                                                |
| `npm run ci`                                             | PASS — `CI_EXIT=0`, `Tasks: 1 successful`.                    |
| `npm run lint`                                           | PASS — Prettier clean.                                        |
| `npm run dev --workspace @stickfoo/metro-one` + `curl /` | PASS — Vite served the HTML entry (HTTP 200); server stopped. |

No hidden lockfile or dependency changes observed; working tree clean after verification.

### Commit policy

| Check                                        | Status | Evidence                                                                                                              |
| -------------------------------------------- | ------ | --------------------------------------------------------------------------------------------------------------------- |
| Policy `AUTONOMOUS` followed (commit + push) | PASS   | `94d574c` is `origin/main`; `git rev-list --left-right --count origin/main...HEAD` = `0 0`.                           |
| Exactly one local commit                     | PASS   | Single commit after parent `6115f63`.                                                                                 |
| Exact message                                | PASS   | `scaffold(metro-one): Create SolidJS and Vite application shell.` (valid `OPS` type/scope, <120 chars, trailing dot). |
| No planning files in implementation commit   | PASS   | Commit contains only `apps/one/**` scaffold files.                                                                    |

## Summary

All acceptance deliverables are present and independently verified, anti-scope is respected, the repository CI gate is green, and the `AUTONOMOUS` commit was made and pushed with the exact message. Remaining items are non-blocking polish (shared tsconfig adoption, module/barrel shape when the module grows, test file extension).
