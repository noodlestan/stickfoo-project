# Critical Review: `create-sampler-service` (Attempt 1)

**Plan:** `$PROJECT/_backlog/3-now/plan-establish-sampler-service/plan.md`

**Iteration Id:** `create-sampler-service`

**Reviewer:** independent critical reviewer

**Verdict suggestion:** INTEGRATE

## Grade counts

- CRITICAL / MUST: 0
- RECOMMENDED / SHOULD: 1
- NICE_TO_HAVE / NITPICK: 2
- EXTREME_NITPICK: 0

## Findings

| id  | grade                  | rule or requirement                                                                                                                                       | evidence (file/diff/command)                                                                                                                                                                                                                                                                                     | required change                                                                                                                                                                                           |
| --- | ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| F1  | NICE_TO_HAVE / NITPICK | TypeScript Filesystem — Types Location: types not used outside their declaring file must not be exported, and exported module types belong in `types.ts`. | `$APP/src/test/helpers/sampler/createToneSamplerMock.ts:5` exports `ToneSamplerMockInstance`; it is referenced only inside that file (lines 10, 15, 35), and `$APP/src/test/helpers/sampler/index.ts` does not re-export it. No test imports the type.                                                           | Remove `export` from `ToneSamplerMockInstance` (keep it helper-local), or move it to `$APP/src/test/helpers/sampler/types.ts` and re-export it through the barrel if it is intended as public helper API. |
| F2  | RECOMMENDED / SHOULD   | TypeScript Testing / Style — Block Spacing; iteration Step 5 requires setup, invocation, and assertions separated by blank lines.                         | `$APP/src/app/audio/services/Sampler/createSamplerService.test.ts:73-74` places `previousSampler.options.onload();` immediately above `expect(samplerService.isSampleReady(slot)).toBe(false);` with no blank line separating the action from the assertion (and from the preceding assertion block at line 72). | Separate the stale-`onload` invocation and its assertion with blank lines consistent with the other test blocks.                                                                                          |
| F3  | NICE_TO_HAVE / NITPICK | Focused playback tests prove selection, but optionally could also pin the triggered note/duration.                                                        | `$APP/src/app/audio/services/Sampler/createSamplerService.test.ts:97,115,132,147` assert only `triggerAttackReleaseCalls` lengths; arguments recorded by the mock are not asserted. Selection is already proven by which mock was triggered, and the plan only requires selection/readiness coverage.            | Optional: assert the recorded `{ note, duration }` arguments for the triggered sampler.                                                                                                                   |

## Confirmations

### Deliverables

- Sampler module at `$APP/src/app/audio/services/Sampler/`:
  - `constants.ts` defines the ordinary/measure-start slot IDs and sample note/duration.
  - `types.ts` defines `SampleSlot`, `SampleSource`, and `SamplerService` (`loadSample`, `isSampleReady`, `playSample`) with dependency-ordered types.
  - `createSamplerService.ts` creates per-instance signals and slot state, sets readiness on `onload` with a stale-sampler guard, loads/replaces either slot, disposes the previous sampler, exposes per-slot readiness, and plays directly via `triggerAttackRelease`.
  - `index.ts` barrel exports the factory, slot constants, public types, and shared `samplerService` instance, matching the Tone/Tempo/Signature pattern.
  - No `private/` directory was needed; top-level reusable code is the single factory per file, with closure functions inside.
- Playback selection verified: beat `1` selects the ready measure-start slot when loaded, otherwise falls back to ordinary; other beats select ordinary; unavailable selected slots are no-ops; no scheduling or timers.
- Focused tests at `$APP/src/app/audio/services/Sampler/createSamplerService.test.ts` import the service through `./index` and cover independent service instances, loading both slots, both-slot readiness/replacement/disposal, ordinary playback, beat-1 measure-start replacement, beat-1 fallback before measure-start is ready, non-beat-1 ordinary selection (including the no-op case with measure-start ready), and unavailable-slot no-op.

### Anti-scope

- Diff adds only 7 TypeScript files under `$APP/src/` (5 service files, 2 helper files); no real audio assets, transport integration, scheduling, metronome composition, settings UI, Flash, persistence, or connections to the app's Tone/Tempo/Signature services.
- No dependency, package-manifest, or lockfile changes. `package.json` and `package-lock.json` are untouched in commit `c04d2005a8d24caf361fcb3e7cbc606499aedf78`.
- All prior tests preserved: no existing files modified; full unit run reports 6 files / 49 tests passing (41 prior + 8 new).

### Conventions

- Service module follows directory-module structure, barrel imports, type/constants locations, `type` declarations, function declarations, early returns, expanded literals, and no `any`/non-null assertions.
- Helper mock is externalised at `$APP/src/test/helpers/sampler/createToneSamplerMock.ts` with `/** @mocks Sampler from \`tone\` */`and a barrel at`$APP/src/test/helpers/sampler/index.ts`; no mock/fixture factories are declared in the test file. The `vi.mock('tone', async () => ...)` block only wires the external factory; async import is appropriate for Vitest hoisting.
- Test descriptions start with `WHEN`; setup/invocation/assertion separation is present except F2. No JSX or SCSS touched, so SolidJS/JSX/SCSS rules are not applicable.
- Helper-local exported type issue recorded as F1. Constants/types/barrel of the service module are complete.

### Verification

- Re-ran from `$APP`: `npm run test:unit -- --run src/app/audio/services/Sampler` — PASS, 1 file / 8 tests.
- Re-ran from `$APP`: `npm run test:unit -- --run` — PASS, 6 files / 49 tests.
- Re-ran from `$APP`: `npm run lint` (Prettier) — PASS; `npm run type-check` — PASS.
- Worker-reported `npm run ci` (formatting, type-check, tests, production build) and pre-commit rerun are consistent with these checks; build was not independently rerun in this read-only review, and no evidence contradicts the report.

### Commit policy

- Exactly one new local commit on top of `d630046`: `c04d2005a8d24caf361fcb3e7cbc606499aedf78`.
- Subject `build(sampler-service): Establish sample loading and playback.` and both body bullets match the plan's required message and body verbatim.
- Changed files are exactly the 7 app files (`Sampler/constants.ts`, `createSamplerService.ts`, `createSamplerService.test.ts`, `index.ts`, `types.ts`, `test/helpers/sampler/createToneSamplerMock.ts`, `test/helpers/sampler/index.ts`); the report's table omits the two barrels per the report template but names both in prose, so the changed-file record is complete.
- `NOPUSH` respected: `origin/main` remains at `b4d3cd697f8d707b96c453659a7d2bfe2e7f5df1`; local `main` is 12 commits ahead (one added by this iteration); no push evidence.
- Metro working tree clean (`git status --porcelain --untracked-files=all` empty); no planning files in the implementation commit.
