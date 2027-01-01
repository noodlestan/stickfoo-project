# Plan: Update Flash Knowledge

**ID:** `update-flash-knowledge`

**Status:** `DONE`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Capture the complete MVP screen and interaction model.

**Description:** Update the design knowledge after the Flash experience is integrated.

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

Update Metro One design knowledge after the Flash MVP interaction surface is integrated and covered by consolidated tests. This plan records the stable screen structure, component ownership, and interaction model, and captures stable application decisions in an application ADR.

## Scope

### (Scope) Knowledge: Metro One Design and Decisions

**Record:** `$APP/knowledge/design/overview.md`

**Role:** Owns the integrated MVP screen/interaction knowledge and stable application decisions.

**Partial:**

- `path` — `$APP/knowledge/`

**Changes:**

- Update `knowledge/design/overview.md`.
- Update `knowledge/design/components.md`.
- Refine `knowledge/design/ux-mvp.md`.
- Record stable application decisions in `knowledge/adr/application.md` (to be created).

**Operations:**

- Review the implemented Flash surface and consolidated tests before recording decisions.

**Dependencies:**

- Plan: Consolidate Flash Tests (DONE). Knowledge updates must reflect the tested, integrated surface.

## Execution Context

Planning is maintained under `$PROJECT`; implementation evidence comes from `$METRO`/`$APP` and the consolidated Flash tests.

## Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Consolidate Flash Tests (DONE) — `$PROJECT/_backlog/1-done/plan-consolidate-flash-tests/plan.md`
- Plan: Update Playback Knowledge (DONE) — `$PROJECT/_backlog/1-done/plan-update-playback-knowledge/plan.md`

## Required Skills

- `write-plan` — `$WORKSPACE/.agents/skills/write-plan/SKILL.md`
- `render-template` — `$WORKSPACE/.agents/skills/render-template/SKILL.md` (only if rendering from the project template during later refinement)

## Domains

- Plans — `$WORKSPACE/.agents/domains/plans/index.md`
- Work — `$WORKSPACE/.agents/domains/work/index.md`

## Resource Kinds in Scope

- Knowledge — design and ADR records under `$PROJECT/knowledge/`

## Workflows

- Planning Work — `$WORKSPACE/.agents/domains/work/workflows/planning-work/workflow.art`
- Delegating Work — `$WORKSPACE/.agents/domains/work/workflows/delegating-work/workflow.art`
- Executing Work — `$WORKSPACE/.agents/domains/work/workflows/executing-work/workflow.art`

## Workflow Operations

- Planning Work — Contextualizing Work Item, Drafting Work Item, Planning Work Item, Writing Commit Message, Validating Work Item.
- Delegating Work — Validating Delegation, Delegating Instructions, Verifying Delegation Result, Integrating Delegation.
- Executing Work — Preparing Execution, Setting Up, Executing Work Step, Verifying Step, Verifying Completion, Finalizing Execution, Reporting Execution.

## Knowledge

- Design: UX MVP — `$APP/knowledge/design/ux-mvp.md`
- Design: Metro One Components — `$APP/knowledge/design/components.md`
- Design: Metro One Application Structure — `$APP/knowledge/design/overview.md`
- Design: Musical Service Layer — `$APP/knowledge/design/musical-service-layer.md`
- ADR: Metro One Tone.js Playback Services — `$APP/knowledge/adr/tonejs.md` (scheduling superseded)
- ADR: Metro One Application Dependencies — `$APP/knowledge/adr/dependencies.md`
- ADR: Metro One Musical Service Layer — `$APP/knowledge/adr/musical-service-layer.md`

## Items:

| Iteration / Instructions                                                                 | Status |
| ---------------------------------------------------------------------------------------- | ------ |
| Iteration: Update Flash Design Docs `./instructions/update-flash-design-docs.md`         | `DONE` |
| Iteration: Record Application Decisions `./instructions/record-application-decisions.md` | `DONE` |

### Iteration: Update Flash Design Docs

**Id:** `update-flash-design-docs`

**Status:** `DONE`

**Purpose:** Align the three existing design documents with the delivered Flash/settings/service surface.

**Description:** Update `design/overview.md`, `design/components.md`, and `design/ux-mvp.md` in `$APP/knowledge/` so every claim matches the current source and consolidated tests. Docs only; no code changes.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/update-flash-design-docs.md`

**Changes:**

- `design/overview.md` — update Routes/Screens and Settings paragraphs to delivered behaviour (Flash default screen with beat spaces, Beat X of Y text, Playing/Stopped live region, Start/Stop disabled states, Settings dialog with live form); keep the current playback pointer to the musical service layer design.
- `design/components.md` — correct stale entries (SettingsDialog hosts the form, not placeholder content; Tempo synced by Transport effect; Signature denominator now drives scheduling; Transport owns timeline/scheduler/loop; Sampler exposes the `createSampler` factory; Metronome is a timeline consumer with derived state), add missing `Flash` and `BeatSpaces` entries, verify the `AudioProof` entry against the current screen, and update Test Helpers for the transport doubles. Verify every Responsibility/Relationships claim against the cited source file.
- `design/ux-mvp.md` — record implemented input ranges and effects (tempo 30–260 applied live; numerator 1–12; denominator 2/4/8/16 changing beat spacing and loop duration), stop/start behaviour and disabled states, Flash beat-state colours/classes as implemented, and settings application timing (immediate when stopped, next loop while playing).

**Dependencies:**

- None.

#### Commits:

| ID                         | Repository / Checkout / Branch     | Policy   | Hash      | Status      |
| -------------------------- | ---------------------------------- | -------- | --------- | ----------- |
| `update-flash-design-docs` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `0cb14a7` | `COMMITTED` |

##### Commit: `update-flash-design-docs`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
docs(metro-one): Update Flash design knowledge for delivered MVP surface.

- Record screen, settings, and Flash interaction model as delivered.
- Refresh component ownership for the ported musical services.
```

**Green-state commit blueprint:**

- Prettier check passes on touched docs; every path and behavioural claim verifies against current source.
- No code files changed.

### Iteration: Record Application Decisions

**Id:** `record-application-decisions`

**Status:** `DONE`

**Purpose:** Create the application ADR capturing stable app-level decisions evidenced by the integrated implementation.

**Description:** Create `$APP/knowledge/adr/application.md` in the existing ADR format (Status, Context, Decision, Consequences, source roots), keeping audio-layer decisions linked to the musical service layer ADR instead of duplicating them. Docs only.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/record-application-decisions.md`

**Changes:**

- Create `adr/application.md` recording: Solid/Vite app and router structure ownership; `VisualizationScreen` ownership of settings visibility and its `onClose` dismissal sync; settings application semantics (tempo live, signature configured-vs-sounding with next-loop application while playing — pointer to the musical service layer ADR/design); the seeded default one-part song loop; and an index pointer for the beat-one measure-start sample decision owned by Plan: Record MVP Decisions (do not duplicate its detail).
- Add the new ADR to `knowledge/index.md` Decision Records table.

**Dependencies:**

- Iteration: Update Flash Design Docs `update-flash-design-docs`.

#### Commits:

| ID                             | Repository / Checkout / Branch     | Policy   | Hash      | Status      |
| ------------------------------ | ---------------------------------- | -------- | --------- | ----------- |
| `record-application-decisions` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `322f269` | `COMMITTED` |

##### Commit: `record-application-decisions`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
docs(metro-one): Record Metro One application decisions in ADR.

- Capture stable screen and settings decisions evidenced by implementation.
- Index the beat-one sample decision owned by record-mvp-decisions plan.
```

**Green-state commit blueprint:**

- Prettier check passes; ADR links resolve; no code files changed.

## Work

### Next

Plan complete. Next: refine Plan: Record MVP Decisions (Phase 4).

### Blockers

- None.

---

## Operating Instructions

- **Setting Up:** Follow the Metro repository and package setup instructions before running checks.
- **Verifying Completion:** Run the Metro One package lint, type-check, unit tests, and build when code-adjacent verification is needed; ensure updated knowledge paths resolve.
- **Writing Commit Message:** Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.

## Coordination

### Not In Scope

- **New Flash behaviour** — this plan records delivered behaviour; it does not implement UI or playback changes.
- **Playback architecture rewrite** — audio-layer decisions are owned by `knowledge/adr/musical-service-layer.md` (which supersedes the scheduling paragraphs of `adr/tonejs.md`); this plan records application/screen decisions only.
- **MVP cleanup/refactor** — owned by later Phase 4 plans.

### Evidence

- `$APP/knowledge/design/overview.md` describes the integrated Flash screen and interaction flow.
- `$APP/knowledge/design/components.md` names the Flash-era components and their ownership/boundaries.
- `$APP/knowledge/design/ux-mvp.md` reflects the delivered MVP interaction model.
- `$APP/knowledge/adr/application.md` records stable application decisions evidenced by the integrated implementation.

### Findings

- Phase 1 knowledge exists at `$APP/knowledge/` (`overview.md`, `components.md`, `ux-mvp.md`, `adr/tonejs.md`) but predates the Flash surface and the service-layer port; the port added musical-layer design/ADR documents. This plan extends the Phase 1 documents for the delivered Flash/settings surface.
- `knowledge/adr/application.md` does not currently exist and will be created by this plan.

### Decisions

- **Evidence first** — record only behaviour and decisions evidenced by the integrated implementation and consolidated tests.
- **Separate concerns** — keep audio-layer decisions in `adr/musical-service-layer.md` (and its design documents) and record application/screen decisions in `adr/application.md`, linking rather than duplicating.

### Knowledge to Update

- This plan's primary outputs are `$APP/knowledge/design/overview.md`, `$APP/knowledge/design/components.md`, `$APP/knowledge/design/ux-mvp.md`, and `application.md` under `$APP/knowledge/adr/` (to be created).

### Follow Ups

- **Record MVP Decisions** may supply specific accepted behaviour decisions to reflect in UX/ADR knowledge.
- **Update MVP Knowledge** (Phase 4) performs the final post-cleanup knowledge pass.

### Feedback

- None.
