# Plan: Record MVP Decisions

**ID:** `record-mvp-decisions`

**Status:** `DONE`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Record the accepted MVP behaviour decisions.

**Description:** Capture the accepted beat-one sample behaviour for implementation and verification.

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

Record the accepted MVP decision that the measure-start sample replaces the ordinary beat sample on beat 1, so implementation and verification share the same expectation. This is a small knowledge-alignment plan; it updates the relevant UX/ADR knowledge when the Flash implementation is consolidated.

## Scope

### (Scope) Knowledge: Metro One MVP Decisions

**Record:** `$APP/knowledge/design/ux-mvp.md`

**Role:** Owns the user-facing MVP behaviour decision record.

**Partial:**

- `path` — `$APP/knowledge/`

**Changes:**

- Record that the measure-start sample replaces the ordinary beat sample on beat 1.
- Update the relevant UX or ADR knowledge when the implementation is consolidated.

**Operations:**

- Review the implemented beat-one behaviour before recording the decision as accepted.

**Dependencies:**

- None.

## Execution Context

Planning is maintained under `$PROJECT`; implementation evidence comes from `$METRO`/`$APP`.

## Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Wire Playback Services for Audible Proof (DONE) — `$PROJECT/_backlog/1-done/plan-wire-playback-audible-proof/plan.md`
- Plan: Update Playback Knowledge (DONE) — `$PROJECT/_backlog/1-done/plan-update-playback-knowledge/plan.md`

## Required Skills

- `write-plan` — `$WORKSPACE/.agents/skills/write-plan/SKILL.md`
- `render-template` — `$WORKSPACE/.agents/skills/render-template/SKILL.md` (only if rendering from the project template during later refinement)

## Domains

- Plans — `$WORKSPACE/.agents/domains/plans/index.md`
- Work — `$WORKSPACE/.agents/domains/work/index.md`

## Resource Kinds in Scope

- Knowledge — design and ADR records under `$APP/knowledge/`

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
- ADR: Metro One Tone.js Playback Services — `$APP/knowledge/adr/tonejs.md`

## Items:

| Iteration / Instructions                                                         | Status |
| -------------------------------------------------------------------------------- | ------ |
| Iteration: Record Beat-One Decision `./instructions/record-beat-one-decision.md` | `DONE` |

### Iteration: Record Beat-One Decision

**Id:** `record-beat-one-decision`

**Status:** `DONE`

**Purpose:** Record the accepted beat-one measure-start sample decision in the UX design and application ADR.

**Description:** Add the decision to `$APP/knowledge/design/ux-mvp.md` (what the user hears per beat) and expand the beat-one bullet in `$APP/knowledge/adr/application.md` from an index pointer into the recorded decision. Verify the exact implemented behaviour from the Metronome/sampler code first, including sample-readiness behaviour. Docs only.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/record-beat-one-decision.md`

**Changes:**

- `design/ux-mvp.md` — add a short Samples section: the measure-start sample (`click.wav`) plays on beat 1, the ordinary sample (`wood.mp3`) on every other beat, exactly as implemented; state readiness behaviour truthfully as implemented.
- `adr/application.md` — expand the beat-one bullet from an ownership index into the recorded decision (behaviour + this plan as decision source), keeping the link format of the other bullets.

**Dependencies:**

- None.

#### Commits:

| ID                         | Repository / Checkout / Branch     | Policy   | Hash      | Status      |
| -------------------------- | ---------------------------------- | -------- | --------- | ----------- |
| `record-beat-one-decision` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `5726dd5` | `COMMITTED` |     |

##### Commit: `record-beat-one-decision`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
docs(metro-one): Record beat-one sample decision for MVP.

- Record measure-start sample on beat one in UX design.
- Expand application ADR beat-one entry from index to decision.
```

**Green-state commit blueprint:**

- Prettier check passes; decision text matches implemented Metronome/sampler behaviour; no code files changed.

## Work

### Next

Plan complete. Next: draft Plan: Consolidate Application Architecture (Phase 4).

### Blockers

- None.

---

## Operating Instructions

- **Setting Up:** Follow the Metro repository and package setup instructions before running checks.
- **Verifying Completion:** Ensure updated knowledge paths resolve; run package checks only if code-adjacent verification is needed.
- **Writing Commit Message:** Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.

## Coordination

### Not In Scope

- **Sample asset selection or licensing** — this plan records the accepted behaviour decision; it does not select new assets or resolve provenance/licensing.
- **Playback implementation changes** — beat-one sample selection is already implemented in the sampler/metronome flow.
- **Broader Flash knowledge consolidation** — owned by **Update Flash Knowledge**.

### Evidence

- The relevant UX or ADR knowledge states that the measure-start sample replaces the ordinary beat sample on beat 1.
- The recorded decision matches the implemented sampler/metronome behaviour and consolidated Flash evidence.

### Findings

- The audible proof and sampler service already implement the beat-one measure-start sample selection (ordinary sample on other beats; fallback to ordinary when the measure-start slot is not ready).
- The milestone identifies this as an accepted MVP behaviour decision to record explicitly.

### Decisions

- **Record the accepted behaviour** — capture beat-one measure-start sample replacement as an explicit MVP decision.
- **Minimal knowledge surface** — update only the relevant UX/ADR record(s) needed to make the decision unambiguous.

### Knowledge to Update

- Update `$APP/knowledge/design/ux-mvp.md` and/or the relevant ADR knowledge with the accepted beat-one sample decision when consolidated.

### Follow Ups

- **Update Flash Knowledge** can fold this decision into the broader Flash knowledge pass if timing overlaps.

### Feedback

- None.
