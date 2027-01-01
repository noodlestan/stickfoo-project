# Plan: Update MVP Knowledge

**ID:** `update-mvp-knowledge`

**Status:** `READY`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Make the knowledge base reflect the completed MVP.

**Description:** Consolidate the final application, component, UX, dependency, and Tone.js knowledge.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the work-item changes through a series of iterations and commits with detailed instructions.

---

## Path Variables

| Variable     | Resolved Path                                    | Purpose                                    |
| ------------ | ------------------------------------------------ | ------------------------------------------ |
| `$WORKSPACE` | Workspace root                                   | Shared workspace and verification context. |
| `$PROJECT`   | `checkouts/stickfoo-project/plan/metro/apps/one` | Planning artefacts and product knowledge.  |
| `$METRO`     | `checkouts/stickfoo-metro`                       | Metro implementation repository.           |
| `$APP`       | `$METRO/apps/one`                                | Metro One application package.             |
| `$DOMAINS`   | `$WORKSPACE/.agents/domains`                     | Domain resources directory.                |

## Summary

Final post-cleanup knowledge pass: verify every knowledge document against the completed MVP (application structure, components, UX, dependencies, Tone.js/musical layer, testing), complete or correct what drifted during Phases 3–4, capture any remaining stable decisions in focused ADRs, and update the knowledge index. Docs only; behaviour must not change.

The refinement audit (read-only, evidence in Findings) checked all 13 documents in `$APP/knowledge/` claim by claim against the current source, manifests, `vite.config.ts`, and `lefthook.yml`, resolved all 53 relative links, and re-ran the test suite and `peer:check`. Most MVP content is accurate — UX, workarounds/debt, and the application and musical-layer decisions need no substantive change — but drift is concentrated and load-bearing in places: Phase 1 framing in the index and two design purposes, the unindexed `knowledge/overview.md` with a wrong planning path, a non-existent `getDrawMock` and removed skip-listener/slot-sampler claims, a simplified lefthook/coverage account, and ADRs that are thin (`stack.md`, `dependencies.md`) or present superseded scheduling as current (`tonejs.md`). Three sequential iterations correct the design documents, complete the decision records without a new ADR, then consolidate the index, landing overview, and inherited `$APP/_guide.md` follow-up — one `NOPUSH` commit each, docs only.

## Scope

### (Scope) Knowledge: Metro One MVP

**Record:** `$APP/knowledge/index.md`

**Role:** Owns the consolidated final MVP knowledge base.

**Partial:**

- `path` — `$APP/knowledge/`

**Changes:**

- Complete `knowledge/design/overview.md`.
- Complete `knowledge/design/components.md`.
- Complete `knowledge/adr/application.md`.
- Complete `knowledge/adr/tonejs.md`.
- Capture any remaining stable decisions in focused ADRs.
- Update the knowledge index.
- Correct `knowledge/design/musical-service-layer.md`, `knowledge/design/testing-and-mocking.md`, and the `knowledge/index.md` purpose strings (Iteration: Correct Design Knowledge).
- Verify with no substantive edit expected: `knowledge/design/ux-mvp.md` and `knowledge/design/workarounds-and-technical-debt.md` (Iteration: Correct Design Knowledge).
- Complete `knowledge/adr/stack.md` and `knowledge/adr/dependencies.md`; annotate superseded claims in `knowledge/adr/tonejs.md` (Iteration: Complete Decision Records).
- Correct `knowledge/overview.md`, index every knowledge document, and complete the inherited `$APP/_guide.md` sections (Iteration: Consolidate Knowledge Index).

**Operations:**

- Review the completed MVP surface (code, tests, manifests) before recording decisions.

**Dependencies:**

- Plan: Complete MVP Cleanup (DONE) — knowledge reflects the cleaned final structure.

## Execution Context

Planning is maintained under `$PROJECT`; implementation evidence comes from `$METRO`/`$APP`.

## Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Complete MVP Cleanup (DONE) — `$PROJECT/_backlog/1-done/plan-complete-mvp-cleanup/plan.md`
- Plan: Update Flash Knowledge (DONE) — `$PROJECT/_backlog/1-done/plan-update-flash-knowledge/plan.md`

## Required Skills

- `write-plan` — `$WORKSPACE/.agents/skills/write-plan/SKILL.md`
- `render-template` — `$WORKSPACE/.agents/skills/render-template/SKILL.md` (only if rendering from the project template during later refinement)

## Domains

- Plans — `$DOMAINS/plans/index.md`
- Work — `$DOMAINS/work/index.md`

## Resource Kinds in Scope

- Knowledge — design and ADR records under `$APP/knowledge/`

## Workflows

- Planning Work — `$DOMAINS/work/workflows/planning-work/workflow.art`
- Delegating Work — `$DOMAINS/work/workflows/delegating-work/workflow.art`
- Executing Work — `$DOMAINS/work/workflows/executing-work/workflow.art`

## Workflow Operations

- Planning Work — Contextualizing Work Item, Drafting Work Item, Planning Work Item, Writing Commit Message, Validating Work Item.
- Delegating Work — Validating Delegation, Delegating Instructions, Verifying Delegation Result, Integrating Delegation.
- Executing Work — Preparing Execution, Setting Up, Executing Work Step, Verifying Step, Verifying Completion, Finalizing Execution, Reporting Execution.

## Knowledge

- Knowledge index — `$APP/knowledge/index.md`
- Knowledge overview (landing) — `$APP/knowledge/overview.md`
- Design: Application Structure — `$APP/knowledge/design/overview.md`
- Design: Components — `$APP/knowledge/design/components.md`
- Design: UX MVP — `$APP/knowledge/design/ux-mvp.md`
- Design: Musical Service Layer — `$APP/knowledge/design/musical-service-layer.md`
- Design: Workarounds and Technical Debt — `$APP/knowledge/design/workarounds-and-technical-debt.md`
- Design: Testing and Mocking — `$APP/knowledge/design/testing-and-mocking.md`
- ADRs — `$APP/knowledge/adr/` (`stack.md`, `dependencies.md`, `tonejs.md`, `musical-service-layer.md`, `application.md`)

## Items:

| Iteration / Instructions                                                               | Status  |
| -------------------------------------------------------------------------------------- | ------- |
| Iteration: Correct Design Knowledge `./instructions/correct-design-knowledge.md`       | `READY` |
| Iteration: Complete Decision Records `./instructions/complete-decision-records.md`     | `READY` |
| Iteration: Consolidate Knowledge Index `./instructions/consolidate-knowledge-index.md` | `READY` |

### Iteration: Correct Design Knowledge

**Id:** `correct-design-knowledge`

**Status:** `READY`

**Purpose:** Correct every design-document claim that drifted after the port and cleanup, without rewriting descriptions the audit verified as accurate.

**Description:** The audit found the design set substantively accurate (UX ranges, samples, `--__beats`, service inventories, workarounds W1–W9 and debt D1–D6) but with localized stale claims: Phase 1 purposes in `design/overview.md` and `design/components.md`, a controls summary omitting the `Metro One` heading and start-failure alert, a coverage summary omitting the `src/**/types.ts` exclusion, a verification block omitting the normalized `preview`/`start` scripts and the lefthook/`peer:check` sequence, a non-existent `getDrawMock` helper name, removed skip listeners and slot-sampler compatibility in `design/musical-service-layer.md`, and a simplified lefthook claim plus a volatile exact test count in `design/testing-and-mocking.md`. Correct those sentences in place; `design/ux-mvp.md` and `design/workarounds-and-technical-debt.md` are verify-only in this iteration.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/correct-design-knowledge.md`

**Changes:**

- `$APP/knowledge/design/overview.md` — Purpose: replace `implemented Phase 1 application structure` with completed-MVP framing. In the provider paragraph, record that `UIRootProvider` renders `ThemeStandard` and the system/settings contexts only — no `@no-comply/solid-dev-tools` `DebugStyles` ships in the UI root (evidence: `$APP/src/providers/UIRoot/UIRootProvider.tsx`, `$APP/src/styles/layers.css` `@layer` list, `$APP/vite.config.ts` `optimizeDeps.exclude`, `$APP/package.json`). In **Routes and Screens**, add the `Display` `Metro One` heading and the `Failed to start metronome.` alert to the controls summary (`VisualizationScreen.tsx`). In **Verification**, add the `preview` and composed `start` (`build` then `preview`, `$APP/package.json`) workspace commands and note the `$METRO` lefthook sequence `clean` → `peer:check` → `ci` (`$METRO/lefthook.yml`); keep `test`, `test:ci`, `build`, `dev`, and root `ci`. Align the coverage sentence with `$APP/vite.config.ts`: include `src/app.tsx`, `src/app/**`, `src/providers/**`; exclude tests, `src/test/**`, and `src/**/types.ts`; `src/index.tsx` outside include; no numeric threshold.
- `$APP/knowledge/design/components.md` — Purpose: replace `implemented Phase 1 application components` with completed-MVP framing. In **Test Helpers**, replace the `drawMock`/`getDrawMock` wording with `drawMock` only (evidence: `$APP/src/test/helpers/transport/transportMock.ts:19`; no `getDrawMock` exists in `$APP/src`). No other component or service section changes: the Transport inventory already matches `Transport/types.ts` (no `goTo`, `isLooping`, `onSkip`, or `shouldTrigger`), the Timeline section already matches the post-roll single end measure, and `--__beats` already matches `BeatSpaces.tsx`/`BeatSpaces.module.scss`.
- `$APP/knowledge/design/musical-service-layer.md` — Services table, `Sampler` row: delete `Slot sampler compatibility plus`, leaving the `createSampler({ map })` factory description only (evidence: `$APP/src/app/audio/services/Sampler/types.ts`, `index.ts` export only `createSamplerService`/`samplerService`). **Loop Model**: delete `, and notifies skip listeners` from the `loopStart` handler sequence (evidence: `createTransportService.ts` `handleLoopStart` has no skip listeners; the Transport type exports no `onSkip`).
- `$APP/knowledge/design/testing-and-mocking.md` — Verification bullet: replace the lefthook simplification with the actual sequence — the pre-commit hook runs `npm run clean`, then `npm run peer:check`, then root `npm run ci` (`$METRO/lefthook.yml:7-12`) — and replace the volatile `191 runtime tests` count (verified live at audit time, but a number that rots on the next test change) with a non-numeric suite description, keeping the verified 17-test-file shape. Keep the root-`ci` description (root Prettier plus `turbo run ci` over the sole `@stickfoo/metro-one` workspace, verified against `$METRO/package.json`) and keep the **Coverage facts** section unchanged: it matches `vite.config.ts` include/exclude lists, the `src/**/types.ts` exclusion, no thresholds, and `deferDetachedDialogShow.ts` staying included.
- `$APP/knowledge/design/ux-mvp.md` — verify only, no edit expected: tempo 30–260/default 100/clamp-and-round, numerator 1–12, beat unit 2/4/8/16 spacing, live tempo and stopped/next-loop signature timing, disabled Start/Stop with failure alert, beat-1 `click.wav` replacement with accent velocities and no readiness gate, and Flash colours with `var(--__beats, 4)` all match current code (see Findings). Edit only if the execution re-grep contradicts the audit; otherwise report a blocker instead of broadening scope.
- `$APP/knowledge/design/workarounds-and-technical-debt.md` — verify only, no edit expected: W1–W7 contract pins, W8 citing `@no-comply/standard-ui@0.0.13` (the installed version in `$APP/package.json`, matching the refreshed TODO in `deferDetachedDialogShow.ts`), W9 import-time sampler creation, and D1–D6 — including D6 peer-mandated root dependencies, with `npm run peer:check` passing at audit time. Edit only if the execution re-grep contradicts the audit; otherwise report a blocker instead of broadening scope.

**Dependencies:**

- None.

#### Commits:

| ID                         | Repository / Checkout / Branch     | Policy   | Hash    | Status     |
| -------------------------- | ---------------------------------- | -------- | ------- | ---------- |
| `correct-design-knowledge` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `(TBD)` | `AUTHORED` |

##### Commit: `correct-design-knowledge`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
docs(metro-one): Correct design knowledge for the completed MVP.

- Retire Phase 1 framing; fix `getDrawMock` and skip-listener claims.
- Record normalized scripts, coverage excludes, and lefthook sequence.
```

**Green-state commit blueprint:**

- Prettier check clean on every touched doc; every relative link in `$APP/knowledge/**` and every cited backticked source path resolves.
- `npm run ci` in `$APP` and at `$METRO` pass, unaffected by this docs-only change; `npm run peer:check` at `$METRO` passes.
- Grep of the six design documents returns no `Phase 1` purpose framing, no `getDrawMock`, no `skip listeners`, and no `Slot sampler` claim; no exact `--beats` (non-`__`) property is introduced.

### Iteration: Complete Decision Records

**Id:** `complete-decision-records`

**Status:** `READY`

**Purpose:** Complete the thin stack and dependency ADRs from current manifest evidence, and stop the Tone.js ADR presenting superseded scheduling as current — without creating a new ADR.

**Description:** `adr/stack.md` records only TypeScript and the undecided native wrapper, so the pointer from `adr/application.md` to it for stack detail dead-ends. `adr/dependencies.md` lists four still-adopted decisions but omits the router and solid-contexts runtime dependencies, the app/root tooling groups, the removed `vite-plugin-solid-svg` and `@no-comply/solid-dev-tools`, the D6 peer-mandated root dependencies, and the post-MVP tense of its extraction deferral. `adr/tonejs.md` already marks its scheduling paragraphs superseded in its status line, yet the body still asserts present-tense claims the port falsified (quarter-note repeat, readiness-gated sample fallback, tempo never written to Tone, timeline scheduling not Metro One behaviour). Complete `stack.md` and `dependencies.md` by package and role (exact versions stay in the manifests), annotate or replace those superseded sentences with pointers to the musical service layer ADR/design, define the opaque `signature-push inversion` phrase in `adr/musical-service-layer.md` using the D1 remedy language, and record the no-dev-tools shipment once in `adr/application.md`. No remaining stable decision lacks a home, so no new ADR file is created (see Decisions).

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/complete-decision-records.md`

**Changes:**

- `$APP/knowledge/adr/stack.md` — keep **TypeScript Base** (`Adopted`). Add Adopted decisions, each named by package and role with exact versions left to the manifests: SolidJS + Vite application (`solid-js`, `vite-plugin-solid`, `vite`, SCSS via `sass-embedded` and `vite.config.ts` `additionalData`), routing (`@solidjs/router` owns `/` and `/about` screens), Tone.js audio (`tone`), No Comply UI (`@no-comply/standard-ui` with `@no-comply/solid-contexts`), and testing (`vitest` with `@vitest/coverage-v8` at the root, `jsdom` pragma environments). Add the toolchain decision: Node `^24.0.0` and npm `^11.12.1` from `$METRO/package.json` `engines`/`devEngines`/`packageManager`, with `$APP` aligned on Node `^24.0.0`. Keep **Native Wrapper** at `TBD` (no wrapper dependency exists in either manifest) and reword its rationale from prototype-era research to post-MVP platform research.
- `$APP/knowledge/adr/dependencies.md` — keep the four Adopted decisions. Under runtime dependencies, add `@solidjs/router` and `@no-comply/solid-contexts` alongside `solid-js`, `tone`, and `@no-comply/standard-ui` (evidence: `$APP/package.json` `dependencies`). Record dev/tooling by group: app (`vite-plugin-solid`, `vitest`, `jsdom`, `sass-embedded`, `@noodlestan/conventions-application`) and hoisted root (`turbo`, `prettier`/`@noodlestan/prettier-config`, `eslint`/`@noodlestan/eslint-config`, `typescript`, `vite`, `vitest`/`@vitest/coverage-v8`, `lefthook`, `@noodle-commons/peer` providing `peer:check`, `@noodlestan/conventions-*` knowledge packages, `@types/node`). Record the post-cleanup absences as decisions: `vite-plugin-solid-svg` is not a dependency (no SVG plugin registered in `vite.config.ts`) and `@no-comply/solid-dev-tools` is not shipped (`DebugStyles` not rendered in `UIRootProvider`). Record that `@noodlestan/tsconfig` and `@noodlestan/conventions-unit-tests` stay in the root manifest as peer-mandated `Root TS` dependencies despite having no in-repo references, cross-referencing D6 in `../design/workarounds-and-technical-debt.md`. Amend **No Library Extractions Until MVP**: the deferral continues after MVP completion until the D1 seams are done (explicit entry-point graph construction, Tone transport injection into `createTransportService`), so completion alone does not trigger extraction.
- `$APP/knowledge/adr/tonejs.md` — keep the status line, **Source Roots**, and the service-boundary rationale (separate Tone/Transport/Sampler/Metronome services, `ToneService.start()` awaited before starting, focused Tone doubles). In **Decision**, mark the quarter-note callback, `marks playback active`, sampler readiness fallback (`when that sample is ready; otherwise the ordinary sample`), `does not write that value to Tone.Transport.bpm`, and quarter-note-repeat sentences as superseded present-tense claims and replace them with short pointers to the [musical service layer ADR](musical-service-layer.md) and [musical service layer design](../design/musical-service-layer.md): beat-interval scheduler with window firing, live tempo sync by Transport, denominator-driven spacing and `${div}n` duration, and no readiness gate on the beat-1 sample. In **Consequences**, replace `Timeline-aware scheduling … are not Metro One behavior` with a pointer to the superseding ADR; keep the no-audible-verification consequence and the closing cross-references.
- `$APP/knowledge/adr/musical-service-layer.md` — Consequences only: replace `once the signature-push inversion and transport injection are done` with the D1 remedy terms from `../design/workarounds-and-technical-debt.md` (explicit entry-point graph construction and Tone transport injection into `createTransportService`), so the extraction precondition is defined. The Decision itself is verified accurate and unchanged.
- `$APP/knowledge/adr/application.md` — add one consequence bullet: the provider composition ships `ThemeStandard` only, with no dev-tools UI (`DebugStyles`/`@no-comply/solid-dev-tools` absent from `UIRootProvider`, `vite.config.ts`, and `$APP/package.json`), cross-referencing the stack/dependencies ADRs instead of duplicating their lists. The existing stack pointer now resolves to a complete `stack.md`; the router, settings-visibility, settings-timing, seeded-song, and beat-one decisions are verified accurate and unchanged.

**Dependencies:**

- Iteration: Correct Design Knowledge `correct-design-knowledge` — ADR cross-references use the corrected design terminology and evidence.

#### Commits:

| ID                          | Repository / Checkout / Branch     | Policy   | Hash    | Status     |
| --------------------------- | ---------------------------------- | -------- | ------- | ---------- |
| `complete-decision-records` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `(TBD)` | `AUTHORED` |

##### Commit: `complete-decision-records`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
adr(metro-one): Complete stack, dependency, and Tone.js decision records.

- Expand `stack.md` and `dependencies.md` from current manifests.
- Annotate superseded `tonejs.md` claims; cross-reference D6 peer deps.
```

**Green-state commit blueprint:**

- Prettier check clean on every touched doc; every relative link in `$APP/knowledge/**` resolves, including the `application.md` → `stack.md` pointer.
- `npm run ci` in `$APP` and at `$METRO` pass, unaffected by this docs-only change; `npm run peer:check` at `$METRO` passes (the D6 dependencies it mandates are present).
- Grep of `adr/tonejs.md` returns no unannotated present-tense `quarter-note` repeat, readiness fallback, or `does not write` tempo claim; grep of the ADR set finds no `signature-push inversion` phrase.

### Iteration: Consolidate Knowledge Index

**Id:** `consolidate-knowledge-index`

**Status:** `READY`

**Purpose:** Make the knowledge landing pages a complete, accurate entry to the final MVP knowledge base, and close the inherited app-guide follow-up.

**Description:** `knowledge/index.md` lists 11 of the 13 knowledge documents — `knowledge/overview.md` is unindexed — and repeats the Phase 1 purpose strings corrected in the first iteration. `knowledge/overview.md` itself omits the musical-service-layer and application ADRs from its ADR homes and gives the wrong planning path (`metro/apps/one/` instead of `plan/metro/apps/one/` in the stickfoo-project repository, per `artDependencies` in `$APP/package.json`). `$APP/_guide.md` (21 lines: layout, conventions, planning only) is missing the Recommended Reading, Workflow, Setup, and Verification sections that Plan: Complete MVP Cleanup explicitly deferred to this plan. Consolidate all three landing artefacts last, after the documents they describe are final, and run the closing link/path/Prettier/CI verification pass.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/consolidate-knowledge-index.md`

**Changes:**

- `$APP/knowledge/index.md` — add an entry for `overview.md` (landing page: purpose, knowledge homes, planning-repository pointer). Replace the `Implemented Phase 1 structure…` and `Phase 1 and playback service ownership…` purpose strings with the completed-MVP purposes from the corrected design documents. Verify every `$APP/knowledge/**/*.md` file is listed exactly once (6 design documents, 5 ADRs, `index.md` itself, and `overview.md`) and that all links stay relative.
- `$APP/knowledge/overview.md` — fix the planning artefacts path to `plan/metro/apps/one/` in the stickfoo-project repository (evidence: `$APP/package.json` `artDependencies[].directory`). Expand **Knowledge Homes**: `adr/` covers stack, dependencies, Tone.js, musical service layer, and application decisions; `design/` covers structure, components, UX, musical service layer, workarounds/debt, and testing. Keep the purpose/description header; add no new claims beyond correct homes and paths.
- `$APP/_guide.md` — complete the inherited sections while keeping the existing **Conventions** and **Planning** sections and their resolving `../../` paths unchanged: add **Recommended Reading** (`knowledge/index.md` and `$METRO/_guide.md` via the existing `../../_guide.md` relative path), extend **Package Layout** into a resource layout (`src/` application source, `knowledge/` design and decisions, `public/audio/` samples including `public/audio/metronome/click.wav` and `wood.mp3`), add **Workflow** (Planning Work / Executing Work with planning artefacts in the repository declared by `artDependencies`), **Setup** (`npm ci` at the `$METRO` root, per `$METRO/_guide.md`), and **Verification** (`npm run ci` in `$APP` and at `$METRO`, `npm run peer:check`, and the lefthook `clean` → `peer:check` → `ci` sequence, per `$METRO/lefthook.yml` and `$METRO/package.json` scripts). No script, path, or command may be invented beyond those evidences.
- Closing verification pass, no edit expected unless it fails: resolve every relative markdown link in `$APP/knowledge/**` and `$APP/_guide.md`; confirm every backticked source path exists or is a glob pattern; confirm the index lists each knowledge document exactly once.

**Dependencies:**

- Iteration: Correct Design Knowledge `correct-design-knowledge`; Iteration: Complete Decision Records `complete-decision-records` — the index and landing pages describe their final purpose strings and ADR homes.

#### Commits:

| ID                            | Repository / Checkout / Branch     | Policy   | Hash    | Status     |
| ----------------------------- | ---------------------------------- | -------- | ------- | ---------- |
| `consolidate-knowledge-index` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `(TBD)` | `AUTHORED` |

##### Commit: `consolidate-knowledge-index`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
docs(metro-one): Consolidate knowledge index and app guide.

- Index `overview.md`; fix planning path and ADR homes in landing page.
- Complete `$APP/_guide.md` reading, workflow, setup, and verification.
```

**Green-state commit blueprint:**

- Prettier check clean on `$APP/knowledge/**` and `$APP/_guide.md`; every relative link and cited path resolves; the index lists all 13 knowledge documents exactly once.
- `npm run ci` in `$APP` and at `$METRO` pass, unaffected by this docs-only change; `npm run peer:check` at `$METRO` passes.
- Grep sweep over `$APP/knowledge/**` and `$APP/_guide.md` returns no `Phase 1` purpose framing, no `test:unit`, no `getDrawMock`, no `skip listeners`, no `Slot sampler`, and no exact `--beats` property.

## Work

### Next

Delegate Iteration: Correct Design Knowledge `correct-design-knowledge`, then the remaining `READY` iterations in dependency order (`complete-decision-records`, then `consolidate-knowledge-index`).

### Blockers

- None.

---

## Operating Instructions

- **Setting Up:** Follow the Metro repository and package setup instructions before running checks.
- **Verifying Completion:** Prettier-check touched docs; verify every relative link and cited path resolves; `npm run ci` in `$APP` and at `$METRO` pass unaffected (docs only), with `npm run peer:check` at `$METRO`.
- **Writing Commit Message:** Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.

## Coordination

### Not In Scope

- **New behaviour or features** — this plan records the completed MVP as delivered.
- **Code cleanup** — owned by the preceding Phase 4 plans; documentation corrections only here.

### Evidence

- `knowledge/design/overview.md` and `components.md` describe the completed application, components, and dependencies without stale Phase 1 claims.
- `knowledge/adr/application.md` and `knowledge/adr/tonejs.md` are complete and consistent with the delivered system; remaining stable decisions are captured in the existing focused ADRs (no new ADR — see Decisions).
- `knowledge/index.md` lists every document accurately; all relative links resolve.
- `knowledge/index.md` lists all 13 knowledge documents exactly once, including `knowledge/overview.md`, whose planning path and ADR homes are correct.
- `knowledge/adr/stack.md` and `knowledge/adr/dependencies.md` cover the current manifests (runtime, dev/tooling, removed, and peer-mandated dependencies) without pinning volatile versions; `knowledge/adr/tonejs.md` carries no unannotated superseded present-tense scheduling claims.
- `$APP/_guide.md` carries Recommended Reading, resource layout, Workflow, Setup, and Verification sections matching current scripts and paths; no behaviour or code changes anywhere, and `npm run ci` passes unaffected in `$APP` and at `$METRO`.

### Findings

- Most documents were updated incrementally (port docs, Flash knowledge, architecture alignment, cleanup sweep), so drift is expected to be small and localized — the refinement audit must verify claim by claim rather than assume freshness. Known drift candidates: dependency lists in `adr/dependencies.md` after dependency removals, script/command references after normalization, and service inventories after dead-surface removal.
- Audit (links and paths): all 53 relative markdown links in `$APP/knowledge/**` resolve (script-checked); every backticked source path cited in the knowledge set exists on disk (`apps/one/src/**`, `$APP/src/app/audio/services/*/`, `$APP/src/test/helpers/**`, samples under `public/audio/metronome/`), except glob patterns in `design/testing-and-mocking.md`, which are patterns, not paths. No broken link needs fixing; the final iteration re-resolves links after edits.
- Audit (`knowledge/index.md` and `knowledge/overview.md`, landing pages): the index lists 11 documents and omits `knowledge/overview.md` itself, so only 11 of 13 files are reachable from it; its purpose strings for `design/overview.md` and `design/components.md` still say Phase 1. `overview.md` omits the musical-service-layer and application ADRs from its `adr/` homes and states planning artefacts live at `metro/apps/one/` in stickfoo-project — the path does not exist; the planning root is `plan/metro/apps/one/` (`$APP/package.json` `artDependencies[].directory: "plan/metro/apps/one"`, `$PROJECT` in this plan).
- Audit (`design/overview.md`): beyond the Phase 1 purpose, the entry/provider/router/screen account verifies against `src/app.tsx`, `AppRoot.tsx`, `navigation/Routes.tsx`, and `VisualizationScreen.tsx`, with three gaps: the controls summary omits the `Display` `Metro One` heading and the `Failed to start metronome.` alert (`VisualizationScreen.tsx:56,61-63`); the **Verification** block omits the normalized `preview`/`start` scripts (`start` = `npm run build && npm run preview`, `$APP/package.json:35-37`) and never mentions `peer:check` or the lefthook sequence; and the coverage sentence omits the `src/**/types.ts` exclusion and `src/index.tsx` sitting outside `include` (`$APP/vite.config.ts:24-33`). The provider paragraph is also silent on dev-tools removal: `UIRootProvider.tsx` renders only `ThemeStandard` plus contexts, `layers.css` has no `dev-tools` layer, `vite.config.ts` `optimizeDeps.exclude` has no `solid-dev-tools`, and neither manifest lists it — no document claims otherwise, but the final MVP record should state the absence once.
- Audit (`design/components.md`): the Phase 1 purpose is stale, and **Test Helpers** cites a `getDrawMock` helper that does not exist anywhere in `$APP/src` — the Draw double is `drawMock` only (`$APP/src/test/helpers/transport/transportMock.ts:19-25`, immediate-executing as described). Everything else verifies: `--__beats` matches `BeatSpaces.tsx:26` and `BeatSpaces.module.scss:18`; the Transport section matches the current `Transport/types.ts` (no `goTo`/`isLooping`/`onSkip`/`shouldTrigger` — dead surface already absent from this doc); Timeline matches the single post-roll end measure; Settings ranges and the configured-write/`syncSoundingSignature` account match `SettingsForm.tsx`; the sampler C1/C2 paths match `createMetronomeService.ts:16-17`.
- Audit (`design/ux-mvp.md`): no stale claims found — leave unchanged. Tempo 30–260, default 100, clamp-and-round-to-two-decimals (`Tempo/constants.ts`, `createTempoService.ts:9-14`), numerator 1–12, beat unit 2/4/8/16 with `4 / div` quarter spacing, live tempo vs stopped-immediate/next-loop signature timing, disabled Start/Stop with the failure alert, beat-1 `click.wav` replacing `wood.mp3` with accent velocities 1/0.5 and no readiness gate (`getMetronomeNotes.ts:28-37`), and Flash colours with `clamp(1rem, calc(70vmin / var(--__beats, 4)), 10rem)` all match the code.
- Audit (`design/musical-service-layer.md`): two stale phrases — the Loop Model still says the `loopStart` handler `notifies skip listeners`, but `createTransportService.ts` has no skip listeners and `Transport/types.ts` exports no `onSkip` (dead Transport surface removal); the Services table credits `Sampler` with `Slot sampler compatibility`, but `Sampler/types.ts`/`index.ts` expose only the `createSampler({ map })` factory. The vocabulary, configured-vs-sounding boundaries, scheduler window model, `TRANSPORT_MAX_FIRES_PER_TICK` cap, and `getLoopWindow` pre/post-roll exclusion otherwise verify against `Transport/` and `time/getLoopWindow.ts`.
- Audit (`design/workarounds-and-technical-debt.md`): no stale claims found — leave unchanged. W8 cites `@no-comply/standard-ui@0.0.13`, the installed `$APP` version, matching the TODO in `deferDetachedDialogShow.ts`; `deferDetachedDialogShow()` is still installed by `SettingsDialog.tsx`. D1 seed order and the import-time `setLoopOn(songService.loop().on)` match the service `index.ts` files; D5's loop-subrange claim matches `getLoopWindow` taking only a `TimelineTrack`; D6 is accurate: `@noodlestan/tsconfig@0.2.1` and `@noodlestan/conventions-unit-tests@0.1.0` are in the root manifest with zero references elsewhere (the only tsconfig, `$APP/tsconfig.json`, extends nothing), and `npm run peer:check` passes at `$METRO` today.
- Audit (`design/testing-and-mocking.md`): the coverage facts match `$APP/vite.config.ts` exactly (include `src/app.tsx`/`src/app/**`/`src/providers/**`; exclude tests, `src/test/**`, `src/**/types.ts`; barrels included; `deferDetachedDialogShow.ts` included; no thresholds; output to gitignored `$APP/coverage/`), and every shared driver it names exists under `$APP/src/test/helpers/`. The `191 runtime tests across 17 files` claim is accurate today — re-run at audit time: 17 test files passed, 191 tests passed — but it is a volatile exact count. The lefthook sentence is a simplification: `lefthook.yml` runs `clean`, then `peer:check`, then root `ci`, not the root command alone.
- Audit (`adr/stack.md`): incomplete to the point of a dead pointer. It records only TypeScript (`Adopted`) and the native wrapper (`TBD`), while `adr/application.md:20` sends readers there for stack detail. The delivered stack in the manifests/config is SolidJS + Vite (`vite-plugin-solid`), `@solidjs/router`, Tone.js, `@no-comply/standard-ui` + `@no-comply/solid-contexts`, Vitest/`@vitest/coverage-v8`/`jsdom`, SCSS (`sass-embedded`), and Node `^24.0.0`/npm `^11.12.1` (`$METRO/package.json` `engines`/`devEngines`/`packageManager`; `$APP/package.json` engines aligned to `^24.0.0`). Native-wrapper `TBD` is still correct — no wrapper dependency exists in either manifest — but its prototype-era rationale wording is stale.
- Audit (`adr/dependencies.md`): all four decisions remain adopted, but the record is incomplete against the post-cleanup manifests. Runtime (`$APP/package.json`): `@no-comply/solid-contexts@0.0.12`, `@no-comply/standard-ui@0.0.13`, `@solidjs/router@0.16.1`, `solid-js@1.9.17`, `tone@14.9.17` — the ADR omits the router and solid-contexts. App dev: `vite-plugin-solid`, `vitest`, `jsdom`, `sass-embedded`, `@noodlestan/conventions-application`; root hoisted: `turbo`, `prettier`, `eslint`, `typescript`, `vite`, `vitest`, `@vitest/coverage-v8`, `lefthook`, `@noodle-commons/peer`, `@types/node`, `@noodlestan/conventions-*`, `@noodlestan/prettier-config`, `@noodlestan/tsconfig`, `@noodlestan/conventions-unit-tests`. Removed and absent: `vite-plugin-solid-svg` (no `.svg` consumer, not in `vite.config.ts`) and `@no-comply/solid-dev-tools` (`DebugStyles` no longer rendered). The extraction decision's `until the MVP is complete` tense also needs the D1-seam precondition now that the MVP is complete.
- Audit (`adr/tonejs.md`): the status line correctly supersedes the scheduling paragraphs, but the body still states them as current behaviour: a `repeating quarter-note callback`, the sampler using the measure-start sample `when that sample is ready; otherwise … the ordinary sample`, Tempo `does not write that value to Tone.Transport.bpm`, the denominator leaving Transport on a quarter-note repeat, and timeline-aware scheduling being `not Metro One behavior`. Each is falsified by the ported layer (beat-interval scheduler with tick-window firing, live Transport tempo sync effect, denominator-driven spacing/duration, no readiness gate — see the musical service layer ADR/design). The service-boundary rationale (separate Tone/Signature/Sampler/Transport services, awaited `ToneService.start()`, focused doubles, no audible-output claim) remains in force and stays.
- Audit (`adr/musical-service-layer.md`): the decision and consequences verify against the ported code; the only defect is the undefined phrase `signature-push inversion` — the extraction precondition it gestures at is spelled out in D1 of `../design/workarounds-and-technical-debt.md` (explicit entry-point graph construction and Tone transport injection into `createTransportService`). Decision unchanged; phrase defined.
- Audit (`adr/application.md`): every decision verifies — router-owned screens with `SystemContextProvider` outside `Router` (`src/app.tsx`), settings visibility owned by `VisualizationScreen` with `onClose` sync (`SettingsDialog.tsx`), stopped/next-loop signature semantics via `Transport.syncSoundingSignature()` (`SettingsForm.tsx:20-23`), the seeded one-part `DEFAULT_SONG` (`Song/index.ts:12-46`), and beat-one sample replacement with no readiness gate. Gaps are only the dead stack pointer (fixed by completing `stack.md`) and silence on the no-dev-tools shipment.
- Audit (manifests, scripts, engines, lefthook): root `engines`/`devEngines` pin Node `^24.0.0` and npm `^11.12.1` with `packageManager: npm@11.12.1`; app `engines.node` is `^24.0.0` (normalized from `>=22`). Root scripts: `lint` = Prettier check, `ci` = `ci:root` + `turbo run ci`, `clean` = `turbo run build:clean`, `peer:check` = `commons-peer-cli check`. App scripts: `dev`, `build`, `preview`, `start` (composes `build` + `preview`), `lint` (Prettier + ESLint + `tsc --noEmit`), `test`/`test:ci`/`test:watch`, `ci` = lint + build + `test:ci`. Lefthook pre-commit runs `clean` → `peer:check` → `ci`. No knowledge document states the engines or the `start` composition; overview/testing name the CI chains partially. Grep of `$METRO` (excluding `node_modules`/lockfile) finds no `vite-plugin-solid-svg`, `solid-dev-tools`, or `DebugStyles` in manifests, sources, or configs.
- Audit (`$APP/_guide.md`, inherited follow-up): the app guide is 21 lines with only **Package Layout**, **Conventions**, and **Planning** — no Recommended Reading, Workflow, Setup, or Verification sections. Plan: Complete MVP Cleanup deferred completing those sections to this plan, and the milestone follow-ups name the same sections, so the final iteration completes them from `$METRO/_guide.md`, `$METRO/lefthook.yml`, and `$APP/package.json` evidence.

### Decisions

- **Correct in place, by document group, in three sequential iterations** — design documents first (`correct-design-knowledge`), decision records second (`complete-decision-records`), index/landing/guide last (`consolidate-knowledge-index`), one `NOPUSH` commit each. The inventory justifies the split over a single consolidation commit: 13 documents with accurate bodies but three different correction kinds — design sentences falsified by code changes, ADR completions needing substantive writing against the manifests, and an index that can only be final once both are done — and the commit conventions give design-doc and ADR changes different types (`docs` vs `adr`). Each iteration stays independently green under the same blueprint (Prettier clean, links/paths resolve, `npm run ci` unaffected).
- **No new ADR** — every remaining stable decision has an existing home once the thin ADRs are completed: toolchain and wrapper in `adr/stack.md`, package/role/removal/peer-mandated dependencies in `adr/dependencies.md`, current scheduling in `adr/musical-service-layer.md`, app/screen decisions in `adr/application.md`. The dev-tools and `vite-plugin-solid-svg` absences are recorded there and in the design provider account, not as a new focused ADR; creating one would duplicate `dependencies.md`. If execution finds a stable decision with no home, it stops and reports a blocker instead of inventing a file mid-iteration.
- **`adr/tonejs.md` is annotated, not rewritten** — its status line already supersedes the scheduling paragraphs; the iteration replaces their present-tense falsified sentences (quarter-note repeat, readiness-gated fallback, tempo never written, timeline-not-behaviour) with pointers to the musical service layer ADR/design, and preserves the still-valid service-boundary rationale and historical context. The musical ADR remains the single current scheduling authority.
- **Leave verified-accurate content unchanged** — `design/ux-mvp.md` (all claims verified), `design/workarounds-and-technical-debt.md` W1–W9/D1–D6 including the D6 peer-mandated dependencies (cross-referenced from `adr/dependencies.md`, not moved), the decision bodies of `adr/musical-service-layer.md` and `adr/application.md`, the component/service inventories in `design/components.md` beyond its purpose and Test Helpers name, and every `--__beats` reference (already correct in code and docs). These are verify-only in the relevant iterations; contradiction at execution time is a blocker, not licence to broaden scope.
- **De-pin the volatile test count** — `191 runtime tests across 17 files` was re-verified live at audit time (17 files, 191 tests passed) and is accurate today, but an exact count in durable knowledge rots on the next test change; `design/testing-and-mocking.md` replaces it with a non-numeric suite description. The `17`-file shape and coverage facts stay because they are structural and match `vite.config.ts`.
- **Complete `adr/stack.md` and `adr/dependencies.md` by package and role, without version pins** — exact versions live in `$METRO/package.json` and `$APP/package.json` and churn there; the ADRs name the packages, their groups (runtime, app dev, hoisted root), and the recorded absences (`vite-plugin-solid-svg`, `@no-comply/solid-dev-tools`/`DebugStyles`), plus the D6 peer-mandated pair. **Native Wrapper** stays `TBD` (no wrapper dependency in either manifest) with post-MVP research wording.
- **Include the inherited `$APP/_guide.md` completion in the final iteration** — Plan: Complete MVP Cleanup deferred the guide's Recommended Reading/Workflow/Setup/Verification sections to this plan and the milestone follow-ups name the same sections; the final iteration adds them from manifest/lefthook evidence only, keeping the existing Conventions and Planning sections. The root `$METRO/_guide.md` is out of scope here.
- **Docs only, behaviour unchanged** — no code, manifest, or config edits in any iteration; green state is Prettier-clean touched docs, all relative links and cited paths resolving, and `npm run ci` in `$APP` and at `$METRO` (plus `peer:check`) passing unaffected.

### Knowledge to Update

- This plan's outputs are the `$APP/knowledge/` documents themselves: corrected `design/overview.md`, `design/components.md`, `design/musical-service-layer.md`, and `design/testing-and-mocking.md`; verified-unchanged `design/ux-mvp.md` and `design/workarounds-and-technical-debt.md`; completed `adr/stack.md` and `adr/dependencies.md`; annotated `adr/tonejs.md`; phrase-corrected `adr/musical-service-layer.md`; dev-tools-noted `adr/application.md`.
- `$APP/knowledge/index.md` and `$APP/knowledge/overview.md` — complete index (all 13 documents, no Phase 1 purposes) and correct landing homes/planning path.
- `$APP/_guide.md` — Recommended Reading, resource layout, Workflow, Setup, and Verification sections (inherited follow-up from Plan: Complete MVP Cleanup).

### Follow Ups

- None — this is the final Phase 4 plan; completion closes the milestone.

### Feedback

- None.
