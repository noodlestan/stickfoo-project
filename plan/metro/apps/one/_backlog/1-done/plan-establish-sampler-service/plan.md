# Plan: Establish Sampler Service

**ID:** `establish-sampler-service`

**Status:** `DONE`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Own sample loading and playback for Metro One.

**Description:** Introduce a reusable sampler service adapted from the sandbox, owning ordinary and measure-start sample slots and their loading and playback API without transport scheduling.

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
| `$STUDIO`    | `$WORKSPACE/checkouts/studio/apps/sandbox`                  | Sampler reference sandbox.     |

## Summary

Create the service that owns sample selection and playback.

## Scope

### (Scope) Package: Metro One

**Record:** `$APP/package.json`

**Role:** Sample playback service.

**Changes:**

- Add a reusable sampler service under `$APP/src/app/audio/services/Sampler/` that owns ordinary-beat and measure-start sample slots, sample loading, and playback.
- On a beat-1 playback request, use the loaded measure-start sample instead of the ordinary sample; use the ordinary sample for other beats.
- Add focused unit tests with any mocks or fixtures externalised under `$APP/src/test/helpers/sampler/`.
- Keep sample selection and playback callable directly; do not add transport scheduling or connect the service to other app services.
- Run focused Sampler tests and the repository CI command before the single planned commit.

**Expected Deliverables:**

- An app-local sampler service with a typed API for loading/replacing the two sample slots and requesting playback.
- Beat 1 selects the measure-start sample when loaded; other beats select the ordinary sample. Unavailable sample behavior is covered by the service's loaded/ready contract and tests.
- Focused automated coverage using mocks/fixtures only, plus green `npm run ci` evidence.
- No real audio assets, scheduling, transport, metronome composition, UI, persistence, or dependency changes.

## Execution Context

Execute from `$METRO/`; application changes are under `$APP/`.

## Context

### Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Establish Signature Service — `$PROJECT/_backlog/1-done/plan-establish-signature-service/plan.md` — `DONE`

### Required Skills

- `write-plan`

### Knowledge

- Metro repository guide — `$METRO/_guide.md`
- UX MVP — `$PROJECT/knowledge/design/ux-mvp.md`
- Completed Signature service plan — `$PROJECT/_backlog/1-done/plan-establish-signature-service/plan.md`
- Metro One audio service patterns — `$APP/src/app/audio/services/Tone/`, `$APP/src/app/audio/services/Tempo/`, and `$APP/src/app/audio/services/Signature/`
- Sampler sandbox — `$STUDIO/src/audio/services/Sampler/`
- TypeScript conventions — `$METRO/node_modules/@noodlestan/conventions-typescript/art/index.md`
- TypeScript Testing conventions — `$METRO/node_modules/@noodlestan/conventions-typescript-testing/art/index.md`

## Anti-Scope

- Do not add transport integration, scheduling, a metronome, or beat/measure timing.
- Do not connect the sampler to the app's Tone, Tempo, Signature, or other services; using the existing `tone` package for the sampler implementation is in scope.
- Do not add settings UI, Flash, persistence, or real audio assets.
- Do not change dependencies, package manifests, or lockfiles.

## Items

| Iteration / Instructions          | Status |
| --------------------------------- | ------ |
| Iteration: Create sampler service | `DONE` |

### Iteration: Create sampler service

**Id:** `create-sampler-service`

**Status:** `DONE`

**Purpose:** Give Metro One a reusable owner for loading and playing its ordinary and measure-start samples.

**Description:** Add a typed sampler service with two owned sample slots and direct playback selection, without transport scheduling or metronome composition.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Read the required app patterns and sandbox reference; implement the module at `$APP/src/app/audio/services/Sampler/` with a factory, public barrel, `types.ts`, and `constants.ts` or `private/` helpers only where needed.
- Provide a minimal typed API that owns ordinary-beat and measure-start sample slots, loads or replaces either slot, exposes per-slot readiness, and requests playback directly. A beat-1 request uses the loaded measure-start slot instead of ordinary; if it is not loaded, fall back to the ordinary slot. Other beats use ordinary. An unavailable selected slot is a no-op. Do not schedule playback.
- Add focused tests at `$APP/src/app/audio/services/Sampler/createSamplerService.test.ts`, importing through the module barrel. Mock audio/Tone behavior and externalise all mocks or fixtures under `$APP/src/test/helpers/sampler/`.
- Follow one-function-per-file, module-directory, type/constants, private-helper, and barrel-import conventions, plus the TypeScript Testing naming and spacing conventions.
- Run the focused tests from `$APP`, then `npm run ci` from `$METRO`.
- After both checks pass, create the single planned local `NOPUSH` commit from `$METRO`, then report paths, verification, commit hash, and blockers.

**Expected Deliverables:**

- A reusable app-local sampler service and exported typed API for its two sample slots, loading/readiness, and playback selection.
- Focused tests proving slot loading and playback selection, including measure-start replacement on beat 1, using mocks/fixtures and no real audio assets.
- Green focused-test and repository CI evidence, with exactly one local commit and no push.

**High-Level Delegation Outline:**

1. Switch to `agent-worker`, read every item under Mandatory Reading (including linked mandatory reading), work from `$METRO/`, and check `git status --short` before editing.
2. Implement only the sampler service and focused tests under `$APP/`. Do not modify this plan, other checkouts, dependencies, manifests, or lockfiles.
3. Run the focused tests and `npm run ci`. If a required reference cannot be read or a check fails, stop before committing and report a BLOCKER with evidence and working-tree state.
4. After both checks pass, create exactly the single local commit below from `$METRO`, following `NOPUSH`; do not push.
5. Report changed paths, exact verification commands and results, commit hash, confirmation that nothing was pushed, and blockers (`NONE` when clear).

**Dependencies:**

- Establish Signature Service — `$PROJECT/_backlog/1-done/plan-establish-signature-service/plan.md` — `DONE`; dependency is satisfied.

**Instructions:**

##### Before starting

Switch to `agent-worker` and work from `$METRO/`. Run `git status --short` before editing. Keep implementation changes within `$APP/`; do not modify this plan, other checkouts, package manifests, dependencies, or lockfiles. If a required reference cannot be read or verification fails, stop before committing and report a BLOCKER with the evidence and working-tree state.

##### Mandatory reading

Read these files before making changes, and follow any mandatory reading linked from them:

- `$METRO/_guide.md` — repository layout, setup, and verification.
- `$PROJECT/knowledge/design/ux-mvp.md` — MVP context; this iteration adds sample playback only and must not introduce transport or metronome composition.
- `$PROJECT/_backlog/1-done/plan-establish-signature-service/plan.md` — completed dependency and established app service conventions.
- `$APP/package.json` — available scripts and existing Tone dependency; do not modify it.
- `$APP/src/app/audio/services/Tone/index.ts`, `$APP/src/app/audio/services/Tone/createToneService.ts`, `$APP/src/app/audio/services/Tone/types.ts` — app service module and barrel patterns.
- `$APP/src/app/audio/services/Tempo/index.ts`, `$APP/src/app/audio/services/Tempo/createTempoService.ts`, `$APP/src/app/audio/services/Tempo/types.ts`, `$APP/src/app/audio/services/Tempo/constants.ts`, and `$APP/src/app/audio/services/Tempo/createTempoService.test.ts` — service, types, constants, and test patterns.
- `$APP/src/app/audio/services/Signature/index.ts`, `$APP/src/app/audio/services/Signature/createSignatureService.ts`, `$APP/src/app/audio/services/Signature/types.ts`, and `$APP/src/app/audio/services/Signature/createSignatureService.test.ts` — current module and focused test conventions.
- `$STUDIO/src/audio/services/Sampler/index.ts` and `$STUDIO/src/audio/services/Sampler/Sampler.ts` — reference factory, sample loading/readiness, and playback construction. Adapt only the reusable sampler-service pattern; do not copy unrelated sandbox integration.
- `$METRO/node_modules/@noodlestan/conventions-typescript/art/index.md` and `$METRO/node_modules/@noodlestan/conventions-typescript-testing/art/index.md` — filesystem/module structure, typing, test names, externalised helpers, and test spacing.

If a required file or linked mandatory reference cannot be read, stop and report a BLOCKER before editing.

##### Goal and implementation steps

Create a reusable sampler service under `$APP/src/app/audio/services/Sampler/`. It owns two slots: ordinary beat and measure start. Its typed public API must allow loading/replacing either sample, expose per-slot readiness, and allow playback to be requested directly. When a playback request identifies beat 1 and the measure-start slot is loaded, play that slot instead of the ordinary slot; if the measure-start slot is not loaded, fall back to the ordinary slot. Requests for other beats use the ordinary slot. A request for an unavailable selected slot is a no-op. Do not add timers, transport subscriptions, scheduling, or measure calculation.

1. Create a module directory with the factory in its own file, public exports in `index.ts`, public types in `types.ts`, literal constants in `constants.ts`, and private reusable helpers under `private/` only if needed. Follow the established Tone/Tempo/Signature directory pattern and expose the factory and public API through the barrel.
2. Use the existing audio dependency/reference pattern for sample loading and playback. Keep sample slots owned by each factory-created service instance. Define and document the minimal slot/load/play/readiness API in public types; do not add unrelated APIs or app-level integration.
3. Add focused tests in `$APP/src/app/audio/services/Sampler/createSamplerService.test.ts`, importing the public API through `./index`. Cover independent service instances, loading/replacing both slots, per-slot readiness, ordinary playback, beat-1 selection of the loaded measure-start sample, fallback to ordinary when the measure-start slot is unloaded, ordinary playback on non-beat-1 requests, and a no-op when the selected slot is unavailable.
4. Do not use real audio assets or invoke actual audio output in tests. Put all required mocks and fixtures under `$APP/src/test/helpers/sampler/`, grouped by the module they replace, using `create{Subject}Mock` or `make{Construct}Fixture` names and `/** @mocks ... */` or `/** @provides ... */` headers. Do not declare mocks, doubles, or fixture factories in test files.
5. Keep to one reusable top-level function per file, directory modules with barrel imports, public types in `types.ts`, constants in `constants.ts`, and private reusable helpers in `private/`. Do not deep-import another module's private files. Test descriptions start with `WHEN`, `GIVEN`, or `FOR`, and setup, invocation, and assertions are separated by blank lines.

##### Anti-scope

Do not implement transport scheduling, timers, metronome composition, beat or measure timing, transport subscriptions, settings UI, Flash, persistence, real audio assets, or connections to the app's Tone/Tempo/Signature services. Do not change dependencies, package manifests, or lockfiles.

##### Verification

- From `$APP/`, run `npm run test:unit -- --run src/app/audio/services/Sampler`.
- From `$METRO/`, run `npm run ci`.
- Confirm the service barrel exposes the intended typed API; each factory instance owns its slots; the ordinary sample plays for ordinary beats; the loaded measure-start sample replaces it on beat 1; readiness/unloaded behavior is covered; tests use mocks/fixtures only; and no out-of-scope integrations or dependency changes were introduced.
- Report the exact commands and results; do not claim transport scheduling or real-audio playback verification.

##### Reporting and commit

- If blocked, do not commit. Report the failing command/error, affected paths, checks already completed, and working-tree state.
- After focused tests and `npm run ci` pass, stage only this iteration's implementation and test files and create exactly one local commit from `$METRO` using the exact message and body below. Follow `NOPUSH`; do not push or include unrelated changes.

Exact commit message and body:

```text
build(sampler-service): Establish sample loading and playback.

- Add ordinary and measure-start sample slots with a typed loading and playback API.
- Cover slot loading and playback selection with focused tests.
```

- Report changed paths, focused-test and CI results, commit hash, confirmation that nothing was pushed, and blockers (`NONE` when clear).

#### Commits

| ID                          | Repository / Checkout / Branch     | Policy   | Hash      | Status      |
| --------------------------- | ---------------------------------- | -------- | --------- | ----------- |
| `establish-sampler-service` | Stickfoo Metro / `$METRO` / branch | `NOPUSH` | `d774882` | `COMMITTED` |

##### Commit: `establish-sampler-service`

**Repository:** Stickfoo Metro — `$METRO`

**Message:** `build(sampler-service): Establish sample loading and playback.`

- Add ordinary and measure-start sample slots with a typed loading and playback API.
- Cover slot loading and playback selection with focused tests.

## Work

### Next

None. Downstream Phase 2 plans proceed in milestone order.

### Blockers

None.

## Coordination

### Follow Ups

None.

### Feedback

- Test helper types and setup/act/assert spacing are convention-sensitive; future plans should call them out explicitly.

## Operating Instructions

- Setting Up — `$METRO/_guide.md`.
- Verifying Completion — `$METRO/_guide.md`.
