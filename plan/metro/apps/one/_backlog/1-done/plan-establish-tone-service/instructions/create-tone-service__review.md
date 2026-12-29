# Critical Review: `create-tone-service`

**Plan:** `$PROJECT/_backlog/3-now/plan-establish-tone-service/plan.md`

**Iteration:** `create-tone-service`

**Attempt:** 1

**Worker commit:** `af91a6ef7ee2c130a08c0c6739b71c1e4b4265bb` (`$METRO`)

## Verdict

**Verdict suggestion:** `REWORK`

**Grade counts:** MUST=1 / SHOULD=2 / NITPICK=1 / EXTREME_NITPICK=0

## Findings

| id  | grade                  | rule or requirement                                                                                                               | evidence (file/diff/command)                                                                                                                                                                                                                                                                                                                                                                           | required change                                                                                                              |
| --- | ---------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| F1  | CRITICAL / MUST        | Iteration Reporting and commit blueprint: create the commit using the blueprint message; exact message required.                  | `$PROJECT/.../plan.md:190-194` specifies subject plus three bullets (`Extract the proven startup boundary...`, `Preserve the existing Tone dependency...`, `Commit only after focused tests...`). `git show -s --format=%B af91a6ef` contains only `build(tone-service): Establish owned Tone.js context lifecycle.` with no body. The commit-message convention uses the message-plus-bullets format. | Amend `af91a6ef` to include the three blueprint bullet lines in the commit body; keep the subject unchanged and do not push. |
| F2  | RECOMMENDED / SHOULD   | Iteration Reporting: report changed paths completely.                                                                             | `git show --name-status af91a6ef` lists 5 files, including `$METRO/apps/one/src/app/audio/services/Tone/index.ts`. `create-tone-service__report.md:19-24` lists only 4 files and omits the new barrel. Same reporting gap was graded SHOULD in prior reviews.                                                                                                                                          | Add `$METRO/apps/one/src/app/audio/services/Tone/index.ts` to the report's Files changed list.                               |
| F3  | RECOMMENDED / SHOULD   | TypeScript Testing / Style — Block Spacing; iteration step 5 requires setup, invocation, and assertions separated by blank lines. | `apps/one/src/app/audio/services/Tone/createToneService.test.ts:20-21` keeps setup (`const toneService = createToneService();`) and a precondition assertion (`expect(contextResumeMock).not.toHaveBeenCalled();`) adjacent with no blank line; the second invocation block is separated correctly.                                                                                                    | Separate the setup and assertion blocks in the second test (or move the precondition into an explicitly spaced block).       |
| F4  | NICE_TO_HAVE / NITPICK | Focused service/proof tests should cover the claimed lifecycle guarantees.                                                        | `createToneService.test.ts` covers lazy creation and sequential idempotency, but not concurrent `start()` deduplication (report claims "deduplicated startup") or rejection recovery; `AudioProof.test.tsx` checks pre-press silence and post-press calls, but not that a rejected service start prevents oscillator construction.                                                                     | Optional: add a concurrent-start case and/or a start-rejection test proving the oscillator is not constructed.               |

## Confirmations

### Deliverables

- **Tone service module:** `$METRO/apps/one/src/app/audio/services/Tone/` contains `createToneService.ts`, `types.ts`, `index.ts`, and `createToneService.test.ts`. `ToneService` is exported from `types.ts` and re-exported through `index.ts`; `createToneService()` and the app singleton `toneService` are exported from the barrel.
- **Owned lifecycle:** `Tone.context.resume()` appears only in `createToneService.ts` inside the lazily invoked `startToneContext()`. `AudioProof.tsx` awaits `toneService.start()` and does not touch `Tone.context`. No Tone import or context resume occurs at module evaluation, service construction, component render, or outside the button handler.
- **Deduplication/readiness:** `createToneService` tracks a Solid signal `isReady`, returns early when ready, and shares an in-flight `startPromise`; failures clear the promise so retry remains possible.
- **Proof preserved:** `AudioProof.tsx` keeps the `Play test tone` button, calls the service only from `handlePlayTestTone`, then creates the unchanged single `Tone.Oscillator(440, 'sine')`, routes `toDestination()`, `start()`, and `stop('+0.2')`. The oscillator is awaited only after service start resolves.
- **Tests:** Existing `AudioProof.test.tsx` still asserts no context resume or oscillator construction before the button press and asserts resume, one 440/sine oscillator, destination routing, start, and stop after press. New service tests cover lazy creation and start idempotency. Tone doubles remain external under `apps/one/src/test/helpers/tone/toneMock.ts`; no real audio is loaded in tests.
- **No audible-output claim:** Report explicitly records no browser smoke check or audible-output claim, consistent with instructions.

### Anti-scope

- Diff touches only 5 files: `AudioProof.tsx` plus the four new Tone service files. No metronome, transport, tempo, time-signature, sampler, scheduling, looping, settings, or Flash behaviour was added; grep of the diff shows only the existing oscillator proof and context lifecycle.
- No dependency or lockfile change: `apps/one/package.json` and lockfile are untouched; `npm ls tone --depth=0` resolves `tone@14.9.17`.
- No general Tone API or Tone internals are exposed beyond `isReady` and `start`.

### Conventions

- Directory module structure, barrel imports (`AudioProof.tsx` imports `./services/Tone`; service test imports `./index`), public type in `types.ts`, one reusable function per file, closure helpers kept local, no `any` or non-null assertions, and `WHEN`-prefixed test names are present.
- No new SCSS is needed because no styled component was added.
- Externalized Tone mock preserved; no local mock/fixture factory added.
- Minor deviation: test setup/assertion spacing in the second service test (F3).

### Verification

- Independently reran from `$METRO/apps/one`: `npm run test:unit -- --run src/app/audio` — PASS (2 files, 3 tests).
- Independently reran from `$METRO`: `npm run ci` — PASS (exit 0; lint, type-check, unit tests, build; only pre-existing LightningCSS `@function` warnings). Working tree remained clean.
- Independently ran `npm ls tone --depth=0` — `tone@14.9.17`; `git diff --check c85ef83..af91a6e` — clean.
- Worker-reported focused-test and CI results are consistent with independent reruns.

### Commit policy

- Exactly one new local commit on `main`: `af91a6ef7ee2c130a08c0c6739b71c1e4b4265bb`, parent `c85ef83`; branch is 9 commits ahead of `origin/main` (`b4d3cd697f8d707b96c453659a7d2bfe2e7f5df1`) and nothing was pushed (`NOPUSH` honored).
- Working tree is clean; commit contains no planning files.
- Subject matches the blueprint exactly, but the blueprint's bullet body is missing (F1).
- Actual changed-file set is complete and limited to application source/tests; report's list omits one barrel file (F2).
