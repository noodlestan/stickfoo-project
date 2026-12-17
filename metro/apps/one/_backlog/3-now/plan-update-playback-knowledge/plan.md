# Plan: Update Playback Knowledge

**ID:** `update-playback-knowledge`

**Status:** `READY`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Make the proven Metro One playback architecture discoverable to future planners and workers.

**Description:** Document the implemented Tone.js service boundaries and scheduling model, grounded in completed playback tests and cross-checked against the Studio sandbox.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the plan structure and nested types.

---

## Path Variables

| Variable          | Resolved Path                                          | Purpose                        |
| ----------------- | ------------------------------------------------------ | ------------------------------ |
| `$WORKSPACE`      | Workspace root                                         | Shared workspace resources.    |
| `$PROJECT`        | `$WORKSPACE/checkouts/stickfoo-project/metro/apps/one` | Metro One planning scope.      |
| `$METRO`          | `$WORKSPACE/checkouts/stickfoo-metro`                  | Implementation repository.     |
| `$STUDIO_SANDBOX` | `$WORKSPACE/checkouts/studio/apps/sandbox`             | Tone.js reference application. |

## Summary

Make the proven Metro One playback architecture discoverable to later planners and workers, without documenting speculative or unverified behavior.

## Scope

### (Scope) Knowledge: Metro One

**Record:** `$PROJECT/knowledge/`

**Role:** Playback architecture decision and design knowledge.

**Changes:**

- Create `$PROJECT/knowledge/adr/tonejs.md`.
- Update `$PROJECT/knowledge/design/components.md` and `$PROJECT/knowledge/design/overview.md`.
- Update `$PROJECT/knowledge/index.md` to link the playback ADR and design documents.
- Record `$STUDIO_SANDBOX` as the reference implementation and distinguish it from Metro One's implementation.

## Execution Context

Execute from `$WORKSPACE/`. Write changes only in `$PROJECT/knowledge/`; inspect Metro One implementation and Studio sandbox files read-only.

## Attachments

None.

## Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Consolidate Playback Tests — `$PROJECT/_backlog/3-now/plan-consolidate-playback-tests/plan.md`

## Required Skills

- `agent-worker` — `$WORKSPACE/.agents/skills/agent-worker/SKILL.md`
- `render-template` — `$WORKSPACE/.agents/skills/render-template/SKILL.md`

## Domains

- Plans — `$DOMAINS/plans/index.md`
- Work — `$DOMAINS/work/index.md`

## Resource Kinds in Scope

- Application Knowledge — `$PROJECT/knowledge/`

## Workflows

- Planning Work — `$DOMAINS/work/workflows/planning-work/workflow.art`
- Executing Work — `$DOMAINS/work/workflows/executing-work/workflow.art`

## Knowledge

- Metro One planning guide — `$PROJECT/_guide.md`
- Stickfoo Project guide — `$WORKSPACE/checkouts/stickfoo-project/_guide.md`
- Metro One implementation guide — `$METRO/_guide.md`
- Tone.js reference application — `$STUDIO_SANDBOX`
- Playback architecture — `$PROJECT/knowledge/design/overview.md`
- Playback architecture components — `$PROJECT/knowledge/design/components.md`
- Knowledge index — `$PROJECT/knowledge/index.md`
- Playback service implementation and tests — `$METRO/apps/one/`

## Items:

| Iteration / Instructions                  | Status  |
| ----------------------------------------- | ------- |
| Iteration: Document playback architecture | `READY` |

### Iteration: Document playback architecture

**Id:** `document-playback-architecture`

**Status:** `READY`

**Purpose:** Make the implemented Metro One playback architecture discoverable and traceable to passing tests.

**Description:** Record the verified service ownership, relationships, and Tone.js scheduling model in the ADR and design knowledge, using the Studio sandbox as a comparison reference.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Confirm Plan: Consolidate Playback Tests is `DONE`; inspect its report and use its passing test evidence as the entry gate. If it is not `DONE`, stop without changing knowledge and report the blocker.
- Inspect Metro One's implemented playback services, tests, and scheduling code, then compare relevant service boundaries and scheduling patterns with `$STUDIO_SANDBOX`.
- Create `$PROJECT/knowledge/adr/tonejs.md` to record the proven Tone.js architecture, service boundaries, scheduling model, and the Studio sandbox reference.
- Update `$PROJECT/knowledge/design/overview.md` with the playback service flow and scheduling lifecycle while preserving the established Phase 1 application structure.
- Update `$PROJECT/knowledge/design/components.md` with each implemented playback component's responsibility, location, and relationships; derive names and paths from source.
- Update `$PROJECT/knowledge/index.md` so the playback ADR and design documents are discoverable.
- Verify that all documented claims are supported by the implementation and completed playback tests; leave unknown or future behavior explicitly out of scope.

**Instructions:**

Switch to `agent-worker` before changing files. Read the Metro One planning guide, the Stickfoo Project guide, the Metro One implementation guide, the Plan: Consolidate Playback Tests record and its report, the current Metro One design documents and knowledge index, the Metro One playback implementation and tests, and the relevant Studio sandbox implementation.

Before editing, confirm Plan: Consolidate Playback Tests is `DONE` and its report supports the playback behavior to be documented. If this prerequisite is not met, make no changes and report a blocker.

Work only in `$PROJECT/knowledge/`. Treat Metro One source and tests as authoritative for implemented behavior; use `$STUDIO_SANDBOX` only as a comparison and reference. Do not copy sandbox details that Metro One does not implement, infer undocumented behavior, or change source, tests, manifests, backlog plans, or roadmap records.

Create `knowledge/adr/tonejs.md` to explain the accepted Tone.js service boundaries and scheduling model, including the evidence and the Studio sandbox reference. Update `knowledge/design/overview.md` with the implemented playback flow and lifecycle, and update `knowledge/design/components.md` with verified service responsibilities, source locations, and relationships. Preserve the existing Phase 1 application and component knowledge. Add the ADR and design documents to `knowledge/index.md`.

Run `npm run ci` from the Stickfoo Project repository root. Check that the knowledge index links each document, all internal links resolve, and every architecture claim is supported by Metro One source and the completed playback-test evidence.

When verification passes, create exactly one local commit in the Stickfoo Project repository using `docs(metro-one): Document playback architecture.`; do not push. Report the changed knowledge files, verification command and result, commit hash, and blockers (write `NONE` when clear). Because these instructions are inlined, report in the delegator chat; do not create a separate report file.

**Dependencies:**

- Plan: Consolidate Playback Tests — `$PROJECT/_backlog/3-now/plan-consolidate-playback-tests/plan.md` must be `DONE` before execution.

#### Commits

| ID                          | Repository / Checkout / Branch                                      | Policy   | Hash  | Status        |
| --------------------------- | ------------------------------------------------------------------- | -------- | ----- | ------------- |
| `update-playback-knowledge` | Stickfoo Project / `$WORKSPACE/checkouts/stickfoo-project` / `main` | `NOPUSH` | (TBD) | `PLACEHOLDER` |

##### Commit: `update-playback-knowledge`

**Repository:** Stickfoo Project

**Checkout:** `$WORKSPACE/checkouts/stickfoo-project`

**Branch:** `main`

**Policy:** `NOPUSH`

**Status:** `PLACEHOLDER`

**Hash:** `(TBD)`

**Message:**

```text
docs(metro-one): Document playback architecture.
```

**Body:**

- Record the verified playback service boundaries and scheduling model.
- Link the ADR and design knowledge from the Metro One knowledge index.

**Green-state commit blueprint:**

- The single commit contains only `$PROJECT/knowledge/` changes.
- The ADR, design documents, and knowledge index agree with the inspected implementation and completed playback tests.
- All links and referenced paths resolve, and `npm run ci` passes from the Stickfoo Project repository root.
- No implementation, test, or other planning files are changed.

## Work

### Next

When Plan: Consolidate Playback Tests is `DONE`, delegate `document-playback-architecture`.

### Blockers

- **Upstream dependency not satisfied** — `Plan: Consolidate Playback Tests` (`$PROJECT/_backlog/3-now/plan-consolidate-playback-tests/plan.md`) is `READY`, not `DONE`; delegation is blocked until its report confirms passing playback-test evidence.

## Coordination

### Not In Scope

- Playback implementation and test changes.
- Flash experience and broader MVP knowledge updates.
- Speculative architecture or behavior not supported by the implementation and completed playback tests.

### Evidence

- The Tone.js ADR and design documents describe the implemented playback boundaries and scheduling model, distinguish Metro One from the Studio sandbox, and are linked from the knowledge index.

### Findings

- None.

### Decisions

- Metro One implementation and completed playback tests are authoritative; `$STUDIO_SANDBOX` is comparison-only.

### Knowledge to Update

- `$PROJECT/knowledge/adr/tonejs.md`
- `$PROJECT/knowledge/design/components.md`
- `$PROJECT/knowledge/design/overview.md`
- `$PROJECT/knowledge/index.md`

### Follow Ups

- None.

### Feedback

- None.

## Operating Instructions

- Setting Up — `$WORKSPACE/checkouts/stickfoo-project/_guide.md`.
- Verifying Completion — `$WORKSPACE/checkouts/stickfoo-project/_guide.md`.
- Writing Commit Message — `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.
