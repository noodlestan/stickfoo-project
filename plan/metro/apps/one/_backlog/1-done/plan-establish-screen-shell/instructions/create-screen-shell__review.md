# Critical Review: `create-screen-shell`

**Plan:** `establish-screen-shell`

**Iteration Id:** `create-screen-shell`

**Attempt:** 1

**Worker commit:** `17a8300d4357e7ad0c5bce836d117389dfece653`

**Verdict suggestion:** INTEGRATE

**Grade counts:** MUST 0 / SHOULD 0 / NITPICK 2 / EXTREME_NITPICK 0

## Findings

| id  | grade   | rule or requirement                                                                                                                                                                                                         | evidence                                                                                                                                                                                                                                                        | required change                                                                                                         |
| --- | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| F1  | NITPICK | Plan evidence asks the focused test to prove the default route (`/`) renders one Visualization screen with its stable accessible name. The test matches the raw `aria-label` attribute and never asserts the location path. | `$APP/src/app.test.tsx` uses `document.body.querySelectorAll('main[aria-label="Visualization"]')`; the `/` mapping exists only as literal code in `$APP/src/app/navigation/Routes.tsx`. The jsdom render defaults to `/`, so the route is exercised implicitly. | Optional: query the landmark by role/accessible name and assert the rendered location path. Not needed for integration. |
| F2  | NITPICK | Plan Reporting requires "blockers or follow-up observations, using `NONE` when clear"; the report also attributes the route wiring to the "browser entry".                                                                  | `create-screen-shell__report.md` has no explicit blockers/follow-ups line, and row 1 says "the existing browser entry now supplies `Routes` to the `Router`", while the change is in `$APP/src/app.tsx` (`$APP/src/index.tsx` is unchanged).                    | Optional: name `$APP/src/app.tsx` accurately and state `NONE` for blockers/follow-ups.                                  |

No `MUST` or `SHOULD` findings. Both items are documentation/evidence wording; neither changes the integration decision.

## Confirmations

### Acceptance deliverables

- Exactly one route, `<Route path="/" component={VisualizationScreen} />`, exists in `$APP/src/app/navigation/Routes.tsx`; no alternate visualisation route.
- `VisualizationScreen` renders a single semantic `<main aria-label="Visualization">` with a `[data-visualization-content]` child boundary, satisfying the stable-root/accessible-name and future-content requirements.
- `AppRoot` is now a `ParentComponent` that renders routed `props.children` inside the pre-existing `AppServicesProvider` → `UIRootProvider` chain; no second provider tree was created.
- Provider order is correct: `SystemContextProvider` → `Router root={AppRoot}` → `AppServicesProvider` → `UIRootProvider`. Router context is outside `AppServicesProvider`, which consumes `useLocation`; `UIRootProvider` stays inside because it consumes `useSettings`/`useSystemContext`.
- Minimal provider chain (omitting the reference `MetaProvider`/`RenderingProvider`) is acceptable and preferable here: no module under `$APP/src` imports meta/rendering services, the Standard UI Button proof already worked without them, and the anti-scope forbids copying demo metadata/rendering/code-link systems. The instruction's "where applicable" qualifier is satisfied.
- Module barrels exist for the new modules (`$APP/src/app/navigation/index.ts`, `$APP/src/app/screens/index.ts`) and new code is imported through them.

### Anti-scope

- Heading `Metro One` and the Standard UI `Start metronome` Button moved into the screen without duplication; the existing assertions are retained and extended, not redesigned.
- No settings overlay/controls, About screen/navigation, mode enum/selector/toggle, alternate route, metronome state/audio/playback, or copied demo screens/styles/assets.
- No shared-library extraction.
- Pre-existing `SettingsProvider` inside `AppServicesProvider` is prior infrastructure, not new settings feature work.

### Conventional structure

- One component/module per file: `AppRoot.tsx`, `Routes.tsx`, `VisualizationScreen.tsx`, each with its module barrel.
- No public types or constants were introduced, so no `types.ts`/`constants.ts` requirement applies.
- No SCSS was added, so module-SCSS/`@layer` co-location is not implicated.
- Test stays co-located with its unit (`$APP/src/app.test.tsx`), and the browser double remains externalised in `$APP/src/test/helpers/browser/installMatchMediaStub.ts`; no local mock/fixture factory added.
- Commit message matches the allowed `build` + `metro-one` combination and the plan's exact text.

### Verification (independently rerun read-only)

- `npm run test:unit --workspace @stickfoo/metro-one -- --run` — 1 file / 1 test passed.
- `npm run build --workspace @stickfoo/metro-one` — passed, with the reported non-fatal LightningCSS `@function` warnings.
- `npm run type-check --workspace @stickfoo/metro-one` and `npm run lint --workspace @stickfoo/metro-one` — passed.
- `npm run ci` at `$METRO` — 1 task successful.
- The dev-server/headless-Chrome smoke check was not re-executed (read-only review); the jsdom root render passing through the real `Router` + provider tree is consistent with the claim and no contradicting evidence was found.
- No dependency or lockfile changes appear in this iteration's diff; `package.json`/`package-lock.json` changes belong to prerequisite commit `c90a946`.

### Commit policy

- Exactly one new local commit, `17a8300d4357e7ad0c5bce836d117389dfece653`, on top of the prior NOPUSH plan commit; `$METRO` `main` is 2 commits ahead of `origin/main` (`b4d3cd6`), and nothing was pushed.
- The commit contains only the 7 `$APP/src` implementation/test files; no planning artefacts, no lockfile, clean working tree.
