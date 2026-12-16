# Plan: Tone.js Audio Hello World

**ID:** `tonejs-audio-hello-world`

**Status:** `PLANNING`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Verify that Metro One can unlock Tone.js from a browser user gesture and produce a minimal oscillator tone before service abstractions are introduced.

**Description:** Establish a minimal, disposable Tone.js integration proof in the Metro One application. Use the reference sandbox for the dependency and browser-unlock pattern, demonstrate a single oscillator start, and document a green-state verification gate without introducing metronome or transport behaviour.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the plan structure and nested types.

---

## Path Variables

| Variable     | Resolved Path                                          | Purpose                        |
| ------------ | ------------------------------------------------------ | ------------------------------ |
| `$WORKSPACE` | Workspace root                                         | Shared workspace resources.    |
| `$METRO`     | `$WORKSPACE/checkouts/stickfoo-metro`                  | Implementation repository.     |
| `$APP`       | `$METRO/apps/one`                                      | Metro One application package. |
| `$PROJECT`   | `$WORKSPACE/checkouts/stickfoo-project/metro/apps/one` | Metro One planning scope.      |
| `$STUDIO`    | `$WORKSPACE/checkouts/studio/apps/sandbox`             | Tone.js reference sandbox.     |

## Summary

Establish the smallest safe Tone.js integration point before building audio services.

## Scope

### (Scope) Package: Metro One

**Record:** `$APP/package.json`

**Role:** Audio integration proof.

**Changes:**

- Add the direct Tone.js dependency at the version/range used by `$STUDIO`, following the repository's manifest conventions.
- Add the smallest application-level, user-gesture-driven proof that unlocks audio and starts one oscillator.
- Add focused coverage where the existing application test conventions support it; retain a browser smoke check for actual audio unlock and output.
- Run the repository's standard CI command and record evidence before the single planned commit.

**Expected Deliverables:**

- A direct Tone.js dependency in `$APP/package.json` consistent with `$STUDIO`.
- A minimal reachable proof in `$APP` that unlocks audio only after a user gesture and starts one oscillator event.
- Focused automated coverage where feasible, plus recorded browser smoke evidence.
- No service abstraction; this plan establishes only the integration proof.

## Execution Context

Execute from `$METRO/`; application changes are under `$APP/`.

## Context

### Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`

### Required Skills

- `write-plan`

### Knowledge

- Metro repository guide — `$METRO/_guide.md`
- UX MVP — `$PROJECT/knowledge/design/ux-mvp.md`
- Dependencies ADR — `$PROJECT/knowledge/adr/dependencies.md`
- Tone.js sandbox — `$STUDIO`
- Prototype overview — `$PROJECT/knowledge/design/overview.md`

## Anti-Scope

- Do not create the Tone, tempo, or signature services; those are downstream plans.
- Do not implement metronome playback, transport/scheduling, looping, samples, settings UI, or persistent audio state.
- Do not add a general audio framework or dependencies beyond the sandbox-matched Tone.js dependency.

## Items

| Iteration / Instructions               | Status     |
| -------------------------------------- | ---------- |
| Iteration: Prove Tone.js audio startup | `PLANNING` |

### Iteration: Prove Tone.js audio startup

**Id:** `prove-tonejs-audio-startup`

**Status:** `PLANNING`

**Purpose:** Establish evidence that the browser can unlock Tone.js from Metro One and start a single oscillator event.

**Description:** Add a minimal app-level proof aligned with `$STUDIO`; keep it isolated from product playback features and make its browser user-gesture requirement explicit.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Compare the Tone.js dependency and browser-unlock boundary in `$STUDIO` with `$APP` conventions.
- Add the matching direct dependency and a minimal user-gesture-driven oscillator proof under `$APP`.
- Add focused automated coverage where existing conventions permit, and define the browser smoke observation for real audio unlock/output.
- Run `npm run ci` from `$METRO`; then perform the browser smoke check by opening the app, invoking the proof through its user action, and confirming one oscillator event starts.

**Expected Deliverables:**

- Sandbox-aligned direct dependency and a minimal reachable audio proof.
- Evidence from `npm run ci` and the browser smoke check.
- A concise report of changed paths, verification evidence, and any blocker.

**High-Level Delegation Outline:**

1. Read `$METRO/_guide.md`, the relevant reference in `$STUDIO`, and the milestone context before changing `$APP`.
2. Implement only the deliverables above, following existing app and test conventions.
3. Run the stated verification; report changed paths, results, and blockers.
4. Create the single planned commit only after all applicable checks are green.

**Dependencies:**

- The Phase 1 prototype baseline must be `DONE` before execution.

#### Commits

| ID                         | Repository / Checkout / Branch     | Policy   | Hash  | Status     |
| -------------------------- | ---------------------------------- | -------- | ----- | ---------- |
| `tonejs-audio-hello-world` | Stickfoo Metro / `$METRO` / branch | `NOPUSH` | (TBD) | `AUTHORED` |

##### Commit: `tonejs-audio-hello-world`

**Repository:** Stickfoo Metro — `$METRO`

**Message:** `build(tonejs-audio): Prove browser audio unlock and oscillator startup.`

- Add the sandbox-aligned Tone.js dependency and minimal audio proof.
- Commit only after `npm run ci` and the browser smoke check pass.

## Work

### Next

After the Phase 1 prototype baseline is `DONE`, derive execution-ready instructions from this outline in a later planning step; keep this plan and iteration `PLANNING` for now.

### Blockers

None.

## Operating Instructions

- Setting Up — `$METRO/_guide.md`.
- Verifying Completion — `$METRO/_guide.md`.
