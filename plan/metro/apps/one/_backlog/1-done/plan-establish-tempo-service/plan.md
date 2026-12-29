# Plan: Establish Tempo Service

**ID:** `establish-tempo-service`

**Status:** `DONE`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Provide Metro One with an owned, independently testable source of tempo state and BPM validation.

**Description:** Add a focused, reusable tempo service under the app boundary that owns BPM state and applies the sandbox's supported BPM bounds and precision. Keep it independent from Tone transport, scheduling, playback, persistence, and user settings.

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
| `$STUDIO`    | `$WORKSPACE/checkouts/studio/apps/sandbox`                  | Tempo reference sandbox.       |

## Summary

Create the service that owns BPM state and validation.

## Scope

### (Scope) Package: Metro One

**Record:** `$APP/package.json`

**Role:** Tempo state service.

**Changes:**

- Add a reusable tempo service under `$APP` with readable BPM state and an update API.
- Match the sandbox's default, bounds, clamping, and two-decimal precision without copying its Tone transport side effect.
- Add focused tests for initial state, updates, bounds, and precision using existing test conventions.
- Keep all changes within the app; do not change dependencies or manifests.
- Verify through the repository's standard CI command before the single planned commit.

**Expected Deliverables:**

- An app-local tempo service owning BPM state with sandbox-aligned bounds and update behavior.
- Focused automated coverage and green CI evidence.
- No playback, persistence, or UI integration.

## Execution Context

Execute from `$METRO/`; application changes are under `$APP/`.

## Context

### Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Establish Tone Service — `$PROJECT/_backlog/1-done/plan-establish-tone-service/plan.md` — `DONE`

### Required Skills

- `write-plan`

### Knowledge

- Metro repository guide — `$METRO/_guide.md`
- UX MVP — `$PROJECT/knowledge/design/ux-mvp.md`
- Completed Tone service plan — `$PROJECT/_backlog/1-done/plan-establish-tone-service/plan.md`
- Metro One Tone service — `$APP/src/app/audio/services/Tone/`
- Tempo sandbox service — `$STUDIO/src/audio/services/Tempo/`
- TypeScript conventions — `$METRO/node_modules/@noodlestan/conventions-typescript/art/index.md`
- TypeScript Testing conventions — `$METRO/node_modules/@noodlestan/conventions-typescript-testing/art/index.md`

## Anti-Scope

- Do not add transport, scheduling, metronome behavior, audio playback, time-signature state, sampler behavior, Flash, or settings UI.
- Do not add persistence, subscriptions, or cross-application state.
- Do not change dependencies, package manifests, or lockfiles.
- Do not invent BPM limits or rounding behavior; use the supported behavior established by `$STUDIO`.

## Items

| Iteration / Instructions        | Status |
| ------------------------------- | ------ |
| Iteration: Create tempo service | `DONE` |

### Iteration: Create tempo service

**Id:** `create-tempo-service`

**Status:** `DONE`

**Purpose:** Establish one testable owner for Metro One's valid BPM value and updates.

**Description:** Provide Metro One with an independently testable owner for BPM state and updates, matching the sandbox's BPM bounds and precision without binding the service to Tone.js or product-facing controls.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Read the completed Tone service plan, app service conventions, and sandbox Tempo implementation.
- Add a reusable service under `$APP/src/app/audio/services/Tempo/` that owns BPM state, exposes a read accessor and update API, and follows the sandbox's default of `100`, bounds of `30–260`, clamping, and rounding to two decimal places.
- Add focused service tests under `$APP/src/app/audio/services/Tempo/`; put any required mocks or fixture factories under `$APP/src/test/helpers/tempo/`, never in test files.
- Run the focused Tempo tests from `$APP` and `npm run ci` from `$METRO`.
- Create the one planned local commit after verification passes; do not push.

**Expected Deliverables:**

- A reusable app-local tempo service that owns BPM state and matches the reference boundary.
- Focused automated tests and green `npm run ci` evidence.
- A concise report of changed paths, verification results, and any blocker.

**High-Level Delegation Outline:**

1. Switch to `agent-worker`; read all Mandatory Reading and check the working tree from `$METRO`.
2. Implement only the app-local tempo service and focused tests under `$APP`, following the structural conventions and anti-scope below.
3. Run focused Tempo tests from `$APP` and `npm run ci` from `$METRO`; report changed paths, results, and blockers.
4. Create the single planned local commit only after all checks pass; do not push.

**Instructions:**

##### Before starting

Switch to `agent-worker` and work from `$METRO/`. Check `git status --short` before editing. Keep implementation changes within `$APP/`; do not change this plan, other checkouts, package manifests, dependencies, or lockfiles. If a required reference cannot be read or verification fails, stop before committing and report a BLOCKER with evidence and working-tree state.

##### Mandatory reading

Read these files before making changes:

- `$METRO/_guide.md` — setup and repository verification instructions.
- `$PROJECT/knowledge/design/ux-mvp.md` — MVP tempo input context; this plan does not include settings UI.
- `$PROJECT/_backlog/1-done/plan-establish-tone-service/plan.md` — completed dependency and app service decisions.
- `$APP/package.json` — app scripts and existing dependencies; do not modify it.
- `$APP/src/app/audio/services/Tone/index.ts`, `$APP/src/app/audio/services/Tone/createToneService.ts`, `$APP/src/app/audio/services/Tone/types.ts`, and `$APP/src/app/audio/services/Tone/createToneService.test.ts` — app module, service, type, and test conventions.
- `$APP/src/test/helpers/tone/toneMock.ts` — externalized helper pattern.
- `$STUDIO/src/audio/services/Tempo/index.ts`, `$STUDIO/src/audio/services/Tempo/Tempo.ts`, `$STUDIO/src/audio/services/Tempo/constants.ts`, and `$STUDIO/src/audio/services/Tempo/private/store.ts` — reference API, default (`100`), bounds (`30–260`), clamping, two-decimal rounding, and state ownership. Do not copy the `Transport.bpm` side effect.
- `$METRO/node_modules/@noodlestan/conventions-typescript/art/index.md` and `$METRO/node_modules/@noodlestan/conventions-typescript-testing/art/index.md` — follow their linked mandatory reading and applicable filesystem/testing rules.

##### Goal and implementation steps

Provide a reusable Metro One service that owns readable BPM state and updates it according to the sandbox's numeric behavior. Out-of-range numeric BPM values are clamped to `30–260`, then rounded to two decimal places. The reference does not define a reject/throw contract, so do not add one.

1. Add the module under `$APP/src/app/audio/services/Tempo/`. Follow the existing Tone service shape: keep the service factory in its own file, publish the API and public types through `index.ts`, put public types in `types.ts` and literal constants in `constants.ts`; add `private/` helpers only if needed. Expose a readable BPM accessor and an update function (for example, `bpm` and `setBpm`). If the app needs a shared instance, expose it from the barrel in the same manner as the Tone service.
2. Keep BPM state local to the service boundary. Use the existing Solid state conventions as appropriate. Do not import Tone or write to a transport or any playback API.
3. Add focused tests in `$APP/src/app/audio/services/Tempo/createTempoService.test.ts` (or the equivalent test file matching the chosen service filename). Cover the default value, state updates, lower and upper bounds (including out-of-range clamping), and two-decimal rounding. Import the service through its barrel. Test names must start with `WHEN`, `GIVEN`, or `FOR`, and setup, invocation, and assertions must be separated by blank lines.
4. Do not declare mocks, doubles, or fixture factories in test files. If any are needed, externalize them under `$APP/src/test/helpers/tempo/`, group them by provenance, and add the applicable helper header comment. Do not add redundant helpers when these pure state tests need none.
5. Keep to one reusable function per file, directory modules with barrel imports, public types in `types.ts`, constants in `constants.ts`, and private reusable helpers under `private/`. Do not deep-import another module's private files.

##### Anti-scope

Do not implement transport, playback scheduling, a metronome, audio playback, time-signature state, sampler behavior, Flash, settings UI, persistence, subscriptions, or cross-application state. Do not modify dependencies, package manifests, or lockfiles.

##### Verification

- From `$APP/`, run `npm run test:unit -- --run src/app/audio/services/Tempo`.
- From `$METRO/`, run `npm run ci`.
- Confirm the service barrel exposes the intended API, the service owns BPM state, tests cover the reference default/bounds/clamp/precision behavior, and no Tone transport/playback dependency was added.
- Report the exact commands and results; do not claim playback behavior.

##### Reporting and commit

- If blocked, do not commit. Report the failing command/error, affected paths, checks already completed, and working-tree state.
- After the focused tests and `npm run ci` pass, create exactly one local commit from `$METRO` with this exact message and body. Follow `NOPUSH`; do not push or include unrelated changes.

```text
build(tempo-service): Establish validated BPM state.

- Add clamped BPM state with sandbox bounds and focused tests.
- Commit only after `npm run ci` passes; do not push.
```

- Report changed paths, focused-test and CI results, commit hash, confirmation that nothing was pushed, and blockers (`NONE` when clear).

**Dependencies:**

- Establish Tone Service — `$PROJECT/_backlog/1-done/plan-establish-tone-service/plan.md` — `DONE`; dependency is satisfied.

#### Commits

| ID                        | Repository / Checkout / Branch     | Policy   | Hash      | Status      |
| ------------------------- | ---------------------------------- | -------- | --------- | ----------- |
| `establish-tempo-service` | Stickfoo Metro / `$METRO` / branch | `NOPUSH` | `c4c66e2` | `COMMITTED` |

##### Commit: `establish-tempo-service`

**Repository:** Stickfoo Metro — `$METRO`

**Message:** `build(tempo-service): Establish validated BPM state.`

- Add clamped BPM state with sandbox bounds and focused tests.
- Commit only after `npm run ci` passes; do not push.

## Work

### Next

None. Downstream Phase 2 plans proceed in milestone order.

### Blockers

None.

## Coordination

### Follow Ups

None.

### Feedback

None.

## Operating Instructions

- Setting Up — `$METRO/_guide.md`.
- Writing Commit Message — `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.
- Verifying Completion — `$METRO/_guide.md`.
