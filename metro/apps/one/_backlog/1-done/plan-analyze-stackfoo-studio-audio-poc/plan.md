# Plan: Analyze Stackfoo Studio Audio POC

**ID:** `analyze-stackfoo-studio-audio-poc`

**Status:** `DONE`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Produce an evidence-based, cited research document comparing Stackfoo Studio's audio proof of concept with Metro One's existing audio architecture and user experience.

**Description:** One delegated, read-only research iteration traces the Preact/Zustand/Tone architecture, audio scheduling, transport, state, sample assets, UI controls, and playback mappings, then compares them with Metro One and records evidence, licensing unknowns, recommendations, and open questions.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the work-item changes through a series of iterations and commits with detailed instructions.

---

## Path Variables

| Variable           | Resolved Path                           | Purpose                                       |
| ------------------ | --------------------------------------- | --------------------------------------------- |
| `$WORKSPACE`       | Workspace root                          | Shared workspace resources.                   |
| `$SOURCES`         | Parent directory of `$WORKSPACE`        | Read-only sibling POC checkouts.              |
| `$PLANNING_REPO`   | `$WORKSPACE/checkouts/stickfoo-project` | Research-document repository.                 |
| `$PROJECT`         | `$PLANNING_REPO/metro/apps/one`         | Metro One planning scope and research output. |
| `$CODE`            | `$WORKSPACE/checkouts/stickfoo-metro`   | Metro implementation repository (read-only).  |
| `$APP`             | `$CODE/apps/one`                        | Metro One implementation (read-only).         |
| `$STACKFOO_STUDIO` | `$SOURCES/stackfoo-studio`              | Stackfoo Studio POC (read-only).              |

## Summary

Analyze the Stackfoo Studio audio POC and compare its behavior and design with Metro One. Record findings, evidence, reusable patterns, differences, risks, sample asset facts, recommendations, and open questions in `$PROJECT/knowledge/research/stackfoo-studio-audio-poc.md`.

**Paths:**

- `$PROJECT` — Metro One project and research output.
- `$CODE` — Metro checkout; Metro One application source is `$APP` (`$CODE/apps/one`).
- `$STACKFOO_STUDIO` — Stackfoo Studio POC; access is strictly read-only.
- `$WORKSPACE` — Workspace instructions and planning conventions.

**Scope:**

- Trace the Stackfoo Studio Preact/Zustand/Tone architecture and its relevant stores, `src/hooks/useMetronome.ts`, `src/hooks/useTransport.ts`, controls, and audio event/state flow.
- Determine how tempo, time signature, sample selection, and accents map from controls/state into scheduling and playback, distinguishing source-verifiable behavior from runtime behavior that cannot be established statically.
- Inspect `click.wav`, `wood.mp3`, and `clave.wav` read-only. Report verifiable format/container/codec, duration, sample rate, channels, and other relevant metadata; identify repository-local attribution, provenance, and licensing evidence. Do not infer licensing or provenance from asset presence.
- Compare relevant Metro One services, stores, controls, and UX with the POC; identify responsibilities, differences, reusable patterns, integration risks, and recommendations.
- Create exactly one research artifact at `$PROJECT/knowledge/research/stackfoo-studio-audio-poc.md`, with source-path citations for material claims and explicit unknowns.

**Anti-scope:**

- Do not implement or modify application code, tests, configuration, or dependencies.
- Do not create, copy, transform, rename, or modify audio assets.
- Do not write to `$STACKFOO_STUDIO` or `$CODE`; inspect both read-only.
- Do not create any research output other than `$PROJECT/knowledge/research/stackfoo-studio-audio-poc.md`.
- Do not edit the milestone or any other backlog item.
- Do not claim runtime behavior, asset provenance, or licensing without evidence; explicitly report absent or inconclusive evidence.
- The planning agent must not perform the POC analysis or create the research output.

**Acceptance evidence:**

- `$PROJECT/knowledge/research/stackfoo-studio-audio-poc.md` exists and cites source paths (and line/symbol references when available) for material claims.
- The research covers architecture/state, the two named hooks, controls-to-playback mappings, all three sample assets and their available metadata/provenance/licensing evidence, Metro One comparison, reusable patterns, differences, risks, recommendations, and unanswered questions.
- Asset licensing and provenance are described only to the degree supported by evidence; missing evidence is stated plainly.
- The only created/changed file from research execution is the named research artifact; `$STACKFOO_STUDIO` and `$CODE` remain unmodified.
- The analysis agent reports verification results and any limitations to the delegator.

## Items

| Resource / Instructions                                       | Status |
| ------------------------------------------------------------- | ------ |
| Iteration: Read-Only Audio POC Analysis (inline instructions) | `DONE` |

## Iterations

### Iteration: Read-Only Audio POC Analysis

**Id:** `read-only-audio-poc-analysis`

**Status:** `DONE`

**Purpose:** Establish and document a source-cited understanding of Stackfoo Studio's audio POC and its relevance to Metro One without changing either source checkout.

**Description:** A delegated `agent-architect` sub-agent performs a bounded, read-only architecture and asset investigation, compares the POC with Metro One, writes one research artifact, verifies scope and citations, and reports evidence and limitations.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Delegate the research execution to one `agent-architect` sub-agent using model `opencode-go/gpt-6-luna#medium`.
- Read Stackfoo Studio and Metro source only; inspect the Preact/Zustand/Tone structure, `src/hooks/useMetronome.ts`, `src/hooks/useTransport.ts`, relevant stores, controls, and associated audio flow.
- Trace tempo, time signature, selected sample, and accent values to scheduled playback; cite code locations and flag behavior not provable by static inspection.
- Read the three sample assets (`click.wav`, `wood.mp3`, `clave.wav`) and repository-local documentation/metadata read-only. Record only verifiable media metadata, attribution/provenance clues, and license evidence; state clearly when evidence is missing.
- Compare relevant Metro One code and UX in `$APP` with the POC, documenting differences, reusable patterns, risks, recommendations, and open questions.
- Write exactly `$PROJECT/knowledge/research/stackfoo-studio-audio-poc.md` with citations and explicit evidence/unknown distinctions.
- Verify the output's coverage and citations, confirm no other files were created or changed, and confirm `$STACKFOO_STUDIO` and `$CODE` remain unmodified.

**Instructions:**

### Delegation and execution

1. Delegate this iteration to a single `agent-architect` sub-agent with model `opencode-go/gpt-6-luna#medium`. The sub-agent is the future analysis executor; do not perform the research as planner.
2. Provide the sub-agent these path bindings:

   | Variable           | Path                                    |
   | ------------------ | --------------------------------------- |
   | `$WORKSPACE`       | Workspace root                          |
   | `$PLANNING_REPO`   | `$WORKSPACE/checkouts/stickfoo-project` |
   | `$PROJECT`         | `$PLANNING_REPO/metro/apps/one`         |
   | `$SOURCES`         | Parent directory of `$WORKSPACE`        |
   | `$STACKFOO_STUDIO` | `$SOURCES/stackfoo-studio`              |
   | `$CODE`            | `$WORKSPACE/checkouts/stickfoo-metro`   |
   | `$APP`             | `$CODE/apps/one`                        |

3. Before analysis, read the applicable project/workspace instructions and relevant source files needed to understand each claim. Treat `$STACKFOO_STUDIO` and `$CODE` as strictly read-only.
4. Trace the Preact/Zustand/Tone architecture through `src/hooks/useMetronome.ts`, `src/hooks/useTransport.ts`, relevant stores, controls, and playback/scheduling call sites. Explain ownership and flow of state/events, scheduling boundaries, and tempo/signature/sample/accent mapping. Cite repository-relative file paths and line numbers or symbols where possible. Label conclusions that need runtime verification.
5. Inspect `click.wav`, `wood.mp3`, and `clave.wav` without copying or modifying them. Use read-only inspection tools to record only verified format/container/codec, duration, sample rate, channels, and other relevant properties. Search available repository-local metadata and documentation for source, attribution, provenance, and license evidence. Do not assume that inclusion or use implies permission or a particular license. If evidence is absent or inconclusive, say so explicitly and identify what evidence would be needed.
6. Inspect relevant Metro One services, stores, controls, and user-facing flows under `$APP`; compare responsibilities and behavior with the POC. Keep comparison evidence specific and identify integration assumptions and risks rather than proposing or performing implementation.
7. Write exactly one file: `$PROJECT/knowledge/research/stackfoo-studio-audio-poc.md`. Organize it so readers can distinguish observations, evidence, interpretation, recommendations, and unknowns. Include sections for scope/method, architecture and state, scheduling/transport, controls and playback mappings, sample inventory and evidence, Metro One comparison, reusable patterns, differences/risks, recommendations, and unanswered questions. Cite sources adjacent to claims.
8. Do not edit the milestone, this plan, other backlog items, source files, tests, configuration, dependencies, or assets. Do not create helper files, screenshots, extracted audio, or additional reports in the project; report back in the delegation response.

### Commit blueprint

The analysis sub-agent wrote the research artifact and reported; it did not commit. The coordinating architect owns index and lifecycle integration. Actual commit `525a45e` included both POC research artifacts and initial WORKING plan state, and was pushed despite this plan's NOPUSH policy. The index and completion-state integration is captured in the current uncommitted changes; do not misrepresent the earlier commit as satisfying that complete integration.

- ID: `document-stackfoo-studio-audio-poc-analysis`
- Repository/checkout: Stickfoo Project / `$PROJECT`
- Message: `plan(metro-one-mvp): Start parallel POC analysis plans.`
- Body:
  - The actual commit included both POC research artifacts and initial WORKING plan state.
- Policy: `NOPUSH`

The analysis sub-agent writes only the research artifact and reports; it does not commit. Never stage unrelated changes.

### Final verification and report

1. Confirm the research artifact exists at the exact required path and contains all required topics, adjacent source citations, verifiable metadata, and explicit licensing/provenance unknowns.
2. Confirm the artifact contains no unsupported license/provenance claims and distinguishes static findings from runtime behavior not verified.
3. Review the working-tree diff and confirm the only change prepared for the planned commit is `$PROJECT/knowledge/research/stackfoo-studio-audio-poc.md`; do not stage or include unrelated changes.
4. Confirm no writes occurred under `$STACKFOO_STUDIO` or `$CODE`.
5. Do not commit or push. Report the artifact path, verification evidence, limitations or missing evidence, and blockers (if any) to the coordinating architect. The coordinator handles index linking and integration.

**Dependencies:**

#### Commits:

| ID                                            | Repository / Checkout / Branch               | Policy   | Hash      | Status      |
| --------------------------------------------- | -------------------------------------------- | -------- | --------- | ----------- |
| `document-stackfoo-studio-audio-poc-analysis` | Stickfoo Project / `$PLANNING_REPO` / `main` | `NOPUSH` | `525a45e` | `COMMITTED` |

##### Commit: document-stackfoo-studio-audio-poc-analysis

**Repository:** Stickfoo Project — `$PLANNING_REPO`

**Message:**

```text
plan(metro-one-mvp): Start parallel POC analysis plans.

- The actual commit included both POC research artifacts and initial WORKING plan state.
```

## Work

### Next

None. The read-only POC analysis is complete and its findings are integrated.

---

## Coordination

### Blockers

None.

### Follow Ups

- Confirm source/creator and license for `click.wav`, `wood.mp3`, and `clave.wav` before selecting any for Metro One.

### Feedback

- **Commit-scope correction** — Commit `525a45e` included both research artifacts in a pushed roadmap commit despite their NOPUSH contract; verify staged paths and keep future NOPUSH integration commits local.

## Operating Instructions

- All paths and repository references in the delegation are bound by the path table in the iteration.
- Use read-only operations when inspecting `$STACKFOO_STUDIO` and `$CODE`.
- Keep analysis claims traceable to code, asset metadata, or repository-local documentation; identify uncertainty rather than filling gaps by assumption.
- Do not run workspace-wide verification for this research-only work; no application implementation or dependency changes are in scope.
