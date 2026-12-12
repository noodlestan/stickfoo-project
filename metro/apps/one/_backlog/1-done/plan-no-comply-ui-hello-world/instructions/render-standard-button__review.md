# Sub-Agent REVIEW (critical)

**Plan:** `no-comply-ui-hello-world`

**Iteration Id:** `render-standard-button`

**Attempt:** 1

**Worker commit:** `84c3160ec7f4b9d9029b7ca5f6cc0730f76d995f` (`NOPUSH`)

## Verdict Suggestion

`INTEGRATE`

No `CRITICAL / MUST` finding. One `RECOMMENDED / SHOULD` and three `NICE_TO_HAVE / NITPICK` findings; none blocks integration.

## Grade Counts

| MUST | SHOULD | NITPICK | EXTREME_NITPICK |
| ---- | ------ | ------- | --------------- |
| 0    | 1      | 3       | 0               |

## Findings

| ID  | Grade                  | Rule or requirement                                                                                                                          | Evidence                                                                                                                                                                                                                                                          | Required change                                                                                                                                                                                                            |
| --- | ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R1  | RECOMMENDED / SHOULD   | TypeScript Testing convention “Doubles Live in Test Helpers” (`conventions-typescript-testing/art/src/mocking.md`); review procedure item 3. | `$APP/src/app.test.tsx:8-23` declares a `MediaQueryList` stub and installs it on `window.matchMedia` inside the test file; no `test/helpers/` module exists. The stub is restored in `finally`, so runtime behaviour is correct.                                  | Move the browser stub to a reusable helper under `test/helpers/{domain}/` (with a `/** @provides ... */` header), or document it as environment setup in a shared test bootstrap. Keep the test focused on the `App` unit. |
| R2  | NICE_TO_HAVE / NITPICK | TypeScript “Types Location” — types not used outside their declaring file must not be exported.                                              | `$APP/src/providers/AppServices/types.ts:3-10` exports `AppNavigationAPI` and `AppStatusAPI`; both are referenced only by `AppServicesAPI` in the same file.                                                                                                      | Drop `export` on those two types, or move them to a deliberately public contract module if external consumption is intended.                                                                                               |
| R3  | NICE_TO_HAVE / NITPICK | Worker report must report the changed files (plan instruction 14).                                                                           | The report’s “Files changed” list has 11 entries; `git show --stat 84c3160` has 19 files, omitting `$APP/src/app/index.ts`, `$APP/src/providers/index.ts`, and the four module `index.ts` barrels.                                                                | Report the complete file list, or state that the module barrels accompany the listed files. No code change.                                                                                                                |
| R4  | NICE_TO_HAVE / NITPICK | Plan instruction 11 requires a dev-server smoke check confirming the app loads without provider/context errors and the Button is present.    | Report’s Verification bullet says Vite “served the app and transformed the app entry and `AppRoot` without transform errors”; Button/provider evidence is attributed to the focused jsdom test, not the running dev server. The report is transparent about this. | State the smoke-check limitation explicitly, or add a runtime/browser page-load assertion when tooling allows. Provider mounting and Button presence are already covered by the passing jsdom test and build.              |

## Confirmations

### Deliverables

- **Exact runtime dependencies.** `$APP/package.json` adds only `@no-comply/solid-contexts: "*"`, `@no-comply/solid-dev-tools: "*"`, `@no-comply/standard-ui: "*"`, and `@solidjs/router: "0.16.1"`. Existing `solid-js` `1.9.17`, `vite-plugin-solid` `2.11.14`, and `vite-plugin-solid-svg` `0.8.1` are unchanged. `jsdom: 30.0.1` and `sass-embedded: 1.109.0` are justified test/SCSS dev dependencies; no demo-only package (`@no-comply/meta`, `solid-accessibility`, `solid-composables`, `solid-primitives`) was promoted to a direct dependency.
- **Provider boundary.** `$APP/src/app.tsx` composes `SystemContextProvider` → `Router root={AppRoot}`; `$APP/src/app/AppRoot.tsx` composes `AppServicesProvider` → `UIRootProvider` → `<main><h1>Metro One</h1><Button>Start metronome</Button></main>`. Order matches the reference (`SystemContextProvider` outside Router; services above UI root), so `useLocation`/`useNavigate`, `useSettings`, and `useSystemContext` all have providers.
- **Provider module structure.** `AppServicesProvider` and `UIRootProvider` each occupy their own module directory with an `index.ts` barrel. Private support is isolated under `private/` (`AppServicesContext`, `createAppServices`, `ContextEffects`) and imported through private barrels, not deep paths.
- **One Button.** `Button` is imported once from `@no-comply/standard-ui` and rendered once with the stable label “Start metronome”.
- **Prior heading test preserved and extended.** `$APP/src/app.test.tsx` remains a single focused test. The heading assertion survives as `expect(Array.from(headings, heading => heading.textContent)).toEqual(['Metro One'])`; the test additionally asserts `buttons` length `1` and the name `['Start metronome']`.
- **Lockfile.** `package-lock.json` was regenerated, not hand-edited. A version comparison against `HEAD~1` found `0` changed package versions and `0` removed package keys; only additive entries, the workspace manifest entry, and npm metadata (`devOptional`) changed. `npm ci --dry-run` reports “up to date”.

### Anti-Scope

- **SolidJS hello world** — not duplicated. There is one heading in `AppRoot` and one heading assertion in the test; no second hello-world component or test.
- **Application scaffold** — `index.html`, `$APP/src/index.tsx`, `$APP/tsconfig.json`, and package scripts are unchanged. `$APP/vite.config.ts` changed only for Standard UI SCSS globals and `optimizeDeps.exclude` source packages; this is justified because `@no-comply/standard-ui` resolves `main` to raw `src/index.ts` and its components import `.module.scss` files, so prebundling/SCSS handling is necessary.
- **Reference demo migration** — no `MetaProvider`, `RenderingProvider`, code links, routes, navigation, screens, demo assets, or demo styles were copied. `ThemeStandard`/`DebugStyles` are the reference provider setup, not demo content.
- **Product behaviour** — no metronome state, audio, settings screens, routing features, icons, or additional Standard UI controls. The Router wrapper carries no routes.
- **Second provider tree** — none. There is one `SystemContextProvider`/`Router`/`AppServicesProvider`/`UIRootProvider` chain.
- **Library extraction** — provider adaptation remains in `$APP`; no new shared library.

### Conventions

- **Module directories and barrels** — `app/`, `providers/`, `providers/AppServices/`, `providers/AppServices/private/`, `providers/UIRoot/`, and `providers/UIRoot/private/` each expose an `index.ts`. Imports use barrels (`./app/index`, `../providers`, `./private`).
- **One reusable component/provider per file** — satisfied; `AppRoot`, `AppServicesProvider`, `UIRootProvider`, and `ContextEffects` each live in their own file.
- **Types and constants** — public types live in `types.ts` (`AppServices/types.ts`, `UIRoot/types.ts`); no `constants.ts` was needed. R2 notes two unnecessary exports.
- **Private helpers** — `createAppServices` and `AppServicesContext` are private; `ContextEffects` is private. No deep-private or external-private imports.
- **Context-provider wrapping** — satisfied; the coordinating components wrap their consumers.
- **SCSS** — no Metro-owned component styles were added, so co-location/layer rules do not apply; Standard UI SCSS is loaded through the existing Vite pipeline.
- **Testing** — single unit under test (`App`), `WHEN` description prefix, setup/invocation/assertion spacing, and no local mock _factory_. R1 notes the inline browser stub.

### Verification (re-run by reviewer, read-only)

- `npm run test:unit --workspace @stickfoo/metro-one -- --run` — 1 test file, 1 test passed.
- `npm run type-check --workspace @stickfoo/metro-one` — passed.
- `npm run build --workspace @stickfoo/metro-one` — passed; `dist/assets/index-C8H3QF7F.css` 57.29 kB and `dist/assets/index-BApY3LCU.js` 58.80 kB. Lightning CSS `Unknown at rule: @function` warnings from Standard UI theme CSS are non-blocking and were disclosed in the report.
- `npm run ci` from `$METRO` — passed (1 task successful; lint, type-check, test, build). Same non-blocking warnings.
- `npm ci --dry-run` — “up to date”.
- `git diff --check` — clean; `git status --short` — clean.
- Dev-server smoke check — not independently re-run; see R4 for the evidence limitation.

### Commit Policy

- **One local commit.** `HEAD` is `84c3160ec7f4b9d9029b7ca5f6cc0730f76d995f`; `origin/main` is its parent `b4d3cd697f8d707b96c453659a7d2bfe2e7f5df1`; `git rev-list --count origin/main...HEAD` is `1`.
- **No push.** `git branch -r --contains HEAD` is empty; the commit exists only locally.
- **Exact message.** `build(metro-one): Render No Comply Standard UI Button.` matches the plan blueprint.
- **No planning files.** `git show --stat` contains only `$APP` source/config files and `package-lock.json`; no `_backlog` or plan artifacts.

## Integration Note

Integrate the implementation. Carry R1 as a follow-up (extract the `matchMedia` stub to a test helper); R2–R4 may be recorded as optional follow-ups or discarded as their grades allow.
