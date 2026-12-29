# Plan: Establish Signature Service

**ID:** `establish-signature-service`

**Status:** `DONE`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Provide Metro One with an owned, independently testable source of supported time-signature state and validation.

**Description:** Add a focused signature service under the app boundary, supporting the established numerator and denominator values. Keep it independent of tempo scheduling, audio playback, and user settings.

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
| `$STUDIO`    | `$WORKSPACE/checkouts/studio/apps/sandbox`                  | Signature reference sandbox.   |

## Summary

Create the service that owns time-signature state.

## Scope

### (Scope) Package: Metro One

**Record:** `$APP/package.json`

**Role:** Time-signature state service.

**Changes:**

- Add a reusable signature service under `$APP/src/app/audio/services/Signature/` that owns time-signature state and validates integer numerators `1–12` and denominators `2`, `4`, `8`, and `16`.
- Start each service instance at the sandbox reference default of `4/4`. Reject invalid updates without changing the existing state.
- Add focused tests for defaults, valid values, invalid values, and update behavior. Put any test mocks or fixtures under `$APP/src/test/helpers/signature/`, never in test files.
- Keep the service independent from transport, scheduling, playback, metronome behavior, and settings UI. Do not change dependencies or manifests.
- Run focused tests and the repository's standard CI command before the single planned commit.

**Expected Deliverables:**

- An app-local signature service owning validated `4/4`-default time-signature state with the stated supported-value contract.
- Focused automated coverage and green CI evidence.
- No transport, scheduling, playback, metronome, persistence, or UI integration.

## Execution Context

Execute from `$METRO/`; application changes are under `$APP/`.

## Context

### Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Establish Tempo Service — `$PROJECT/_backlog/1-done/plan-establish-tempo-service/plan.md` — `DONE`

### Required Skills

- `write-plan`

### Knowledge

- Metro repository guide — `$METRO/_guide.md`
- UX MVP — `$PROJECT/knowledge/design/ux-mvp.md`
- Completed Tempo service plan — `$PROJECT/_backlog/1-done/plan-establish-tempo-service/plan.md`
- Metro One Tempo and Tone services — `$APP/src/app/audio/services/Tempo/` and `$APP/src/app/audio/services/Tone/`
- Signature sandbox — `$STUDIO/src/audio/services/Signature/`
- TypeScript conventions — `$METRO/node_modules/@noodlestan/conventions-typescript/art/index.md`
- TypeScript Testing conventions — `$METRO/node_modules/@noodlestan/conventions-typescript-testing/art/index.md`

## Anti-Scope

- Do not add transport, scheduling, metronome behavior, settings UI, audio playback, sampler behavior, Flash, persistence, or application-wide state integration.
- Do not connect signature state to tempo, Tone, playback, or other application services.
- Do not change dependencies, package manifests, or lockfiles.
- Do not broaden the supported numerator/denominator values without an upstream requirement.

## Items

| Iteration / Instructions            | Status |
| ----------------------------------- | ------ |
| Iteration: Create signature service | `DONE` |

### Iteration: Create signature service

**Id:** `create-signature-service`

**Status:** `DONE`

**Purpose:** Establish one testable owner for Metro One's supported time-signature value and updates.

**Description:** Establish an independent state service with sandbox-aligned `4/4` defaults, validating Metro One's supported numerator and denominator values and rejecting invalid updates without mutating state.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Add the service module at `$APP/src/app/audio/services/Signature/`, with a factory file, `index.ts` barrel, public `types.ts`, `constants.ts`, and `private/` helpers only if needed.
- Match the established service shape and signature naming (`num`, `div`, `setNum`, `setDiv`, and an atomic `setSignature` update); export the factory, public types, supported-value constants, and a shared service instance through the barrel.
- Validate that the numerator is an integer from `1` through `12` and the denominator is one of `2`, `4`, `8`, or `16`. Invalid individual or combined updates must leave all current state unchanged. Initialize each factory instance to `4/4`.
- Add focused tests under `$APP/src/app/audio/services/Signature/` for the default, valid numerator and denominator values, valid state updates, invalid values (including non-integers and unsupported denominators), and unchanged state after rejected updates. Import the public service API through its barrel.
- Keep mocks, doubles, and fixture factories out of test files. If tests need any, externalize them under `$APP/src/test/helpers/signature/` and use the TypeScript Testing naming and helper-header conventions; do not add redundant helpers for pure state tests.
- Run the focused Signature tests from `$APP`, then `npm run ci` from `$METRO`.

**Expected Deliverables:**

- A reusable, app-local service that owns `4/4`-default signature state and enforces the supported numerator and denominator values.
- Focused automated tests and green `npm run ci` evidence.
- A concise report of changed paths, verification results, and any blocker.

**High-Level Delegation Outline:**

1. Switch to `agent-worker`, read all Mandatory Reading below, work from `$METRO/`, and check `git status --short` before editing.
2. Implement only the app-local Signature service and focused tests described below. Keep all implementation changes under `$APP/`; do not change this plan, other checkouts, dependencies, manifests, or lockfiles.
3. Run the focused Signature tests from `$APP` and `npm run ci` from `$METRO`. If either fails or a required reference cannot be read, stop before committing and report a BLOCKER with evidence and working-tree state.
4. After both checks pass, create exactly the single planned local commit from `$METRO` using the exact message and body below. Follow `NOPUSH`; do not push.
5. Report changed paths, exact verification commands and results, commit hash, confirmation that nothing was pushed, and blockers (`NONE` when clear).

**Instructions:**

##### Before starting

Switch to `agent-worker` and work from `$METRO/`. Check `git status --short` before editing. Keep implementation changes within `$APP/`; do not modify this plan, other checkouts, package manifests, dependencies, or lockfiles. If a required reference cannot be read or verification fails, stop before committing and report a BLOCKER with the evidence and working-tree state.

##### Mandatory reading

Read these files before making changes:

- `$METRO/_guide.md` — repository layout, setup, and verification instructions.
- `$PROJECT/knowledge/design/ux-mvp.md` — MVP input contract: integer numerator `1–12` and denominator `2`, `4`, `8`, or `16`.
- `$PROJECT/_backlog/1-done/plan-establish-tempo-service/plan.md` — completed dependency and app service decisions.
- `$APP/package.json` — test scripts and dependencies; do not modify it.
- `$APP/src/app/audio/services/Tempo/index.ts`, `$APP/src/app/audio/services/Tempo/createTempoService.ts`, `$APP/src/app/audio/services/Tempo/types.ts`, `$APP/src/app/audio/services/Tempo/constants.ts`, and `$APP/src/app/audio/services/Tempo/createTempoService.test.ts` — current state-service, barrel, type, constants, and test patterns.
- `$APP/src/app/audio/services/Tone/index.ts`, `$APP/src/app/audio/services/Tone/createToneService.ts`, and `$APP/src/app/audio/services/Tone/types.ts` — app service module conventions.
- `$STUDIO/src/audio/services/Signature/index.ts`, `$STUDIO/src/audio/services/Signature/Signature.ts`, `$STUDIO/src/audio/services/Signature/constants.ts`, and `$STUDIO/src/audio/services/Signature/private/store.ts` — reference naming, `4/4` defaults, and existing state shape. The UX MVP values above are authoritative; do not copy the sandbox's narrower denominator options or its track/event integration.
- `$METRO/node_modules/@noodlestan/conventions-typescript/art/index.md` and `$METRO/node_modules/@noodlestan/conventions-typescript-testing/art/index.md` — follow their linked reading and applicable filesystem, module, typing, test naming, helper, and spacing rules.

Follow any `::READ` / `:READ` links in these resources. If a required file cannot be read, stop and report a BLOCKER before editing.

##### Goal and implementation steps

Provide a reusable Metro One service that owns the supported time-signature state. Each `createSignatureService()` instance starts at `4/4`. Keep the service API aligned with the sandbox's concise `num` / `div` naming and with Metro One's existing `createTempoService()` module pattern. `setSignature({ num, div })` and the individual setters reject invalid updates without throwing or changing state; a combined signature update is atomic, so an invalid numerator or denominator changes neither value.

1. Add the module under `$APP/src/app/audio/services/Signature/`. Put the service factory in its own file, public API and exports in `index.ts`, public types in `types.ts`, and literal constants in `constants.ts`; add `private/` helpers only when needed. Expose `createSignatureService`, `num`, `div`, `setNum`, `setDiv`, and `setSignature` through the public module. Follow the existing Tempo barrel pattern for the shared `signatureService` instance. Keep each reusable top-level function in its own file and use barrel imports rather than deep imports.
2. Define and use the supported numerator and denominator values in the service boundary: numerators are integers `1–12`; denominators are exactly `2`, `4`, `8`, or `16`. Use the sandbox's `4/4` defaults, but not its event/track APIs. Invalid values must not be clamped, rounded, or partially applied.
3. Add focused tests in `$APP/src/app/audio/services/Signature/createSignatureService.test.ts`. Import service exports through `./index`. Cover the initial `4/4` state; acceptance of supported edge/interior values; valid individual and combined updates; rejection of values outside the numerator bounds, non-integer numerators, and unsupported denominators; and preservation of both values after rejected individual and combined updates. Use fresh service instances for isolated state tests. Test descriptions start with `WHEN`, `GIVEN`, or `FOR`, and separate setup, invocation, and assertions with blank lines.
4. Do not declare mocks, doubles, or fixture factories in test files. If any are required, externalize them under `$APP/src/test/helpers/signature/`, group them by provenance, use `create{Subject}Mock` or `make{Construct}Fixture` names as applicable, and add the `/** @mocks ... */` or `/** @provides ... */` header. These state-only tests should not add helpers unless they are genuinely needed.
5. Keep to one reusable function per file, module directories with barrel imports, public types in `types.ts`, constants in `constants.ts`, and private reusable helpers under `private/`. Do not deep-import another module's private files.

##### Anti-scope

Do not implement transport, scheduling, metronome behavior, settings UI, audio playback, sampler behavior, Flash, persistence, subscriptions, or cross-application state. Do not integrate the signature service with Tempo, Tone, or other application services. Do not modify dependencies, package manifests, or lockfiles.

##### Verification

- From `$APP/`, run `npm run test:unit -- --run src/app/audio/services/Signature`.
- From `$METRO/`, run `npm run ci`.
- Confirm the barrel exposes the intended service API, each service factory owns isolated `4/4`-default state, all allowed values are accepted, invalid updates preserve state, and no out-of-scope integrations or dependency changes were introduced.
- Report the exact commands and results; do not claim playback behavior.

##### Reporting and commit

- If blocked, do not commit. Report the failing command/error, affected paths, checks already completed, and working-tree state.
- After focused tests and `npm run ci` pass, create exactly one local commit from `$METRO` with this exact message and body. Stage only the implementation/test files for this iteration, follow `NOPUSH`, and do not push or include unrelated changes.

```text
build(signature-service): Establish validated time-signature state.

- Add supported signature state and focused validation tests.
- Commit only after `npm run ci` passes; do not push.
```

- Report changed paths, focused-test and CI results, commit hash, confirmation that nothing was pushed, and blockers (`NONE` when clear).

**Dependencies:**

- Establish Tempo Service — `$PROJECT/_backlog/1-done/plan-establish-tempo-service/plan.md` — `DONE`; dependency is satisfied.

#### Commits

| ID                            | Repository / Checkout / Branch     | Policy   | Hash      | Status      |
| ----------------------------- | ---------------------------------- | -------- | --------- | ----------- |
| `establish-signature-service` | Stickfoo Metro / `$METRO` / branch | `NOPUSH` | `d630046` | `COMMITTED` |

##### Commit: `establish-signature-service`

**Repository:** Stickfoo Metro — `$METRO`

**Message:** `build(signature-service): Establish validated time-signature state.`

- Add supported signature state and focused validation tests.
- Commit only after `npm run ci` passes; do not push.

## Work

### Next

None. Downstream Phase 2 plans proceed in milestone order.

### Blockers

None.

## Coordination

### Follow Ups

- [NICE_TO_HAVE] Use `%s` or named cases in the signature validation `it.each` descriptions so fractional cases are labelled unambiguously.

### Feedback

None.

## Operating Instructions

- Setting Up — `$METRO/_guide.md`.
- Verifying Completion — `$METRO/_guide.md`.
