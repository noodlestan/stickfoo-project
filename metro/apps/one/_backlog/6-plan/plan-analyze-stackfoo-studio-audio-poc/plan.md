# Plan: Analyze Stackfoo Studio Audio POC

**ID:** `analyze-stackfoo-studio-audio-poc`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Produce an evidence-based research document comparing Stackfoo Studio's audio proof of concept with Metro One's existing services and user experience.

**Description:** A single read-only research iteration investigating audio scheduling, transport, state, sample assets, UI controls, playback mappings, and implications for Metro One.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the work-item changes through a series of iterations and commits with detailed instructions.

---

## Summary

Analyze the Stackfoo Studio Preact/Zustand/Tone audio POC and compare its behavior and design with Metro One. Record findings, evidence, reusable patterns, differences, risks, sample asset facts, and explicit recommendations and open questions in `$PROJECT/knowledge/research/stackfoo-studio-audio-poc.md`.

**Paths:**

- `$PROJECT` — Metro One project and research output.
- `$CODE/apps/one` — Metro One application implementation to compare.
- `$STACKFOO_STUDIO` — Stackfoo Studio POC; access is strictly read-only.

**Scope:**

- Read and trace `src/hooks/useMetronome.ts` and `src/hooks/useTransport.ts`, relevant stores, and associated audio/UI flows in Stackfoo Studio.
- Inspect the POC controls and determine how tempo, time signature, sample selection, and accents map to scheduled playback.
- Examine `src/samples/click.wav`, `wood.mp3`, and `clave.wav` read-only. Record available metadata (format, codec/container, duration, sample rate, channels, and other verifiable properties), references or attribution clues in repository context, and any licensing/provenance evidence. Distinguish evidence from unknowns; do not infer a license from file presence.
- Compare relevant Metro One services and UX with the POC, identifying differences, reusable patterns, integration risks, and recommendations/questions.
- Produce a research document with source paths and evidence for material claims.

**Anti-scope:**

- No implementation, source edits, asset copying, dependency changes, or changes to either application.
- No edits to the milestone or any other backlog item.
- No moves, commits, or pushes.
- No writes to Stackfoo Studio; all access to it is read-only.
- Do not claim provenance, licensing, or runtime behavior without evidence; explicitly mark unverified points.

**Acceptance evidence:**

- The research document exists under `$PROJECT/knowledge/research/` and cites the inspected code and assets for its findings.
- The document covers architecture/state, transport and metronome scheduling, control-to-playback mappings, asset facts and provenance/licensing clues, Metro One comparison, reusable patterns, differences, risks, recommendations, and unanswered questions.
- Asset provenance/licensing conclusions clearly separate repository evidence from unresolved unknowns.
- No files other than the research document are created or changed by the eventual research work; Stackfoo Studio remains unmodified.

## Items

## Iterations

### Iteration: Read-Only Audio POC Analysis

**Id:** `read-only-audio-poc-analysis`

**Status:** `DRAFT`

**Purpose:** Establish an evidence-based understanding of the Stackfoo Studio audio POC and assess its relevance to Metro One without changing either codebase.

**Description:** Trace the POC's audio hooks, stores, assets, controls, and playback behavior; compare those findings with Metro One's corresponding services and UX; capture a cited research document and explicit recommendations and unknowns.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Read Stackfoo Studio files and assets only, focusing on `src/hooks/useMetronome.ts`, `useTransport.ts`, relevant stores, UI controls, and `src/samples/click.wav`, `wood.mp3`, and `clave.wav`.
- Trace event/state flow from user controls and tempo/signature/sample/accent values through scheduling to playback. Cite source locations and label any behavior that cannot be established statically.
- Record verifiable sample format/metadata and search available repository-local references for provenance, attribution, and license evidence. Do not copy, transform, or modify the assets.
- Read the relevant Metro One services and UX in `$APP`, then compare responsibilities, behavior, and user-facing controls with the POC.
- Write `$PROJECT/knowledge/research/stackfoo-studio-audio-poc.md` with evidence, reusable patterns, differences, risks, asset findings, recommendations, and explicit questions/unknowns.
- Keep all work read-only outside the single research document. Do not edit the milestone, application sources, dependencies, or POC; do not move, commit, or push files.

**Dependencies:**

#### Commits:

| ID                                            | Repository / Checkout / Branch | Policy     | Hash  | Status        |
| --------------------------------------------- | ------------------------------ | ---------- | ----- | ------------- |
| `document-stackfoo-studio-audio-poc-analysis` | Metro / `$PROJECT` / (TBD)     | `NOCOMMIT` | (TBD) | `PLACEHOLDER` |

## Work

### Next

Refine this draft into executable research instructions, preserving the read-only boundary for Stackfoo Studio and the one-document output scope.

---

## Operating Instructions

- Use only read operations when inspecting `$STACKFOO_STUDIO`.
- Keep analysis claims traceable to code, asset metadata, or repository-local documentation; identify uncertainty rather than filling gaps by assumption.
- Do not run workspace-wide verification for this research-only plan; no application implementation or dependency changes are in scope.
