# Critical Review: `create-transport-scheduler` (attempt 1)

**Verdict suggestion:** `INTEGRATE`

**Grade counts:** `MUST` 0 · `SHOULD` 1 · `NITPICK` 0 · `EXTREME_NITPICK` 0

## Findings

| id  | grade                | rule or requirement                               | evidence (file/diff/command)                                                                                                                                                                                   | required change                                          |
| --- | -------------------- | ------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| F1  | RECOMMENDED / SHOULD | Worker report must list changed paths accurately. | `create-transport-scheduler__report.md` lists 4 files, omitting `$APP/src/app/audio/services/Transport/index.ts` and `$APP/src/test/helpers/transport/index.ts`; `git show --name-status fcd85db` shows all 6. | Add both barrel files to the report's changed-file list. |

## Confirmations

### Deliverables

- Typed Transport service exists at `$APP/src/app/audio/services/Transport/` with `createTransportService.ts`, `types.ts`, and `index.ts`; public barrel exports `createTransportService`, `BeatCallback`, and `TransportService`.
- API matches requirements: `start()` calls `Transport.start()`, `stop()` calls `Transport.stop()`, `scheduleBeat(callback)` calls `Transport.scheduleRepeat(callback, '4n')` and returns the event id, `unscheduleBeat(id)` calls `Transport.clear(id)`. Callback receives `scheduledTime: number`.
- Construction is inert: no Tone calls occur in the factory body.
- Focused tests cover inert construction, start/stop, `'4n'` registration with returned id, scheduled-time delivery to the captured callback, and cancellation by id.

### Anti-scope

- No metronome composition, Tempo/Signature/Sampler/UI integration, Flash, persistence, settings, or playback UI added.
- No dependency, manifest, or lockfile changes: `git diff d774882..fcd85db` touches only the 6 new files under `Transport/` and `test/helpers/transport/`.
- Only Tone is mocked (`vi.mock('tone', ...)`); no real scheduled audio or playback runs in tests.

### Conventions

- Module-directory structure with barrel; one factory per file; public types in `types.ts`; no unnecessary `constants.ts` or `private/`.
- Imports use barrels where available; `./types` matches existing service pattern.
- Test doubles are externalised under `$APP/src/test/helpers/transport/` with `createToneTransportMock` factory and `/** @mocks Tone Transport from \`tone\` */` header; no local mocks/fixture factories in the test file.
- Test descriptions use `WHEN`; setup/invocation/assertion blocks are spaced.
- No prior tests removed or modified (49 prior + 5 new = 54 passing).

### Verification

- Re-ran `cd apps/one && npm run test:unit -- --run src/app/audio/services/Transport`: 1 file, 5 tests passed.
- Re-ran `cd $METRO && npm run ci`: lint, type-check, 54 tests across 7 files, and Vite build all passed.
- Metro working tree clean after verification.

### Commit policy

- Exactly one local commit on top of `d774882`: `fcd85db39d726bd987f8393abd2d1690b44ed9e9`.
- Subject exact: `build(transport-scheduling): Establish Tone transport and beat scheduling.`
- Body bullets match the plan text (the blank line between bullets results from the prescribed multi-`-m` command sequence).
- Only the 6 implementation/test files committed; no planning files included.
- `NOPUSH` honoured: local `main` is 13 commits ahead of `origin/main` (`b4d3cd6`), nothing pushed.

## Notes

- Async factory inside `vi.mock('tone', ...)` mirrors the existing completed Sampler test pattern and is required to invoke the helper factory; not flagged.
