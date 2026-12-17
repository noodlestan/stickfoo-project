# Plan: Wire Playback Services for Audible Proof

**ID:** `wire-playback-audible-proof`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Connect the existing playback services to the Visualization screen so Start Metronome produces repeating audible beats and visible beat progress.

**Description:** Deliver one Phase 3 vertical slice using the existing Tone, Tempo, Signature, Sampler, Transport, and Metronome services, guided by completed analyses of the two existing POCs, with a minimal playback progress display and tests.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the work-item changes through a series of iterations and commits with detailed instructions.

---

## Path Variables

| Variable     | Resolved Path                               | Purpose                                                                 |
| ------------ | ------------------------------------------- | ----------------------------------------------------------------------- |
| `$WORKSPACE` | Workspace root                              | Shared workspace and verification command context.                      |
| `$PROJECT`   | `checkouts/stickfoo-project/metro/apps/one` | Planning artefacts and product knowledge.                               |
| `$METRO`     | `checkouts/stickfoo-metro`                  | Metro implementation repository.                                        |
| `$APP`       | `$METRO/apps/one`                           | Metro One application package to change and verify.                     |
| `$STUDIO`    | `checkouts/studio/apps/sandbox`             | Comparison reference for existing Tone.js patterns and sample mappings. |

## Summary

Wire the current Start Metronome control to the completed playback services and show the current beat while repeating audio plays. Work is limited to the Metro One application package, guided by the Metro One MVP milestone and UX, playback ADR, and architecture references, with Studio Sandbox as a non-authoritative comparison. The upstream Phase 3 milestone includes this named plan as a DRAFT item.

## Scope

Implementation changes are limited to `$APP`: connect the existing Visualization screen to playback, provide basic start/stop and current-beat feedback, and cover the interaction with focused tests. Reuse the current service composition and defaults (100 BPM, 4/4). Do not build the full Flash experience or editable settings.

### (Scope) Application: Metro One

**Record:** `$APP/package.json`

**Role:** Owns the screen and audio service integration for the vertical slice.

**Partial:**

- `package` — `@stickfoo/metro-one`
- `path` — `$APP/`

**Changes:**

- Wire the current Start Metronome control to `metronomeService`.
- Wire `tempoService` and `signatureService` into metronome playback using their current defaults (100 BPM and 4/4); explicitly apply BPM to Tone.Transport before starting, rather than assuming TempoService already controls it.
- Load verified ordinary and measure-start sample sources through `samplerService`; prefer ordinary beats and the measure-start sample on beat one.
- Present minimal beat progress and playback state; stop playback and reset displayed progress to beat 1.
- Add focused interaction coverage for service calls, repeating scheduled beats, visible beat advancement/reset, and sample selection.

**Operations:**

- Install dependencies and run package checks according to `$METRO` guidance.
- Manually verify audible playback in a browser with an audio-capable device when playable assets are available.

**Dependencies:**

- **Playable sample asset decision** — an existing Metro sample source must be located and verified, or the asset owner must provide/approve sources before audible playback can be delivered. Do not invent, synthesize, or silently substitute assets.

## Execution Context

Planning is maintained under `$PROJECT`; implementation and package verification are performed in `$METRO` under `$APP`. `$STUDIO` is reference material only and must not be changed.

## Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Analyze Stackfoo Studio Audio POC — `$PROJECT/_backlog/6-plan/plan-analyze-stackfoo-studio-audio-poc/plan.md`
- Plan: Analyze Studio Sandbox Playback and Visualization POC — `$PROJECT/_backlog/6-plan/plan-analyze-studio-sandbox-poc/plan.md`

## Required Skills

- `write-plan` — `$WORKSPACE/.agents/skills/write-plan/SKILL.md`
- `render-template` — `$WORKSPACE/.agents/skills/render-template/SKILL.md` (only if rendering from the project template during later refinement)

## Domains

- Plans — `$WORKSPACE/.agents/domains/plans/index.md`
- Work — `$WORKSPACE/.agents/domains/work/index.md`

## Workflows

- Planning Work — `$WORKSPACE/.agents/domains/work/workflows/planning-work/workflow.art`
- Executing Work — `$WORKSPACE/.agents/domains/work/workflows/executing-work/workflow.art`

## Knowledge

- Design: UX MVP — `$PROJECT/knowledge/design/ux-mvp.md`
- Design: Metro One Application Structure — `$PROJECT/knowledge/design/overview.md`
- Design: Metro One Components — `$PROJECT/knowledge/design/components.md`
- ADR: Metro One Tone.js Playback Services — `$PROJECT/knowledge/adr/tonejs.md`
- Example Application: Studio Sandbox — `$STUDIO/src/audio/`

## Items:

### Iteration: Wire Playback for Audible Proof

**Id:** `wire-playback-audible-proof`

**Status:** `DRAFT`

**Purpose:** Turn the currently inert Start Metronome control into a small, testable end-to-end playback slice.

**Description:** Integrate the existing playback services with the Visualization screen, explicitly bridge tempo to Tone.Transport, use the established 100 BPM and 4/4 defaults, load verified samples, and expose current-beat progress without implementing the full Flash design.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Inspect the implementation package's available sample assets and existing public asset conventions before choosing sampler source paths. The current Sampler service has `ordinary` and `measure-start` slots; its unit-test strings (for example, `ordinary.wav`) are fixtures, not proof that those files ship.
- The Metro audio-service tree contains no sample files. Studio's metronome references `click.wav` and `wood.mp3` via its samples alias, but the availability and licensing of those files have not been verified within this planning scope. If no suitable playable Metro assets are found, stop the audible-playback implementation at that dependency and request identified/approved assets; do not create or assume assets.
- Wire screen startup through `metronomeService.start()` so Tone context startup remains initiated by the user gesture. The current `MetronomeService` does not depend on `TempoService`, and `TransportService` only starts/stops and schedules a fixed `'4n'` repeat. Add the narrowest service-level bridge: provide tempo to metronome orchestration and a transport operation that sets `Tone.Transport.bpm.value` from `tempoService.bpm()` after Tone is ready and before playback starts. Keep Tone.Transport access inside its service; do not imply the BPM is already connected.
- Use the existing signature service and 4/4 defaults for the repeating beat cycle: the metronome's signature numerator drives the beat count, and a quarter-note repeat is the correct beat interval for the default denominator 4. Do not claim denominator-aware scheduling for other signatures; defer that broader behavior with settings decisions.
- Load the selected ordinary sample and, when available, the measure-start sample into their existing sampler slots. Confirm ordinary beats sound and beat one prefers the measure-start sound, with the sampler's documented ordinary-sample fallback when the measure-start slot is not ready.
- Replace or repurpose the existing test-tone proof control as the metronome control; avoid leaving a competing oscillator proof control in the primary flow. This is the first audible-proof gate, but retain the `metronomeService` wiring as the durable playback path for the later Start/Stop controls; those controls should build on it, not duplicate service integration.
- Show a compact progress label such as `Beat {currentBeat} of {signatureService.num()}` plus playing/stopped state. Subscribe to the metronome's reactive accessors so the value advances on scheduled beats and returns to beat 1 after Stop. Do not implement Flash's full-screen beat layout, colour states, or typography.
- Provide Stop behavior for this slice so the repeating schedule can be ended and reset; prevent duplicate starts while playback is active and surface a useful failure state if Tone startup rejects.
- Add focused UI tests with existing Tone, Sampler, and Transport test doubles: verify Start invokes the service, scheduled callback updates visible beat, beat one and ordinary beats request the expected sample path, Stop resets to beat 1, and rejected startup does not leave the UI claiming playback is active.
- Run the Metro One package test, type-check, lint, and build checks; separately record a manual browser listening check as required evidence because mocked tests cannot establish audible output. Treat human listening evidence as the gate before proceeding to the later Flash/beat-state/playback-connection and Start/Stop work; defer detailed sequencing and editable settings decisions until then.

**Dependencies:**

- Both POC analysis plans must be `DONE`; apply their evidence and decisions before implementing the audible slice.
- No prior implementation plan blocks service wiring: Phase 2 playback services and Phase 1 screen shell are already marked DONE in the milestone. Later Flash and Start/Stop plans should retain and build on this proof's metronome-service integration.
- **Playable sample assets** — blocker/decision: asset availability and suitability are unverified. Locate and verify existing assets within the implementation package; if absent, obtain an explicit asset source/approval before claiming the audible outcome.

#### Commits:

| ID                            | Repository / Checkout / Branch               | Policy   | Hash  | Status        |
| ----------------------------- | -------------------------------------------- | -------- | ----- | ------------- |
| `wire-playback-audible-proof` | Stickfoo Metro / `$METRO` / (current branch) | `MANUAL` | (TBD) | `PLACEHOLDER` |

### Work

#### Next

Refine the iteration after resolving the playable sample asset source and its permitted use.

#### Blockers

- **Playable sample assets** — no Metro sample files were present under the inspected `$APP/src/app/audio/` tree; the availability and suitability of Studio's referenced `click.wav` and `wood.mp3` have not been verified. Confirm existing assets or obtain an approved source before implementation can meet its audible-playback outcome.

---

## Operating Instructions

- **Setting Up:** Follow the Metro repository and package setup instructions before running checks.
- **Verifying Completion:** Run the Metro One package lint, type-check, unit tests, and build. A browser listening check is separately required to establish actual audible output.
- **Writing Commit Message:** Follow `$WORKSPACE/_guide.md` commit-message conventions when the placeholder blueprint is authored during plan refinement.

## Coordination

### Not In Scope

- **Full Flash redesign** — no full-screen beat spaces, colour transitions, typography treatment, or accessibility/contrast design; this is a minimal status/progress proof only.
- **Settings editing** — no BPM or time-signature input controls; retain existing service defaults.
- **Additional playback features** — no pause, seek, subdivisions, muting, patterns, loop editing, or elapsed/bar counters.
- **Service rewrite** — reuse existing Tone, Tempo, Signature, Sampler, Transport, and Metronome services; limit service changes to necessary integration such as applying current BPM to transport timing.
- **Studio changes or asset invention** — Studio is reference-only; do not modify it or fabricate sample assets.
- **Commit or push** — this document is a plan only; the `PLACEHOLDER` commit is not authorization to create a commit now.

### Evidence

- **Visible progress** — pressing Start shows playback active and advances the displayed beat repeatedly; Stop ends playback and resets the display to beat 1.
- **Audible repetition** — a manual browser check confirms repeated ordinary beat samples and the measure-start sample on beat one when both approved assets are available.
- **Automated coverage** — focused tests verify UI/service integration and scheduled beat progression; tests clearly distinguish mocked assertions from real-device listening evidence.
- **Package checks** — lint, type-check, tests, and build pass for `$APP`.

### Findings

- **Existing integration gap** — `VisualizationScreen` renders a Start Metronome button with no handler, while `AudioProof` separately starts a short oscillator and does not call `metronomeService`.
- **Services exist** — the metronome service already awaits Tone startup, schedules a repeating quarter-note callback, updates a reactive current beat, wraps by signature numerator, and resets on stop.
- **Tempo is not applied** — `tempoService` defaults to 100 BPM but currently does not update `Tone.Transport.bpm`; `MetronomeService` does not receive tempo and `TransportService` exposes no tempo setter. The proof must add a narrow service bridge and apply 100 BPM before transport start.
- **Signature denominator is not applied** — the current metronome wraps beats using the signature numerator and Transport schedules `'4n'` regardless of denominator. This works for the default 4/4 proof; support for other denominators is not established by existing services and remains deferred.
- **Sample assets unverified** — the Metro audio service expects loaded sample sources but no sample files appeared in the inspected service tree. Studio code references `click.wav` and `wood.mp3`; that reference does not establish Metro availability.
- **MVP stop behavior** — the UX MVP requires Stop to halt playback and reset visualization to beat 1.

### Decisions

- **Defaults and wiring** — keep the current `100 BPM` and `4/4` service defaults. Explicitly apply the BPM accessor's value to Tone.Transport through the transport service before starting; use the existing quarter-note schedule for denominator 4 and do not imply general denominator handling.
- **Minimal progress** — show current beat out of the configured numerator and a simple playing/stopped indication, rather than implement full Flash.
- **Beat-one sample** — prefer the measure-start sample on beat one and ordinary sample on remaining beats, reusing existing sampler fallback semantics.
- **Asset gate** — do not invent or presume sample files; require an identified, playable, approved sample source before asserting audible completion.
- **Scheduling** — keep the existing quarter-note repeating schedule for the default 4/4 configuration; broader denominator-sensitive timing remains a separate decision.
- **Durable control wiring** — treat this proof as the first use of the lasting `metronomeService` playback path; later Start/Stop controls should reuse it rather than add parallel orchestration.
- **Sequence gate** — capture human listening evidence before advancing to detailed Flash integration and settings decisions.

### Follow Ups

- **Full Flash experience** — continue with the separate Phase 3 plans for Flash rendering and visual state.
- **Settings overlay** — implement editable BPM/signature separately.
- **Sample asset ownership** — resolve and document sample sources and licensing if no approved assets are available in Metro.

### Feedback

- None.
