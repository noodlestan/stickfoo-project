# Plan: Establish Transport Scheduling

**ID:** `establish-transport-scheduling`

**Status:** `DONE`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Own Tone.js transport lifecycle and beat scheduling for Metro One.

**Description:** Add an app-owned Tone Transport lifecycle and repeating beat-callback API, without metronome composition or UI/state integration.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the plan structure and nested types.

---

## Path Variables

| Variable     | Resolved Path                                               | Purpose                        |
| ------------ | ----------------------------------------------------------- | ------------------------------ |
| `$WORKSPACE` | Workspace root                                              | Shared workspace resources.    |
| `$METRO`     | `$WORKSPACE/checkouts/stickfoo-metro`                       | Implementation repository.     |
| `$APP`       | `$METRO/apps/one`                                           | Metro One application package. |
| `$PROJECT`   | `$WORKSPACE/checkouts/stickfoo-project/plan/metro/apps/one` | Metro One planning scope.      |
| `$STUDIO`    | `$WORKSPACE/checkouts/studio/apps/sandbox`                  | Transport reference sandbox.   |

## Summary

Create the service that schedules beats through Tone Transport.

## Scope

### (Scope) Package: Metro One

**Record:** `$APP/package.json`

**Role:** Beat scheduling service.

**Changes:**

- Add an app-local Transport module at `$APP/src/app/audio/services/Transport/` with a typed `createTransportService()` API.
- Expose `start()`, `stop()`, `scheduleBeat(callback)`, and `unscheduleBeat(id)`. Schedule callbacks on Tone Transport at the quarter-note (`'4n'`) beat interval; pass Tone's scheduled audio time to the callback and return the Tone event id for cancellation.
- Add focused tests with Tone Transport mocked and all mock code externalised under `$APP/src/test/helpers/transport/`.
- Keep this service independent of Tempo, Signature, Sampler, metronome composition, and UI/state services.

**Expected Deliverables:**

- A module-directory Transport service with a public barrel and typed callback/service API.
- Tests covering lifecycle calls, callback registration and delivery, and schedule cancellation using only a mock; no real scheduled audio in CI.
- Passing focused tests and Metro CI, with no dependency, manifest, or lockfile changes.

## Execution Context

Execute from `$METRO/`; application changes are under `$APP/`.

## Context

### Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- The sampler dependency is complete: `$PROJECT/_backlog/1-done/plan-establish-sampler-service/plan.md` — `DONE`

### Required Skills

- `write-plan`

### Knowledge

- Metro repository guide — `$METRO/_guide.md`
- Completed Sampler service plan — `$PROJECT/_backlog/1-done/plan-establish-sampler-service/plan.md`
- Metro One audio service patterns — `$APP/src/app/audio/services/Tone/`, `$APP/src/app/audio/services/Tempo/`, and `$APP/src/app/audio/services/Sampler/`
- Transport sandbox reference — `$STUDIO/src/audio/services/Transport/`
- TypeScript conventions — `$METRO/node_modules/@noodlestan/conventions-typescript/art/index.md`
- TypeScript Testing conventions — `$METRO/node_modules/@noodlestan/conventions-typescript-testing/art/index.md`

## Anti-Scope

- Do not compose metronome behaviour or connect the service to Tempo, Signature, Sampler, or other app services.
- Do not add settings UI, Flash, persistence, playback UI, real scheduled audio in CI, dependencies, or package/lockfile changes.

## Items

| Iteration / Instructions              | Status |
| ------------------------------------- | ------ |
| Iteration: Create transport scheduler | `DONE` |

### Iteration: Create transport scheduler

**Id:** `create-transport-scheduler`

**Status:** `DONE`

**Purpose:** Give Metro One an owned Tone Transport lifecycle and a reusable beat-callback scheduling API.

**Description:** Add a typed app-local service for starting and stopping Tone Transport and registering or cancelling quarter-note callbacks, without metronome composition.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Read the mandatory app patterns and sandbox reference; add `$APP/src/app/audio/services/Transport/` with `createTransportService.ts`, `types.ts`, and `index.ts` (plus `constants.ts` or `private/` helpers only if needed).
- Expose `start(): void`, `stop(): void`, `scheduleBeat(callback): number`, and `unscheduleBeat(id): void` through the public module barrel. `scheduleBeat` registers the callback with `Tone.Transport.scheduleRepeat(callback, '4n')`; `unscheduleBeat` clears the returned Tone event id.
- Add focused tests in `$APP/src/app/audio/services/Transport/createTransportService.test.ts`. Mock Tone Transport using helper(s) externalised under `$APP/src/test/helpers/transport/`; do not declare test doubles in the test file and do not play real scheduled audio.
- Follow one-function-per-file, module-directory, `types.ts`/`constants.ts`/`private/` as needed, barrel imports, and TypeScript Testing conventions.
- Run the focused Transport tests from `$APP`, then `npm run ci` from `$METRO`.
- After both checks pass, create the single planned local `NOPUSH` commit from `$METRO`; do not push.

**Expected Deliverables:**

- An app-local Transport service with typed start/stop and beat-callback scheduling/cancellation APIs, exported through its barrel.
- Focused mocked tests proving service construction is inert, lifecycle methods call Tone Transport, beat callbacks are registered at `'4n'` and receive the scheduled time, and event ids can be cancelled.
- Green focused-test and repository CI evidence, exactly one local commit, and no push.

**High-Level Delegation Outline:**

1. Switch to `agent-worker`, read every item under Mandatory Reading (including linked mandatory reading), work from `$METRO/`, and check `git status --short` before editing.
2. Implement only the Transport service and focused tests/helpers under `$APP/`. Do not modify this plan, other checkouts, dependencies, manifests, or lockfiles.
3. Run focused Transport tests and `npm run ci`. If a required reference cannot be read or a check fails, stop before committing and report a BLOCKER with evidence and working-tree state.
4. After both checks pass, create exactly the single local commit below from `$METRO`, following `NOPUSH`; do not push.
5. Report changed paths, exact verification commands and results, commit hash, confirmation that nothing was pushed, and blockers (`NONE` when clear).

**Dependencies:**

- Establish Sampler Service — `$PROJECT/_backlog/1-done/plan-establish-sampler-service/plan.md` — `DONE`; dependency is satisfied.

**Instructions:**

##### Before starting

Switch to `agent-worker` and work from `$METRO/`. Run `git status --short` before editing. Keep implementation changes within `$APP/`; do not modify this plan, other checkouts, package manifests, dependencies, or lockfiles. If a required reference cannot be read or verification fails, stop before committing and report a BLOCKER with the evidence and working-tree state.

##### Mandatory reading

Read these files before making changes, and follow any mandatory reading linked from them:

- `$METRO/_guide.md` — repository layout, setup, conventions, and verification.
- `$PROJECT/_backlog/1-done/plan-establish-sampler-service/plan.md` — completed dependency and app audio service/test conventions.
- `$APP/package.json` — available scripts and existing Tone dependency; do not modify it.
- `$APP/src/app/audio/services/Tone/index.ts`, `$APP/src/app/audio/services/Tone/createToneService.ts`, `$APP/src/app/audio/services/Tone/types.ts`, and `$APP/src/app/audio/services/Tone/createToneService.test.ts` — app service, barrel, types, and mocked Tone test patterns.
- `$APP/src/app/audio/services/Tempo/index.ts`, `$APP/src/app/audio/services/Tempo/createTempoService.ts`, `$APP/src/app/audio/services/Tempo/types.ts`, and `$APP/src/app/audio/services/Tempo/createTempoService.test.ts` — module and focused test patterns.
- `$APP/src/app/audio/services/Sampler/index.ts`, `$APP/src/app/audio/services/Sampler/createSamplerService.ts`, and `$APP/src/app/audio/services/Sampler/createSamplerService.test.ts` — current completed service and focused test patterns.
- `$APP/src/test/helpers/tone/toneMock.ts` and `$APP/src/test/helpers/sampler/` — existing externalised mock organisation.
- `$STUDIO/src/audio/services/Transport/Transport.ts`, `$STUDIO/src/audio/services/Transport/createTransportSchedule.ts`, `$STUDIO/src/audio/services/Transport/types.ts`, `$STUDIO/src/audio/services/Transport/constants.ts`, and `$STUDIO/src/audio/services/Transport/index.ts` — lifecycle/scheduling reference; adapt only the owned lifecycle and callback scheduling concepts, not sandbox integrations.
- `$METRO/node_modules/@noodlestan/conventions-typescript/art/index.md` and `$METRO/node_modules/@noodlestan/conventions-typescript-testing/art/index.md` — module layout, types, test naming, helper placement, mock naming/headers, and test spacing.

If a required file or linked mandatory reference cannot be read, stop and report a BLOCKER before editing.

##### Goal and implementation steps

Create a reusable Transport service under `$APP/src/app/audio/services/Transport/`. Constructing the service must not start Tone Transport or schedule work. Its typed API must:

- `start(): void` — call `Tone.Transport.start()`.
- `stop(): void` — call `Tone.Transport.stop()`.
- `scheduleBeat(callback): number` — register a repeating callback with `Tone.Transport.scheduleRepeat(callback, '4n')` and return the event id.
- `unscheduleBeat(id): void` — cancel that event with `Tone.Transport.clear(id)`.

The callback receives Tone's scheduled audio time (`number`). Do not start playback from tests or create actual audio; mock Tone Transport and invoke captured mock callbacks directly to assert delivery.

1. Add `$APP/src/app/audio/services/Transport/createTransportService.ts`, `types.ts`, and `index.ts`. Put the reusable factory in its own file, export the public service/callback types through `types.ts`, and expose the factory and public types through the barrel. Add `constants.ts` and/or private helpers only if needed. Import other modules through their barrels; do not deep-import private module files.
2. Keep the service limited to owning the Tone Transport lifecycle and beat callback scheduling/cancellation. Do not initialize a metronome, compose other app services, or add settings, Flash, persistence, or playback UI.
3. Add `$APP/src/app/audio/services/Transport/createTransportService.test.ts`, importing the service through `./index`. Cover inert construction; start and stop calls; scheduling uses `'4n'` and returns the event id; the registered callback receives the scheduled audio time; and unscheduling clears the matching event id.
4. Externalise the Tone Transport double under `$APP/src/test/helpers/transport/` (for example `createToneTransportMock.ts` with a `/** @mocks Tone Transport from \`tone\` */` header, plus a helper barrel if needed). The mock must capture scheduled callbacks and ids without invoking real Tone scheduling/audio. No mocks, fixture factories, or test doubles may be declared in the test file.
5. Follow one-function-per-file, module-directory and barrel-import conventions. Put types in `types.ts`, literal constants in `constants.ts`, and private reusable helpers under `private/` only when needed. Test descriptions start with `WHEN`, `GIVEN`, or `FOR`; separate setup, invocation, and assertions with blank lines.

##### Anti-scope

Do not implement metronome composition, Tempo/Signature/Sampler integration, settings UI, Flash, persistence, playback UI, real scheduled audio in CI, dependency changes, package-manifest changes, or lockfile changes.

##### Verification

- From `$APP/`, run `npm run test:unit -- --run src/app/audio/services/Transport`.
- From `$METRO/`, run `npm run ci`.
- Confirm the barrel exports the typed API; construction is inert; start/stop and schedule/clear calls are verified through the mock; the callback receives its scheduled time; all test doubles are under `$APP/src/test/helpers/transport/`; and there are no out-of-scope integrations or dependency changes.
- Report the exact commands and results. Do not claim real audio playback was tested.

##### Reporting and commit

- If blocked, do not commit. Report the failing command/error, affected paths, checks already completed, and working-tree state.
- After focused tests and `npm run ci` pass, stage only this iteration's implementation and test files and create exactly one local commit from `$METRO` using the exact message and body below. Follow `NOPUSH`; do not push or include unrelated changes.

Exact commit message and body:

```text
build(transport-scheduling): Establish Tone transport and beat scheduling.

- Add a typed service for Tone Transport lifecycle and beat callbacks.
- Cover lifecycle and callback scheduling with focused mocked tests.
```

From `$METRO`, stage only the two implementation directories and create the commit with this exact command sequence:

```bash
git add apps/one/src/app/audio/services/Transport apps/one/src/test/helpers/transport
git commit \
  -m "build(transport-scheduling): Establish Tone transport and beat scheduling." \
  -m "- Add a typed service for Tone Transport lifecycle and beat callbacks." \
  -m "- Cover lifecycle and callback scheduling with focused mocked tests."
```

Do not push.

- Report changed paths, focused-test and CI results, commit hash, confirmation that nothing was pushed, and blockers (`NONE` when clear).

#### Commits

| ID                               | Repository / Checkout / Branch     | Policy   | Hash      | Status      |
| -------------------------------- | ---------------------------------- | -------- | --------- | ----------- |
| `establish-transport-scheduling` | Stickfoo Metro / `$METRO` / branch | `NOPUSH` | `fcd85db` | `COMMITTED` |

##### Commit: `establish-transport-scheduling`

**Repository:** Stickfoo Metro — `$METRO`

**Message:** `build(transport-scheduling): Establish Tone transport and beat scheduling.`

- Add a typed service for Tone Transport lifecycle and beat callbacks.
- Cover lifecycle and callback scheduling with focused mocked tests.

## Work

### Next

None. Downstream Phase 2 plans proceed in milestone order.

### Blockers

None.

## Coordination

### Follow Ups

- [NICE_TO_HAVE] Rename the cancellation argument from `id` to `eventId` in `createTransportService.ts` and `types.ts`.

### Feedback

- Worker reports must include every changed path, including module and test-helper barrels.

## Operating Instructions

- Setting Up — `$METRO/_guide.md`.
- Verifying Completion — `$METRO/_guide.md`.
