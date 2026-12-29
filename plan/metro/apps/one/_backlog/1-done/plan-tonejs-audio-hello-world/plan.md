# Plan: Tone.js Audio Hello World

**ID:** `tonejs-audio-hello-world`

**Status:** `DONE`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Verify that Metro One can unlock Tone.js from a browser user gesture and produce one minimal oscillator tone before service abstractions are introduced.

**Description:** Add a disposable Tone.js integration proof to Metro One, using the Studio sandbox dependency and unlock pattern, with focused mocked coverage and a browser smoke check. Do not introduce metronome, transport, or service architecture.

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
| `$STUDIO`    | `$WORKSPACE/checkouts/studio/apps/sandbox`                  | Tone.js reference sandbox.     |

## Summary

Establish the smallest safe Tone.js integration point before building audio services.

## Scope

### (Scope) Package: Metro One

**Record:** `$APP/package.json`

**Role:** Audio integration proof.

**Changes:**

- Add `tone@^14.9.17` to `$APP/package.json` dependencies; the `$STUDIO` pin is reference context, not a requirement.
- Add a minimal user-gesture-driven audio proof under `$APP/src/app/audio/`.
- Add focused mocked test coverage and a recorded browser smoke check.
- Preserve all Phase 1 screens, tests, routes, providers, and Settings behaviour, except the one existing button-name list assertion explicitly updated for the new proof control.

**Expected Deliverables:**

- Exact direct `tone@^14.9.17` dependency in `$APP/package.json`.
- One reachable proof control that unlocks `Tone.context` and starts a single oscillator tone only after a user gesture.
- Focused test coverage with mocks/fixtures externalised under `src/test/helpers/{domain}/`.
- Evidence that `npm run ci` and the browser smoke check pass.
- No Tone service, metronome service, transport, tempo, signature, sampler, settings data, or Flash behaviour.

## Execution Context

Execute from `$METRO/`; application changes are under `$APP/`.

## Context

### Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- All Phase 1 plans — `$PROJECT/_backlog/1-done/`

### Required Skills

- `agent-worker` — execute the delegated implementation instructions.
- `render-template` — render the worker report.

### Knowledge

- Metro repository guide — `$METRO/_guide.md`
- UX MVP — `$PROJECT/knowledge/design/ux-mvp.md`
- Dependencies ADR — `$PROJECT/knowledge/adr/dependencies.md`
- Prototype overview — `$PROJECT/knowledge/design/overview.md`
- Tone.js sandbox — `$STUDIO`
- Tone service reference — `$STUDIO/src/audio/services/Tone/Tone.ts`

## Items

| Iteration / Instructions               | Status |
| -------------------------------------- | ------ |
| Iteration: Prove Tone.js audio startup | `DONE` |

### Iteration: Prove Tone.js audio startup

**Id:** `prove-tonejs-audio-startup`

**Status:** `DONE`

**Purpose:** Establish evidence that the browser can unlock Tone.js from Metro One and start one oscillator event.

**Description:** Add a minimal, disposable app-level proof aligned with the Studio sandbox. Keep it isolated from product playback features and make its browser user-gesture requirement explicit.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Add `tone@^14.9.17` to `$APP/package.json` and update the lockfile through the supported package manager.
- Add `$APP/src/app/audio/AudioProof.tsx` (or an equivalent clearly named component module) that renders one No Comply `Button` labelled “Play test tone”.
- On press, call `Tone.context.resume()` and start one short oscillator/synth note. Do not call audio APIs during module evaluation or render.
- Export the proof through an `index.ts` barrel under the audio module and render it from the Visualization screen alongside the existing proof controls.
- Add one focused test that mounts only the audio proof unit, uses an externalised Tone mock under `$APP/src/test/helpers/tone/`, and proves audio APIs are called only after the press.
- Run focused tests, package build, `npm run ci`, and a dev-server smoke check that loads `/` and invokes the proof button without browser exceptions.

**Dependencies:**

- All Phase 1 plans are `DONE`; the Metro implementation checkout contains the proven prototype shell, routes, providers, screens, Settings overlay, About screen, and test setup.

#### Self-contained delegation instructions

1. Switch to `agent-worker` and read `$METRO/_guide.md`, the prototype overview, the dependencies ADR, the UX MVP, and the Tone sandbox references listed above.
2. Work from `$METRO/`. Inspect the current `$APP` manifests, screen composition, test helpers, and scripts before selecting exact paths.
3. Add the exact `tone@^14.9.17` dependency to `$APP/package.json`; do not copy other sandbox dependencies.
4. Implement one user-gesture-driven proof component under `$APP/src/app/audio/`. Keep one component per file, public types in `types.ts` if needed, and barrel exports through `index.ts`. Do not create a Tone service.
5. Render the proof from `VisualizationScreen` without changing the existing heading, Start metronome button, About button, Settings overlay, About route, or provider order. Update only the existing button-name list assertion that enumerates the Visualization screen buttons (currently `src/app.test.tsx:55`) so it includes the new `Play test tone` button in rendered order; keep every other assertion and test unchanged.
6. Follow TypeScript Testing conventions: `WHEN`/`GIVEN`/`FOR` descriptions, setup/act/assert spacing, one unit under test per test file, and mocks/fixtures externalised under `src/test/helpers/{domain}/` with `/** @mocks ... */` or `/** @provides ... */` headers. No local mock or fixture factories in test files.
7. Mock Tone in unit tests using an approach that fits existing conventions: either a global/externalised Vitest mock for `tone`, or a lazy `import('tone')` inside the user-gesture handler. Do not start real audio in CI. Retain all prior tests unchanged except the single button-name list assertion explicitly permitted in step 5. A static top-level `import * as Tone from 'tone'` must not break `src/app.test.tsx` module resolution.
8. Verify: focused unit test, package build, `$METRO` `npm run ci` (including `src/app.test.tsx`), dev-server load of `/`, and invocation of the proof control. Record that audible output cannot be verified in a headless run; manual listening is left to the delegator/user.
9. If any check fails, report a BLOCKER with command, error, affected files, and working-tree state; do not commit.
10. When green, create exactly one local `NOPUSH` commit using the blueprint below. Do not push.
11. Render the report with `$DOMAINS/plans/templates/instructions-report.tart` and write it to `$PROJECT/_backlog/3-now/plan-tonejs-audio-hello-world/instructions/prove-tonejs-audio-startup__report.md`.
12. Report tersely: completion or BLOCKER, commit hash, no-push confirmation, changed files, verification results, and blockers (`NONE` when clear).

#### Commits

| ID                         | Repository / Checkout / Branch     | Policy   | Hash      | Status      |
| -------------------------- | ---------------------------------- | -------- | --------- | ----------- |
| `tonejs-audio-hello-world` | Stickfoo Metro / `$METRO` / branch | `NOPUSH` | `c85ef83` | `COMMITTED` |

##### Commit: `tonejs-audio-hello-world`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
build(tonejs-audio): Prove browser audio unlock and oscillator startup.
```

**Green-state commit blueprint:**

- One commit contains only the Tone.js dependency, proof component/module, focused test setup (including a minimal test-only Tone mock or Vitest setup when used), minimal Visualization wiring, and lockfile update.
- `npm run ci`, focused tests, package build, and browser smoke check are green.
- Prior Phase 1 tests, routes, providers, screens, and Settings behaviour remain intact; the only permitted change to an existing test is the button-name list assertion that includes the new proof control.
- No service abstraction, metronome/transport/tempo/signature/sampler behaviour, Flash, persistence, or unrelated dependency is present.
- The worker reports exact changed files, verification commands/results, commit hash, no-push confirmation, and blockers (`NONE` when clear).

## Work

### Next

Delegate `prove-tonejs-audio-startup` after validation for delegation.

### Blockers

None.

## Coordination

### Not In Scope

- **Tone service** — context lifecycle service belongs to `establish-tone-service`.
- **Metronome playback** — tempo, signature, sampler, transport, start/stop, beat-one sample override, and Flash belong to later Phase 2/3 plans.
- **Settings behaviour** — no BPM or time-signature inputs or persistence.
- **Library extraction** — keep the proof in the application package.

### Evidence

- `npm ls tone --depth=0` resolves `14.9.17` from the exact `^14.9.17` declaration.
- Focused unit test proves `context.resume()` and one oscillator start only after the proof button press.
- `npm run ci` and the dev-server smoke check pass without browser exceptions.

### Findings

- The Studio sandbox uses `Tone.context.resume()` inside a service `start()` method; this plan inlines the same unlock pattern for a one-shot proof only.
- Browser audio cannot be verified by CI; the worker must not claim audible output from a headless run.

### Decisions

- Use `tone@^14.9.17`; the inspected sandbox pin is reference context, not a hard requirement.
- Keep the proof under `$APP/src/app/audio/` with a barrel export and one component per file.
- Keep one iteration and one local `NOPUSH` commit.

### Knowledge to Update

- None.

### Follow Ups

- Capture manual listening evidence when the plan is reviewed by the delegator/user.
- Remove or replace the proof when `establish-tone-service` lands.
- `RECOMMENDED / SHOULD` — Rename the `onPress` handler in `AudioProof.tsx` to `handlePlayTestTonePress` to match the JSX Events naming convention.
- `NICE_TO_HAVE` — Import `AudioProof` through the audio barrel in its focused test instead of the module path.
- `NICE_TO_HAVE` — Assert `oscillatorConstructorMock` is called once so the focused test pins a single oscillator.
- `NICE_TO_HAVE` — Record the exact browser smoke-check command/script and console output alongside the observed result in future reports.

### Feedback

- When a plan adds a UI control to a screen whose tests assert an exact control list, authorise the corresponding minimal assertion update in the instruction instead of requiring every existing test to remain untouched.
- When a dependency breaks Vitest module resolution through a static top-level import, name the sanctioned externalised mock or lazy-import approach in the instructions so workers do not stop at the first CI failure.
- State explicitly whether a reference repository's dependency pin is normative when the plan permits a newer version.

## Operating Instructions

- Setting Up — `$METRO/_guide.md`.
- Verifying Completion — `$METRO/_guide.md`.
- Writing Commit Message — `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.
- Reporting — use `$DOMAINS/plans/templates/instructions-report.tart` when a rendered delegation report is required.
