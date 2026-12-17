# Plan: Analyze Studio Sandbox Playback and Visualization POC

**ID:** `analyze-studio-sandbox-poc`

**Status:** `DONE`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Produce an evidence-based research document comparing Studio Sandbox's playback and visualization architecture with Metro One's services and user experience.

**Description:** A single read-only research iteration tracing Studio Sandbox audio services, metronome data and note/accent generation, visualizations, screen controls, tests, and service/UI wiring, then comparing findings with Metro One.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the work-item changes through a series of iterations and commits with detailed instructions.

---

## Path Variables

| Variable         | Resolved Path                              | Purpose                                      |
| ---------------- | ------------------------------------------ | -------------------------------------------- |
| `$WORKSPACE`     | Workspace root                             | Shared workspace resources.                  |
| `$PLANNING_REPO` | `$WORKSPACE/checkouts/stickfoo-project`    | Research-document repository.                |
| `$PROJECT`       | `$PLANNING_REPO/metro/apps/one`            | Metro One planning/research output.          |
| `$CODE`          | `$WORKSPACE/checkouts/stickfoo-metro`      | Metro implementation repository (read-only). |
| `$APP`           | `$CODE/apps/one`                           | Metro One application (read-only).           |
| `$STUDIO`        | `$WORKSPACE/checkouts/studio/apps/sandbox` | Studio Sandbox POC (read-only).              |

## Summary

Analyze Studio Sandbox playback and visualization patterns and compare their behavior, responsibilities, and UX with Metro One. Capture evidence, reusable patterns, differences, risks, recommendations, and open questions in `$PROJECT/knowledge/research/studio-sandbox-playback-visualization-poc.md`.

## Scope

Read-only analysis of Studio Sandbox playback/visualization and a source-backed comparison with Metro One. The only planned output is one research document under `$PROJECT/knowledge/research/`.

### (Scope) Application: Metro One

**Record:** `$APP/package.json`

**Role:** Comparison target for playback services, tests, and UX/audio wiring.

**Partial:**

- `path` — `$APP/`

**Changes:**

- No source changes. Inspect services, tests, and UI/audio wiring needed for comparison.

**Operations:**

- Read-only inspection only.

**Dependencies:**

- None.

### (Scope) Application: Studio Sandbox

**Record:** `$STUDIO/package.json`

**Role:** Read-only POC source for playback and visualization analysis.

**Partial:**

- `path` — `$STUDIO/`

**Changes:**

- No changes. Strictly read-only inspection.

**Operations:**

- Read-only inspection only.

**Dependencies:**

- None.

## Execution Context

Planning and research output live in `$PROJECT`. Metro One comparison reads come from `$APP`. Studio Sandbox analysis reads come from `$STUDIO`. All source inspection is read-only; no application implementation or dependency changes are in scope.

## Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`

## Required Skills

- `write-plan` — `$WORKSPACE/.agents/skills/write-plan/SKILL.md`

## Domains

- Plans — `$WORKSPACE/.agents/domains/plans/index.md`
- Work — `$WORKSPACE/.agents/domains/work/index.md`

## Resource Kinds in Scope

- Application — `$DOMAINS/applications/structures/application.art`

## Workflows

- Planning Work — `$WORKSPACE/.agents/domains/work/workflows/planning-work/workflow.art`
- Delegating Work — `$WORKSPACE/.agents/domains/work/workflows/delegating-work/workflow.art`

## Knowledge

- Design: UX MVP — `$PROJECT/knowledge/design/ux-mvp.md`
- Design: Metro One Application Structure — `$PROJECT/knowledge/design/overview.md`
- Design: Metro One Components — `$PROJECT/knowledge/design/components.md`
- ADR: Metro One Tone.js Playback Services — `$PROJECT/knowledge/adr/tonejs.md`

## Items:

| Iteration / Instructions                                                                | Status |
| --------------------------------------------------------------------------------------- | ------ |
| Iteration: Read-Only Sandbox Playback and Visualization Analysis (inlined in iteration) | `DONE` |

### Iteration: Read-Only Sandbox Playback and Visualization Analysis

**Id:** `read-only-sandbox-playback-visualization-analysis`

**Status:** `DONE`

**Purpose:** Establish an evidence-based understanding of Studio Sandbox playback and visualization architecture and assess its relevance to Metro One without changing either codebase.

**Description:** Trace the Sandbox audio services, types and metronome model, note/accent generation, visualizations, screen controls, tests, and service/UI flow; compare those findings with Metro One and capture a cited research document.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Read Studio Sandbox's Tone, Tempo, Signature, Sampler, Transport, and Metronome services, `src/audio/types.ts`, and the metronome data model. Follow the relevant call paths to establish service responsibilities and data flow.
- Inspect the relevant `$STUDIO` tests and UI/audio wiring; trace `getMetronomeNotes` from its definition through note/accent generation, scheduling, playback state, and visualization updates. Inspect MetroScreen, its controls, `MetronomeLightViz`, and `MetronomeNumbersViz`. Record test coverage and gaps separately from runtime evidence.
- Explicitly exclude `/sources/stackfoo-studio/src/hooks/useMetronome.ts` from Sandbox evidence: it belongs to the separate Stackfoo Studio POC, not `$STUDIO`. Do not conflate the projects or import findings from that POC.
- In `$APP`, inspect the corresponding Metro One services, tests, and UX/audio wiring needed to make a source-backed comparison. Do not infer equivalence from names alone.
- Create exactly `$PROJECT/knowledge/research/studio-sandbox-playback-visualization-poc.md`. Structure it with scope/method, architecture and data-flow findings, service-by-service analysis, note/accent generation and playback, visualization and screen controls, tests, Metro One comparison, reusable patterns, differences, risks, recommendations, and open questions. Cite repository-relative source paths and symbols, adding line ranges where available. Label static evidence, test evidence, runtime assumptions, and unknowns distinctly.
- Verify every material claim against its cited source. Confirm the artifact exists at the required path, covers every named area, clearly distinguishes Sandbox from Stackfoo Studio, and is the only file created or changed by the analysis.
- Keep all inspection of `$STUDIO` and Metro source read-only. Do not edit the milestone, application sources, dependencies, tests, assets, or any other file; do not move files.

**Instructions:**

Execute the Changes listed above as a read-only `agent-architect` analysis (model `opencode-go/gpt-6-luna#medium`). Write only `$PROJECT/knowledge/research/studio-sandbox-playback-visualization-poc.md`.

Before starting:

- Confirm `$STUDIO` and `$APP` are read-only targets for this task; do not run install/build/test commands that mutate them.
- Do not inspect or cite `/sources/stackfoo-studio/src/hooks/useMetronome.ts` as Studio Sandbox evidence.

Validate that:

- The research document exists at `$PROJECT/knowledge/research/studio-sandbox-playback-visualization-poc.md` and cites source paths/symbols (line ranges where available).
- The document covers named services, `src/audio/types.ts` and metronome model, note/accent generation, `MetronomeLightViz`, `MetronomeNumbersViz`, MetroScreen/controls, tests, service/UI wiring, Metro One comparison, reusable patterns, differences, risks, recommendations, and open questions.
- Claims distinguish static evidence, test evidence, runtime assumptions, and unknowns.
- The Sandbox vs Stackfoo Studio `useMetronome.ts` distinction is explicit.

After analysis:

- The analysis agent did not commit or push. The coordinating architect indexed the research artifact and updated the plan and milestone lifecycle records.
- Report evidence (files inspected, artifact path, and confirmation no other files were changed) to the coordinating architect.

**Dependencies:**

#### Commits:

| ID                                                        | Repository / Checkout / Branch               | Policy   | Hash      | Status      |
| --------------------------------------------------------- | -------------------------------------------- | -------- | --------- | ----------- |
| `document-studio-sandbox-playback-visualization-analysis` | Stickfoo Project / `$PLANNING_REPO` / `main` | `NOPUSH` | `525a45e` | `COMMITTED` |

**Message:**

```
plan(metro-one-mvp): Start parallel POC analysis plans.

```

**Files:** The analysis sub-agent wrote only `$PROJECT/knowledge/research/studio-sandbox-playback-visualization-poc.md` and did not commit. Actual commit `525a45e` included both POC research artifacts and initial WORKING plan state, and was pushed despite this plan's NOPUSH policy. The index and completion-state integration is captured in the current uncommitted changes; do not misrepresent the earlier commit as satisfying that complete integration.

## Work

### Next

None. The read-only POC analysis is complete; its research is indexed and integrated into the milestone context.

### Blockers

- None.

---

## Operating Instructions

| Operation | Source | Origin | Overrides | Workflow | Purpose |
| --------- | ------ | ------ | --------- | -------- | ------- |

No workflow operating instructions apply to this read-only research iteration; no source/build/test/commit execution is delegated in this pass.

## Coordination

### Not In Scope

- **Implementation or fixes** — This plan is analysis-only; no Metro or Studio source, test, asset, or dependency changes.
- **Stackfoo Studio `useMetronome.ts` POC** — Separate POC; explicitly excluded from Sandbox evidence.

### Evidence

- **Research artifact** — `$PROJECT/knowledge/research/studio-sandbox-playback-visualization-poc.md` exists and cites inspected code/tests for material claims.
- **Scope coverage** — Document covers named services, `src/audio/types.ts`/metronome model, note/accent generation, both visualizations, MetroScreen/controls, tests, service/UI wiring, and Metro One comparison.
- **Boundary** — Artifact states Sandbox vs Stackfoo Studio distinction and is the only file changed by the research work.

### Findings

- **Sandbox/Stackfoo boundary** — `useMetronome.ts` belongs to Stackfoo Studio POC, not Studio Sandbox; it must not be used as Sandbox evidence.

### Decisions

- **Read-only single artifact** — Analysis is read-only and produces only the named research document.
- **Coordinator-owned integration** — The analysis sub-agent does not commit; the coordinator owns the plan's NOPUSH integration commit.

### Knowledge to Update

- **Knowledge index** — Links to both POC research artifacts.

### Follow Ups

- **Wire playback audible proof** — Downstream plan `$PROJECT/_backlog/4-next/plan-wire-playback-audible-proof/plan.md` consumes this analysis.

### Feedback

- **Commit-scope correction** — Commit `525a45e` included both research artifacts in a pushed roadmap commit despite their NOPUSH contract; verify staged paths and keep future NOPUSH integration commits local.
