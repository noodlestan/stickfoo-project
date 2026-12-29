# Review: `prove-tonejs-audio-startup`

**Attempt:** 1

## Verdict Suggestion

`INTEGRATE`

## Grade Counts

- `CRITICAL / MUST`: 0
- `RECOMMENDED / SHOULD`: 1
- `NICE_TO_HAVE / NITPICK`: 3
- `EXTREME_NITPICK`: 0

## Findings

| id  | grade                  | rule or requirement                                                                                                                                               | evidence (file/diff/command)                                                                                                                                                                                                                                    | required change                                                                               |
| --- | ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| F1  | RECOMMENDED / SHOULD   | JSX Events — Named Event Handler Pattern: local handlers are named `handleThingEvent` using the `onEvent` qualifier.                                              | `apps/one/src/app/audio/AudioProof.tsx:5` names the `Button` `onPress` handler `handlePlayTestTone`; existing precedent `AboutScreen.tsx:8` uses `handleReturnToVisualizationPress` and `VisualizationScreen.tsx:12` uses `handleOpenAboutPress` for `onPress`. | Rename to `handlePlayTestTonePress` (and update the JSX prop).                                |
| F2  | NICE_TO_HAVE / NITPICK | TypeScript Filesystem — Barrel File Imports: when a barrel exists, import from the barrel instead of module internals.                                            | `apps/one/src/app/audio/AudioProof.test.tsx:12` imports `AudioProof` from `./AudioProof`, while `apps/one/src/app/audio/index.ts:1` exports `./AudioProof`. Same-module direct imports exist in older code (`SettingsDialog.tsx:5-6`), so this is minor.        | Import `AudioProof` from `./index` (or `.`).                                                  |
| F3  | NICE_TO_HAVE / NITPICK | Focused test must prove one oscillator/note. `expect(oscillatorConstructorMock).toHaveBeenCalledWith(440, 'sine')` does not constrain the constructor call count. | `apps/one/src/app/audio/AudioProof.test.tsx:32-35` asserts constructor arguments and single `start`/`toDestination` calls, but not a single construction.                                                                                                       | Add `expect(oscillatorConstructorMock).toHaveBeenCalledOnce()`.                               |
| F4  | NICE_TO_HAVE / NITPICK | Verification evidence should record exact commands; plan requires a recorded browser smoke check.                                                                 | `instructions/prove-tonejs-audio-startup__report.md:36` records the Chromium outcome (loaded `/`, one `Play test tone` button clicked, no exceptions, favicon 404s) but not the exact command/script and console capture used.                                  | Record the exact smoke-check command/script and console output alongside the observed result. |

## Confirmations

### Deliverables

- Confirmed direct dependency `"tone": "^14.9.17"` in `apps/one/package.json` and matching workspace entry in `package-lock.json`; `node_modules/tone` resolves `14.9.17` with only its production transitive dependencies (`standardized-audio-context`, `automation-events`) plus lockfile peer/dev-flag adjustments. `npm ls tone --depth=0 --workspace @stickfoo/metro-one` resolves `tone@14.9.17`.
- Confirmed one reachable proof control: `AudioProof` renders one standard-ui `Button` labelled `Play test tone`, and `VisualizationScreen` renders `<AudioProof />` after `Start metronome` and before `About` in existing screen order.
- Confirmed user-gesture-only audio APIs: `AudioProof.tsx` lazily imports `tone` inside the press handler, awaits `Tone.context.resume()`, then creates one `Oscillator(440, 'sine')`, routes `toDestination()`, starts it, and schedules `stop('+0.2')`. No Tone import or audio call occurs at module evaluation or render.
- Confirmed barrel export through `apps/one/src/app/audio/index.ts`.
- Confirmed focused test mounts only `AudioProof`, uses externalised mock `apps/one/src/test/helpers/tone/toneMock.ts` with `/** @mocks ... */` header, asserts no audio calls before press, and asserts resume, construction arguments, destination routing, one start, and `stop('+0.2')` after click.
- Confirmed `apps/one/src/app.test.tsx` changes only the permitted button-name list assertion (`Start metronome`, `Play test tone`, `About`, `Settings`); all other existing assertions/tests unchanged.
- Confirmed report does not claim audible verification and explicitly leaves manual listening to the delegator/user.

### Anti-scope

- No Tone service abstraction, metronome/transport/tempo/signature/sampler behaviour, settings data, Flash, persistence, or library extraction introduced.
- No unrelated runtime or dev dependency added; only `tone` and its transitive production dependencies appear in the lockfile diff.
- Previous screens, routes, providers, and Settings behaviour remain untouched apart from adding the proof control to `VisualizationScreen`.

### Conventions

- `src/app/audio/` is a directory module with `index.ts`; one component per file; no public types or exported constants requiring `types.ts` / `constants.ts`.
- Cross-module import uses the `../audio` barrel; no SCSS module was added because the proof uses only standard-ui `Button` styling (no custom styles to co-locate).
- Mock is externalised to `src/test/helpers/tone/`, not defined in the test file; test description uses `WHEN` and setup/act/assert spacing; one unit under test per test file.
- Minor deviations recorded in F1 (handler naming) and F2 (same-module test import).

### Verification

- Independently reran focused test `npm run test:unit --workspace @stickfoo/metro-one -- --run src/app/audio/AudioProof.test.tsx`: passed (1 file, 1 test).
- Independently reran full unit tests `npm run test:unit --workspace @stickfoo/metro-one -- --run`: passed (2 files, 4 tests, including `app.test.tsx`).
- Independently reran `npm run type-check --workspace @stickfoo/metro-one`: passed.
- Independently reran Prettier check on all changed source/manifest files: passed.
- Worker-reported `npm run ci` pass and build output with pre-existing Lightning CSS `@function` warnings are consistent with the committed source; `apps/one/dist` contains the split `Tone-*.js` chunk, consistent with the lazy dynamic import.
- Dev-server Chromium smoke evidence recorded in the worker report; no browser exceptions reported beyond non-blocking favicon 404s. Headless result is not represented as audible verification.

### Commit Policy

- Exactly one commit after the prior commit `4d40aea`: `c85ef8315f273af4aafa67c66eb5582bbcdc86b7` (`build(tonejs-audio): Prove browser audio unlock and oscillator startup.`).
- Commit contains only the 8 implementation files listed (`apps/one/package.json`, `package-lock.json`, `apps/one/src/app.test.tsx`, `apps/one/src/app/audio/AudioProof.tsx`, `apps/one/src/app/audio/AudioProof.test.tsx`, `apps/one/src/app/audio/index.ts`, `apps/one/src/app/screens/VisualizationScreen.tsx`, `apps/one/src/test/helpers/tone/toneMock.ts`); no planning files.
- `origin/main` does not contain `c85ef83`; working tree is clean. `NOPUSH` policy honored.
