# Critical Review: `create-tone-service`

**Plan:** `$PROJECT/_backlog/3-now/plan-establish-tone-service/plan.md`

**Iteration:** `create-tone-service`

**Attempt:** 2

**Worker commit:** `e01e46d5731505f09e95113886d1ce37a1928ae5` (`$METRO`)

## Verdict

**Verdict suggestion:** `INTEGRATE`

**Grade counts:** MUST=0 / SHOULD=0 / NITPICK=0 / EXTREME_NITPICK=0

## Findings

No remaining findings. All four prior findings are resolved.

| id  | prior grade            | status   | evidence (file/diff/command)                                                                                                                                                                                                                                            |
| --- | ---------------------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| F1  | CRITICAL / MUST        | Resolved | `git show -s --format=%B e01e46d` keeps subject `build(tone-service): Establish owned Tone.js context lifecycle.` and contains exactly the three blueprint bullets from `$PROJECT/_backlog/3-now/plan-establish-tone-service/plan.md:190-194` in order, with no extras. |
| F2  | RECOMMENDED / SHOULD   | Resolved | `create-tone-service__report.md:19-25` now lists all five changed files, including `apps/one/src/app/audio/services/Tone/index.ts`, matching `git show --name-status e01e46d`.                                                                                          |
| F3  | RECOMMENDED / SHOULD   | Resolved | `createToneService.test.ts:20-33` separates setup, precondition assertion, invocation, and assertions with blank lines.                                                                                                                                                 |
| F4  | NICE_TO_HAVE / NITPICK | Resolved | `createToneService.test.ts:35-43` adds `WHEN startup is requested concurrently it resumes the context only once` with correctly separated setup/invocation/assertion blocks.                                                                                            |

## Confirmations

### Deliverables

- One Tone service owns `Tone.context.resume()` lifecycle under `apps/one/src/app/audio/services/Tone/`; `AudioProof.tsx` invokes `toneService.start()` only from the existing button handler and preserves the 440 Hz sine oscillator proof.
- Focused service and proof tests pass without audio hardware: `createToneService.test.ts` covers lazy creation, sequential idempotency, and concurrent-start deduplication; `AudioProof.test.tsx` covers pre-press silence and post-press resume/oscillator behavior.

### Anti-scope

- Diff from `c85ef83` to `e01e46d` touches only the five app files (`AudioProof.tsx` plus the four Tone service files). No playback, metronome, transport, tempo, time-signature, sampler, scheduling, looping, settings, or general audio-framework additions.
- No dependency or lockfile change; `npm ls tone --depth=0` resolves the existing `tone@14.9.17`.

### Conventions

- Directory module with barrel, public type in `types.ts`, one reusable function per file, externalized Tone mock under `test/helpers/tone/`, `WHEN`-prefixed test names, and blank-line block separation confirmed.

### Verification

- Independently reran from `$METRO/apps/one`: `npm run test:unit -- --run src/app/audio` — PASS (2 files, 4 tests).
- Independently reran from `$METRO`: `npm run ci` — PASS (exit 0; lint, type-check, unit tests, build; only pre-existing LightningCSS `@function` warnings).
- `git diff --check c85ef83..e01e46d` — clean. Working tree clean after verification.

### Commit policy

- Exactly one local commit since parent `c85ef83`: `e01e46d5731505f09e95113886d1ce37a1928ae5`; amended in place, subject unchanged, body has the three blueprint bullets.
- `origin/main` remains `b4d3cd697f8d707b96c453659a7d2bfe2e7f5df1` (9 commits ahead locally); nothing pushed (`NOPUSH` honored). No planning files in the commit.
