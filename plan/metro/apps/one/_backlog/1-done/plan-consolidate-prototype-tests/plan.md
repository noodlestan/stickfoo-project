# Plan: Consolidate Prototype Tests

**ID:** `consolidate-prototype-tests`

**Status:** `DONE`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Consolidate the Phase 1 application-shell and screen-interaction test surface.

**Description:** Add one coherent SolidJS/Vitest test surface proving the No Comply Button, default Visualization screen, settings overlay interaction, and About navigation without implementing playback or audio coverage.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the plan structure and nested types.

---

## Path Variables

| Variable     | Resolved Path                                               | Purpose                                 |
| ------------ | ----------------------------------------------------------- | --------------------------------------- |
| `$WORKSPACE` | Workspace root                                              | Workspace containing managed checkouts. |
| `$METRO`     | `$WORKSPACE/checkouts/stickfoo-metro`                       | Implementation repository.              |
| `$APP`       | `$METRO/apps/one`                                           | Metro One implementation package.       |
| `$PROJECT`   | `$WORKSPACE/checkouts/stickfoo-project/plan/metro/apps/one` | Metro One planning scope.               |

## Summary

Produce the Phase 1 baseline test surface for the existing Metro One application shell and screen capabilities. Tests must exercise real rendered UI and established router/provider boundaries, not duplicate or replace feature implementations.

## Scope

### (Scope) Package: Metro One

**Record:** `$APP/package.json`

**Role:** Phase 1 prototype test coverage.

**Changes:**

- Extend the existing SolidJS/Vitest test surface to cover the rendered shell and required Phase 1 interactions.
- Add or adjust only the test-environment setup, test files, and coverage configuration required by the repository conventions.
- Preserve the implementation and dependency boundaries established by the prerequisite plans.

## Execution Context

Execute implementation and verification from `$METRO/`. The planning checkout contains this plan only; actual source and test paths in `$METRO` are authoritative.

## Context

### Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: SolidJS Hello World — `$PROJECT/_backlog/1-done/plan-solidjs-hello-world/plan.md`
- Plan: No Comply UI Hello World — `$PROJECT/_backlog/1-done/plan-no-comply-ui-hello-world/plan.md`
- Plan: Establish Screen Shell — `$PROJECT/_backlog/1-done/plan-establish-screen-shell/plan.md`
- Plan: Add Settings Overlay Shell — `$PROJECT/_backlog/1-done/plan-add-settings-overlay-shell/plan.md`
- Plan: Add About Screen — `$PROJECT/_backlog/1-done/plan-add-about-screen/plan.md`

### Required Skills

- `agent-worker` — execute the delegated implementation instructions.
- `render-template` — render the worker report when required by the delegation workflow.

### Knowledge

- Metro repository guide — `$METRO/_guide.md`
- Metro One planning guide — `$PROJECT/_guide.md`
- UX MVP — `$PROJECT/knowledge/design/ux-mvp.md`
- Vitest dependency set — `$WORKSPACE/checkouts/registry/_records/dependency-sets/vitest.art`
- TypeScript Testing conventions — `$METRO/node_modules/@noodlestan/conventions-typescript-testing/art/index.md` (workspace source: `$WORKSPACE/checkouts/conventions/packages/typescript-testing/art/index.md`)
- Reference helper layout — `$WORKSPACE/checkouts/art-works/cli/workspace/src/test/helpers/`
- Reference single-unit test with externalized mocks and fixtures — `$WORKSPACE/checkouts/art-works/cli/workspace/src/commands/checkouts/runCheckoutsRun.test.ts`
- Existing implementation and test files under `$APP` — inspect these before selecting paths or helpers.
- Existing package scripts and repository CI configuration — inspect these before selecting commands.

## Items

| Iteration / Instructions           | Status |
| ---------------------------------- | ------ |
| Iteration: Test prototype baseline | `DONE` |

### Iteration: Test prototype baseline

**Id:** `test-prototype-baseline`

**Status:** `DONE`

**Purpose:** Prove every Phase 1 shell and navigation capability through stable semantic UI tests and the repository’s standard verification gates.

**Description:** Extend the existing tests in one atomic pass. Preserve earlier assertions while adding exact coverage for SolidJS rendering, the No Comply Button, default Visualization, settings overlay open/close, and the complete Visualization → About → Visualization flow.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Inspect the generated `$APP` source, route composition, provider boundary, screen exports, and existing tests; use actual paths and helpers.
- Preserve and keep green the SolidJS hello-world render assertion and the No Comply Button accessibility assertion.
- Add or consolidate exact Phase 1 tests described below, using semantic roles/names and route/screen evidence instead of snapshots where possible.
- Follow the unit-test conventions for test structure, naming, style, mocks, and fixture helpers; keep all mock and fixture factories in test-helper directories, never in test files.
- Add only the minimal DOM/test setup or coverage configuration required by existing conventions.
- Verify focused tests, coverage, package build, dev-server smoke checks, and repository CI.

**Dependencies:**

- Plan: Scaffold Metro One — `$PROJECT/_backlog/1-done/plan-scaffold-metro-one/plan.md` — must be `DONE`.
- Plan: Install Metro One Conventions — `$PROJECT/_backlog/1-done/plan-install-metro-one-conventions/plan.md` — must be `DONE`.
- Plan: SolidJS Hello World — `$PROJECT/_backlog/1-done/plan-solidjs-hello-world/plan.md` — must be `DONE`.
- Plan: No Comply UI Hello World — `$PROJECT/_backlog/1-done/plan-no-comply-ui-hello-world/plan.md` — must be `DONE`.
- Plan: Establish Screen Shell — `$PROJECT/_backlog/1-done/plan-establish-screen-shell/plan.md` — must be `DONE`.
- Plan: Add Settings Overlay Shell — `$PROJECT/_backlog/1-done/plan-add-settings-overlay-shell/plan.md` — must be `DONE`.
- Plan: Add About Screen — `$PROJECT/_backlog/1-done/plan-add-about-screen/plan.md` — must be `DONE`.
- The implementation checkout must contain the completed provider/root, Visualization, settings shell, About route/screen, and their prior focused tests. If any gate is not `DONE` or the expected surface is absent, report a blocker before changing files.

#### Self-contained delegation instructions

1. Switch to `agent-worker` before changing implementation files. Read the Metro guide, Metro One planning guide, the unit-test convention index and its mocking, naming, structure, style, and TypeScript-override references, the reference helper layout and single-unit test, plus all prerequisite plan records listed above.
2. From `$METRO`, run `npm ci` only when setup is needed. Confirm every dependency plan is `DONE`; stop with a blocker and no implementation changes if a gate is unresolved.
3. Inspect `$APP` and identify the existing test bootstrap, test-helper root, root/provider composition, route declarations, `VisualizationScreen`, settings trigger/dialog, About trigger/route/return control, package scripts, and coverage command. Do not assume paths from this plan.
4. Preserve all earlier SolidJS heading and No Comply Button tests. If they are co-located, extend the file; do not duplicate or weaken assertions. Keep exactly one unit under test per test file: extend an existing file only with cases for its own unit, and add a new file only when a new unit needs coverage. Do not create one omnibus test file for the whole shell.
5. Deliver the following coverage, with stable accessible names taken from the implementation:

   **SolidJS render surface**
   - Mount the real application/root boundary through the existing test entry.
   - Assert the existing stable semantic `h1` and its text.
   - Assert the root/provider composition mounts without a missing-context or router error.

   **No Comply Button**
   - Assert exactly one expected proof Button by role and accessible name.
   - Keep this assertion focused on rendering/accessibility; do not test unrelated Standard UI internals.

   **Visualization**
   - Start at the default route `/`.
   - Assert exactly one Visualization screen/root by its stable semantic role/name.
   - Assert the default route remains Visualization and no alternate visualization mode is introduced by the test setup.

   **Settings overlay**
   - Assert the Visualization screen initially exposes its single Settings trigger and no Settings dialog.
   - Activate the trigger and assert exactly one accessible Settings dialog/overlay and its stable placeholder/editing boundary.
   - Activate the established close/cancel/discard affordance.
   - Assert the dialog is absent again and the underlying Visualization screen is available.
   - Do not assert BPM, time signature, persistence, audio, or playback state.

   **About navigation**
   - From `/`, activate the accessible Visualization About control and assert navigation to `/about`.
   - Assert exactly one About screen and its stable accessible heading/content.
   - Activate the About return control and assert navigation back to `/`.
   - Assert Visualization is restored and the provider/router boundary remains mounted.
   - Preserve the settings-shell assertions; do not open settings as part of the About flow unless the existing test helper requires cleanup.

6. Use isolated render/navigation setup per test or reset the router/location and DOM between tests so test order cannot hide failures. Mock only browser APIs required by the existing environment; do not mock away the application provider, router, or screen. Declare no mock or fixture factories inside test files: place object mocks in `create{Subject}Mock.ts` under the package’s `test/helpers/{subject}/` with a `/** @mocks ... */` header, plain-data fixtures in `make{Construct}Fixture.ts` with a `/** @provides ... */` header, and import them into each test. Name inline function mocks `{functionName}Mock` and `vi.spyOn` spies `{functionName}Spy`; group related function mocks in a `mocks` object and read them as `mocks.{functionName}`. Prefer static imports over async imports in `vi.mock()` blocks. Start test descriptions with `WHEN`, `GIVEN`, or `FOR`, and separate setup, invocation, and assertion blocks with empty lines. Restore spies and release any temporary resources in cleanup hooks (for example `vi.restoreAllMocks()` in `afterEach`). Inline object/array literals in calls and `vi.fn()` or fixture-factory calls inside literals are allowed by the unit-test TypeScript overrides; do not fight those test idioms.
7. Configure coverage through the repository’s existing Vitest/convention mechanism. Do not invent a second test runner. The coverage run must include the Phase 1 application source and produce the repository’s standard report format. Do not claim a numeric threshold unless the existing convention/configuration defines one; report the actual summary.
8. Run the exact focused command provided by the existing package scripts/conventions (for example the package’s `test:unit` alias with `--run`), then the exact coverage command. Also run `npm run build`, smoke-check the dev server at `/` and `/about`, and run `npm run ci` from `$METRO`.
9. Review the final diff. It may contain only test files, named helper files under the package’s test-helper directories, and minimal test setup/coverage configuration needed for this iteration. Do not modify product source, routes, providers, package dependencies, lockfiles, planning files, shared libraries, or generated reports unless a test-environment fix is strictly required and explicitly reported.
10. If any test, coverage, build, smoke check, or CI command fails and cannot be fixed within test scope, report a blocker with command, error, affected file, and working-tree state; do not commit.
11. When all gates are green, create exactly one local `NOPUSH` commit using the blueprint below. Do not push or create a second commit. Report all evidence and blockers (`NONE` when clear).

**Acceptance deliverables:**

- Existing SolidJS heading assertion remains green.
- Existing No Comply Button role/name assertion remains green.
- Default `/` route renders exactly one Visualization surface.
- Settings interaction proves closed → open → closed, with accessible trigger/dialog/close evidence.
- About interaction proves `/` → `/about` → `/`, with accessible entry, heading, and return evidence.
- Focused test and coverage commands pass, with the actual coverage summary recorded.
- Package build, `/` and `/about` smoke checks, and `$METRO` `npm run ci` pass.

#### Commits

| ID                            | Repository / Checkout / Branch            | Policy   | Hash      | Status      |
| ----------------------------- | ----------------------------------------- | -------- | --------- | ----------- |
| `consolidate-prototype-tests` | Stickfoo Metro / `$METRO` / worker branch | `NOPUSH` | `36cfc99` | `COMMITTED` |

##### Commit: `consolidate-prototype-tests`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
test(metro-one): Consolidate prototype screen coverage.
```

**Green-state commit blueprint:**

- One commit contains only the Phase 1 test additions/updates and strictly necessary test-environment or coverage configuration.
- SolidJS, No Comply Button, Visualization, settings overlay, and About navigation acceptance deliverables all pass.
- Prior tests remain intact; no implementation behavior is changed.
- Focused tests, coverage, package build, `/` and `/about` smoke checks, and `$METRO` `npm run ci` are green.
- The worker reports the complete changed-file list, exact commands/results, coverage summary, route/dialog evidence, commit hash, and explicit confirmation that nothing was pushed.

## Work

### Next

None. Downstream Phase 1 plans proceed in milestone order.

### Blockers

None.

### Anti-scope

- **Playback/audio** — no Tone.js, audio context, sampler, tempo, signature, scheduling, Start/Stop, beat-state, or Flash playback coverage. Those belong to Phase 2/3 plans.
- **Settings behavior** — no BPM or time-signature inputs, validation, persistence, service state, or applying settings; test only the Phase 1 shell’s visibility interaction.
- **Product implementation** — do not change screens, routes, providers, UI components, or application behavior to make tests pass.
- **Scaffold/conventions** — do not recreate or replace HTML, browser mount, Vite/TypeScript configuration, test bootstrap, package scripts, or convention packages.
- **Reference migration** — do not copy No Comply demo tests, providers, routes, styles, or unrelated dependencies.
- **Local test doubles** — no mock or fixture factories declared inside test files, no local copies of shared helpers, and no mocked application provider, router, screen, or No Comply component.
- **Test infrastructure expansion** — do not add a second runner, broad integration framework, arbitrary coverage thresholds, snapshots where semantic assertions suffice, or unrelated browser automation.
- **Later navigation/features** — no alternate visualization modes, deep links, persistence, settings/About redesign, or MVP cleanup.
- **Repository scope** — no planning-file, shared-library, dependency, lockfile, generated-artifact, or unrelated package changes.

### Findings

- The current implementation manifest exposes `test: vitest`; the completed convention plan is expected to add the repository’s standard test aliases and CI wiring. The worker must use the actual scripts after the dependency gate is satisfied.
- The prerequisite plans define the stable acceptance boundaries: `/` is Visualization, settings is a shell-only local interaction, and `/about` returns to `/`.
- The planning checkout has no implementation source; test paths, accessible names, and helper APIs must be discovered in `$METRO`.
- Phase 1 test coverage must stop at UI rendering and navigation. Playback/audio coverage is explicitly a later concern.
- The unit-test conventions permit heavily mocked and fixture-backed tests when helpers are externalised under `test/helpers/{domain}/` and each test file targets one unit; mock complexity is not a reason to weaken coverage.

### Decisions

- Keep one iteration and one commit so the baseline suite, coverage configuration, and verification evidence are atomic.
- Use semantic roles, accessible names, route assertions, and visible screen boundaries as the primary contract; avoid brittle snapshots.
- Preserve earlier proof tests and consolidate around the existing test bootstrap rather than replacing it.
- Treat the prerequisite implementation plans as hard dependency gates, not assumptions.
- Do not impose a numeric coverage threshold unless repository conventions already define one.
- Externalise every mock and fixture as a named, documented helper in `test/helpers/{domain}/`, keep one unit under test per file, and follow the convention naming, style, and cleanup rules instead of declaring local doubles.

### Evidence

- Focused tests identify the existing `h1` and No Comply Button.
- Tests prove Visualization defaulting, settings closed/open/closed, and About `/` → `/about` → `/`.
- Coverage command passes and its actual summary is reported.
- Package build, both dev-server smoke routes, and `$METRO` `npm run ci` pass.

### Reporting

The worker report must include:

- `DONE` or `BLOCKER` outcome;
- local commit hash, or explicit confirmation that no commit was made; and explicit confirmation that nothing was pushed;
- complete changed-file list;
- exact focused test, coverage, build, `/` smoke, `/about` smoke, and CI commands with pass/fail results;
- actual coverage summary and any configured threshold;
- evidence for SolidJS heading, No Comply Button, Visualization default, settings closed/open/closed, and both About navigation directions;
- confirmation that no product source, dependency, lockfile, playback/audio coverage, or unrelated files changed;
- blockers and follow-ups, using `NONE` when clear.

### Follow Ups

- [NICE_TO_HAVE] Assert the proof Button through an explicit accessible-name/role query rather than tag and text filtering.
- [NICE_TO_HAVE] Split the render, Button, and Visualization assertions into separate cases for tighter failure localisation.

### Feedback

- Generated coverage output must be excluded from package formatting before CI is claimed green.

## Operating Instructions

- Setting Up — `$METRO/_guide.md`.
- Verifying Completion — `$METRO/_guide.md`.
- Writing Commit Message — `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.
- Reporting — use `$DOMAINS/plans/templates/instructions-report.tart` when a rendered delegation report is required.
