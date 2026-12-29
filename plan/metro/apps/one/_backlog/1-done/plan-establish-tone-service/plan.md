# Plan: Establish Tone Service

**ID:** `establish-tone-service`

**Status:** `DONE`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Give Metro One one reusable owner for Tone.js context lifecycle and browser audio unlocking.

**Description:** Replace the temporary hello-world proof with a focused Tone service that exposes a clear start/unlock boundary and preserves the verified browser gesture requirement. Reuse the established dependency and sandbox boundary without adding playback features.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the plan structure and nested types.

---

## Path Variables

| Variable             | Resolved Path                                               | Purpose                        |
| -------------------- | ----------------------------------------------------------- | ------------------------------ |
| `$WORKSPACE`         | Workspace root                                              | Shared workspace resources.    |
| `$METRO`             | `$WORKSPACE/checkouts/stickfoo-metro`                       | Implementation repository.     |
| `$APP`               | `$METRO/apps/one`                                           | Metro One application package. |
| `$PROJECT`           | `$WORKSPACE/checkouts/stickfoo-project/plan/metro/apps/one` | Metro One planning scope.      |
| `$STUDIO`            | `$WORKSPACE/checkouts/studio/apps/sandbox`                  | Tone.js reference sandbox.     |
| `$TONE_SERVICE`      | `$APP/src/app/audio/services/Tone`                          | App-local Tone service module. |
| `$TONE_TEST_HELPERS` | `$APP/src/test/helpers/tone`                                | External Tone test doubles.    |

## Summary

Create the service that owns Tone.js context lifecycle and browser audio unlock.

## Scope

### (Scope) Package: Metro One

**Record:** `$APP/package.json`

**Role:** Tone.js context service.

**Changes:**

- Add a local Tone service module under `$APP` with a small, explicit start/unlock API and clear ownership of context lifecycle.
- Move the hello-world proof onto the service at the application boundary, preserving user-gesture unlocking.
- Add focused tests for the service's public behavior and lifecycle using existing conventions.
- Verify through the repository's standard CI command before the single planned commit.

**Expected Deliverables:**

- A reusable Tone service and application-level use of its public API.
- Focused automated coverage for the service boundary and browser-unlock behavior that can be tested without audio hardware.
- No second Tone.js dependency; retain the dependency established by the upstream proof.

## Execution Context

Execute from `$METRO/`; application changes are under `$APP/`.

## Context

### Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Tone.js Audio Hello World — `$PROJECT/_backlog/1-done/plan-tonejs-audio-hello-world/plan.md`

### Required Skills

- `agent-worker` — execute the delegated implementation instructions.

### Knowledge

- Metro repository guide — `$METRO/_guide.md`
- Dependencies ADR — `$PROJECT/knowledge/adr/dependencies.md`
- Tone.js sandbox service — `$STUDIO/src/audio/services/Tone/Tone.ts`
- Tone.js sandbox service barrel and private state — `$STUDIO/src/audio/services/Tone/index.ts`, `$STUDIO/src/audio/services/Tone/private/store.ts`
- Prototype overview — `$PROJECT/knowledge/design/overview.md`
- TypeScript conventions — `$METRO/node_modules/@noodlestan/conventions-typescript/art/index.md`
- TypeScript Testing conventions — `$METRO/node_modules/@noodlestan/conventions-typescript-testing/art/index.md`

## Anti-Scope

- Do not add tempo or time-signature state, metronome behavior, transport/scheduling, samples, looping, or settings UI.
- Do not expose Tone.js internals as a general application-wide audio framework.
- Do not change the dependency established by the hello-world plan unless repository evidence makes that necessary; report such a conflict instead.

## Items

| Iteration / Instructions       | Status |
| ------------------------------ | ------ |
| Iteration: Create Tone service | `DONE` |

### Iteration: Create Tone service

**Id:** `create-tone-service`

**Status:** `DONE`

**Purpose:** Centralize Tone.js startup and context ownership behind one app-local boundary.

**Description:** Extract the proven hello-world behavior into a reusable service, preserve browser user-gesture unlocking, and make lifecycle behavior testable without expanding into playback.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Add a reusable Tone service under `$TONE_SERVICE` that owns `Tone.context` startup/unlock and the minimal lifecycle state needed by the app.
- Wire the existing `$APP/src/app/audio/AudioProof.tsx` through the service's public API. Keep context lifecycle calls out of the component; preserve the real-button-press requirement and the existing short oscillator proof.
- Add focused service and proof tests. Keep Tone mocks external under `$TONE_TEST_HELPERS` and preserve the existing lazy-loading/mock arrangement that allows unit-test resolution without loading real audio.
- Preserve all existing app tests and behavior; do not add or modify the Tone dependency or lockfile.
- Run focused tests and `npm run ci` from `$METRO`.

**Expected Deliverables:**

- One Tone service owning context startup/unlock lifecycle, used by the app's proof boundary.
- Focused service and proof tests that do not require audio hardware, including evidence that Tone is not started before the user gesture.
- Green focused-test and `npm run ci` results, plus a concise completion or blocker report.

**High-Level Delegation Outline:**

1. Switch to `agent-worker`; read the mandatory references and check the working tree before changing files.
2. Work from `$METRO/`. Implement the service, update the existing proof to use its public API, and add focused tests under `$APP/`.
3. Run the focused tests and `npm run ci` from `$METRO/`; report changed paths, results, and blockers.
4. Create exactly the single planned local commit only after all required checks pass. Do not push.

**Instructions:**

##### Before starting

Switch to `agent-worker` and execute from `$METRO/`. Check `git status` before editing. Keep all implementation changes within `$APP/`; do not change this plan or other checkouts. If a required reference cannot be read, or a verification fails, stop before committing and report a BLOCKER with the evidence and working-tree state.

##### Mandatory reading

Read these files before making changes:

- `$METRO/_guide.md` — repository setup and verification instructions.
- `$PROJECT/knowledge/adr/dependencies.md` — approved Tone.js dependency decision.
- `$PROJECT/_backlog/1-done/plan-tonejs-audio-hello-world/plan.md` — completed proof scope, dependency, working user-gesture behavior, and test resolution decisions.
- `$APP/package.json` — current scripts and the existing `tone@^14.9.17` dependency.
- `$APP/src/app/audio/AudioProof.tsx`, `$APP/src/app/audio/AudioProof.test.tsx`, and `$APP/src/app/audio/index.ts` — current proof, assertions, external mock usage, and module exports.
- `$APP/src/test/helpers/tone/toneMock.ts` — existing external Tone test double.
- `$APP/src/app/screens/VisualizationScreen.tsx` and `$APP/src/app.test.tsx` — proof placement and app-level regression coverage.
- `$STUDIO/src/audio/services/Tone/Tone.ts`, `$STUDIO/src/audio/services/Tone/index.ts`, and `$STUDIO/src/audio/services/Tone/private/store.ts` — reference service factory, public barrel, and minimal readiness state. Adapt only the context lifecycle pattern; do not copy playback/transport behavior.
- `$METRO/node_modules/@noodlestan/conventions-typescript/art/index.md` and `$METRO/node_modules/@noodlestan/conventions-typescript-testing/art/index.md` — follow their linked mandatory reading and applicable filesystem/testing rules.

##### Goal and implementation steps

1. Add a reusable module under `$TONE_SERVICE/`, with an `index.ts` barrel and a service implementation file. Use a focused public API (for example, `createToneService()` with `start()`); the service—not `AudioProof`—must own access to `Tone.context` and its unlock/lifecycle state. Keep any necessary private helpers in `private/`; put exported public types in `types.ts`.
2. Preserve lazy Tone loading inside the user-initiated service operation, or retain the existing externalized Vitest mock pattern if the service's import strategy requires it. Do not introduce an eager Tone import that breaks `$APP/src/app.test.tsx` module resolution. The context must not resume during module evaluation, service construction, component render, or any non-gesture path.
3. Update `$APP/src/app/audio/AudioProof.tsx` to call the service only from its existing button handler. Preserve the “Play test tone” control and the single short 440 Hz sine oscillator proof, and ensure the oscillator is reached only after the user-gesture-triggered service start succeeds. The component must not call `Tone.context.resume()` directly.
4. Add focused tests for the service's public unlock/lifecycle behavior and the proof's gesture boundary. Externalize Tone doubles under `$APP/src/test/helpers/tone/`; do not define mock or fixture factories in test files. Follow the existing `vi.mock('tone', () => import(...))` / lazy-loading approach so tests never start real audio.
5. Keep the module structure conventional: one component or reusable function per file, directory modules with `index.ts` barrels, public types in `types.ts`, and private reusable helpers in `private/`. Import through an existing module barrel. Test names start with `WHEN`, `GIVEN`, or `FOR`, and setup, invocation, and assertions are separated by blank lines.
6. Preserve every existing test and app behavior; update existing audio assertions only as needed to reflect the service boundary, without deleting or weakening their user-gesture and oscillator checks. Do not add a Tone dependency or change the lockfile.

##### Anti-scope

Do not implement playback APIs or behavior beyond the existing proof: no tempo, time signature, sampler, transport, scheduling, metronome behavior, looping, settings, or general audio framework. Do not add another Tone dependency.

##### Verification

- From `$APP/`, run the focused audio tests: `npm run test:unit -- --run src/app/audio`.
- From `$METRO/`, run `npm run ci` (lint, type-check, unit tests, and build).
- Confirm the service owns the context resume call, no audio API is invoked before the button press, existing app tests still pass, and the dependency remains the existing `tone@^14.9.17`.
- Do not claim audible output based on headless tests. If a browser smoke check is available, exercise the proof through a real button press and report its result separately.

##### Reporting and commit

- If blocked, do not commit. Report the failing command/error, affected paths, verification already completed, and working-tree state.
- When checks are green, create exactly one local commit using the blueprint below. Follow its `NOPUSH` policy; do not push and do not include unrelated changes.
- Report completion in chat (the instructions are inlined): changed paths, focused-test and CI results, commit hash, confirmation that nothing was pushed, and blockers (`NONE` when clear).

**Dependencies:**

- Tone.js Audio Hello World — `$PROJECT/_backlog/1-done/plan-tonejs-audio-hello-world/plan.md` — `DONE`; dependency is satisfied.

#### Commits

| ID                       | Repository / Checkout / Branch     | Policy   | Hash      | Status      |
| ------------------------ | ---------------------------------- | -------- | --------- | ----------- |
| `establish-tone-service` | Stickfoo Metro / `$METRO` / branch | `NOPUSH` | `e01e46d` | `COMMITTED` |

##### Commit: `establish-tone-service`

**Repository:** Stickfoo Metro — `$METRO`

**Message:** `build(tone-service): Establish owned Tone.js context lifecycle.`

- Extract the proven startup boundary into a tested app-local service.
- Preserve the existing Tone dependency and proof while moving context ownership behind the service.
- Commit only after focused tests and `npm run ci` pass; do not push.

## Work

### Next

None. Downstream Phase 2 plans proceed in milestone order.

### Blockers

None.

## Coordination

### Follow Ups

- Remove or fold the Tone service into a broader audio service boundary when later Phase 2 services land.

### Feedback

- Commit blueprint bodies are part of the exact message; workers must include the bullet lines as authored.

## Operating Instructions

- Setting Up — `$METRO/_guide.md`.
- Verifying Completion — `$METRO/_guide.md`.
