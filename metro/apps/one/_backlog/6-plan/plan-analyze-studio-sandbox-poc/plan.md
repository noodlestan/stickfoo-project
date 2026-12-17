# Plan: Analyze Studio Sandbox Playback and Visualization POC

**ID:** `analyze-studio-sandbox-poc`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Produce an evidence-based research document comparing Studio Sandbox's playback and visualization architecture with Metro One's services and user experience.

**Description:** A single read-only research iteration tracing Studio Sandbox audio services, metronome data and note/accent generation, visualizations, screen controls, tests, and service/UI wiring, then comparing findings with Metro One.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the work-item changes through a series of iterations and commits with detailed instructions.

---

## Summary

Analyze Studio Sandbox playback and visualization patterns and compare their behavior, responsibilities, and UX with Metro One. Capture evidence, reusable patterns, differences, risks, recommendations, and open questions in `$PROJECT/knowledge/research/studio-sandbox-playback-visualization-poc.md`.

**Paths:**

- `$PROJECT` — Metro One project planning and research output.
- `$APP` — Metro One application implementation to compare.
- `$STUDIO` — Studio Sandbox POC; access is strictly read-only.

**Scope:**

- Trace the Studio Sandbox audio-service architecture and responsibilities for Tone, Tempo, Signature, Sampler, Transport, and Metronome.
- Examine `src/audio/types.ts` and the metronome data model, including how note and accent data is represented and generated.
- Trace playback and visualization behavior through note/accent generation, scheduling, and service state.
- Inspect `src/ui/instruments/MetronomeLightViz`, `MetronomeNumbersViz`, MetroScreen, its controls, relevant tests, and service/UI wiring.
- Compare relevant Metro One services, architecture, and UX; document evidence-backed similarities, differences, reusable patterns, risks, recommendations, and questions.
- Cite source paths and relevant symbols or line locations for material findings. Distinguish statically verifiable behavior from runtime assumptions and unresolved questions.
- Produce only `$PROJECT/knowledge/research/studio-sandbox-playback-visualization-poc.md` as the eventual research output.

**Important distinction:** `useMetronome.ts` belongs to the separate Stackfoo Studio POC, not Studio Sandbox. Do not treat it as Sandbox source or merge the findings of the separate Stackfoo Studio analysis into this research document.

**Anti-scope:**

- No implementation, source edits, asset copying, dependency changes, or changes to either application.
- No edits to the milestone or any other backlog item.
- No moves, commits, or pushes.
- No writes to Studio Sandbox; all access to it is read-only.
- Do not conflate Studio Sandbox with Stackfoo Studio or make claims based on `useMetronome.ts` as if it were Sandbox code.
- Do not assert runtime behavior, asset provenance, or licensing without evidence; explicitly mark unverified points.

**Acceptance evidence:**

- The research document exists under `$PROJECT/knowledge/research/` and cites inspected code and tests for material claims.
- The document covers the named services, audio types and metronome model, note/accent generation, both visualization components, MetroScreen controls, tests, and service/UI wiring.
- It compares findings with Metro One services and UX and includes reusable patterns, differences, risks, recommendations, and unanswered questions.
- The distinction between Studio Sandbox and the separate Stackfoo Studio `useMetronome.ts` POC is explicit.
- Only the research document is created or changed by the eventual research work; Studio Sandbox and Metro One source remain unmodified.

## Items

## Iterations

### Iteration: Read-Only Sandbox Playback and Visualization Analysis

**Id:** `read-only-sandbox-playback-visualization-analysis`

**Status:** `DRAFT`

**Purpose:** Establish an evidence-based understanding of Studio Sandbox playback and visualization architecture and assess its relevance to Metro One without changing either codebase.

**Description:** Trace the Sandbox audio services, types and metronome model, note/accent generation, visualizations, screen controls, tests, and service/UI flow; compare those findings with Metro One and capture a cited research document.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Read Studio Sandbox's Tone, Tempo, Signature, Sampler, Transport, and Metronome services, `src/audio/types.ts`, and the metronome data model. Follow the relevant call paths to establish service responsibilities and data flow.
- Trace note and accent generation into scheduling and playback, identifying what source code establishes and what would require runtime verification.
- Inspect `src/ui/instruments/MetronomeLightViz`, `MetronomeNumbersViz`, MetroScreen and its controls, relevant tests, and the wiring between UI and audio services. Record test coverage and any gaps separately from runtime evidence.
- Explicitly exclude Stackfoo Studio's `useMetronome.ts` from Sandbox evidence. Keep this analysis separate from the Stackfoo Studio POC analysis.
- Read the corresponding Metro One services and UX references within the analysis scope, then compare architecture, playback behavior, visualization/control responsibilities, and user-facing behavior.
- Write `$PROJECT/knowledge/research/studio-sandbox-playback-visualization-poc.md` with source evidence, reusable patterns, differences, risks, recommendations, and explicit questions/unknowns.
- Keep all inspection of `$STUDIO` read-only. Do not edit the milestone, application sources, dependencies, or any other file; do not move, commit, or push files.

**Dependencies:**

#### Commits:

| ID                                                        | Repository / Checkout / Branch | Policy     | Hash  | Status        |
| --------------------------------------------------------- | ------------------------------ | ---------- | ----- | ------------- |
| `document-studio-sandbox-playback-visualization-analysis` | Metro / `$PROJECT` / (TBD)     | `NOCOMMIT` | (TBD) | `PLACEHOLDER` |

## Work

### Next

Refine this draft into executable research instructions, preserving the read-only Sandbox boundary and the single-document output scope.

---

## Operating Instructions

- Use only read operations when inspecting `$STUDIO`.
- Keep analysis claims traceable to code, tests, or repository-local documentation; identify uncertainty rather than filling gaps by assumption.
- Do not run workspace-wide verification for this research-only plan; no application implementation or dependency changes are in scope.
