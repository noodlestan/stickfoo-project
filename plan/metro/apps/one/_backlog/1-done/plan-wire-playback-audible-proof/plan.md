# Plan: Wire Playback Services for Audible Proof

**ID:** `wire-playback-audible-proof`

**Status:** `DONE`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Connect the existing playback services to the Visualization screen so Start Metronome produces repeating audible beats and visible beat progress.

**Description:** Deliver one Phase 3 vertical slice using the existing Tone, Tempo, Signature, Sampler, Transport, and Metronome services, guided by completed analyses of the two existing POCs, with a minimal playback progress display and tests.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the work-item changes through a series of iterations and commits with detailed instructions.

---

## Path Variables

| Variable           | Resolved Path                                    | Purpose                                                                 |
| ------------------ | ------------------------------------------------ | ----------------------------------------------------------------------- |
| `$WORKSPACE`       | Workspace root                                   | Shared workspace and verification command context.                      |
| `$PROJECT`         | `checkouts/stickfoo-project/plan/metro/apps/one` | Planning artefacts and product knowledge.                               |
| `$METRO`           | `checkouts/stickfoo-metro`                       | Metro implementation repository.                                        |
| `$APP`             | `$METRO/apps/one`                                | Metro One application package to change and verify.                     |
| `$STUDIO`          | `checkouts/studio/apps/sandbox`                  | Comparison reference for existing Tone.js patterns and sample mappings. |
| `$SOURCES`         | Parent directory of `$WORKSPACE`                 | Read-only sibling POC sources.                                          |
| `$STACKFOO_STUDIO` | `$SOURCES/stackfoo-studio`                       | Read-only source of the user-approved sample files.                     |

## Summary

Wire the current Start Metronome control to the completed playback services and show the current beat while repeating audio plays. Work is limited to the Metro One application package, guided by the Metro One MVP milestone and UX, playback ADR, and architecture references, with Studio Sandbox as a non-authoritative comparison. The requester authorized reuse of Stackfoo Studio's `wood.mp3` and `click.wav` sample files. The upstream Phase 3 milestone includes this named plan as a READY item.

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
- Load Stackfoo Studio's `wood.mp3` into the ordinary slot and `click.wav` into the measure-start slot through `samplerService`.
- Present minimal beat progress and playback state; stop playback and reset displayed progress to beat 1.
- Add focused interaction coverage for service calls, repeating scheduled beats, visible beat advancement/reset, and sample selection.

**Operations:**

- Install dependencies and run package checks according to `$METRO` guidance.
- Manually verify audible playback in a browser with an audio-capable device after the approved sample files are copied into `$APP`; confirm both published asset URLs load.

**Dependencies:**

- None. The requester approved reusing Stackfoo Studio's `wood.mp3` as the ordinary beat and `click.wav` as the measure-start sound. Copy only these files into Metro One's Vite-default public directory at `$APP/public/audio/metronome/wood.mp3` and `$APP/public/audio/metronome/click.wav`; load them from `/audio/metronome/wood.mp3` and `/audio/metronome/click.wav` respectively. No Metro-specific asset convention was found; this destination relies on Vite's default `publicDir`. Do not modify the source POC. Exclude `clave.wav`, which has no discovered use in the inspected POC playback path. The files' provenance/licensing remains unknown; record that accurately and do not claim a license.

## Execution Context

Planning is maintained under `$PROJECT`; implementation and package verification are performed in `$METRO` under `$APP`. `$STUDIO` and `$STACKFOO_STUDIO` are read-only references; only the two user-approved sample files may be copied from `$STACKFOO_STUDIO` into `$APP`.

## Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Analyze Stackfoo Studio Audio POC — `$PROJECT/_backlog/1-done/plan-analyze-stackfoo-studio-audio-poc/plan.md`
- Plan: Analyze Studio Sandbox Playback and Visualization POC — `$PROJECT/_backlog/1-done/plan-analyze-studio-sandbox-poc/plan.md`

## Required Skills

- `write-plan` — `$WORKSPACE/.agents/skills/write-plan/SKILL.md`
- `render-template` — `$WORKSPACE/.agents/skills/render-template/SKILL.md` (only if rendering from the project template during later refinement)

## Domains

- Plans — `$WORKSPACE/.agents/domains/plans/index.md`
- Work — `$WORKSPACE/.agents/domains/work/index.md`

## Resource Kinds in Scope

- Application — `$DOMAINS/applications/index.md`

## Workflows

- Planning Work — `$WORKSPACE/.agents/domains/work/workflows/planning-work/workflow.art`
- Delegating Work — `$WORKSPACE/.agents/domains/work/workflows/delegating-work/workflow.art`
- Executing Work — `$WORKSPACE/.agents/domains/work/workflows/executing-work/workflow.art`

## Workflow Operations

- Planning Work — Contextualizing Work Item, Drafting Work Item, Planning Work Item, Writing Commit Message, Validating Work Item.
- Delegating Work — Validating Delegation, Delegating Instructions, Verifying Delegation Result, Integrating Delegation.
- Executing Work — Preparing Execution, Setting Up, Executing Work Step, Verifying Step, Verifying Completion, Finalizing Execution, Reporting Execution.

## Knowledge

- Design: UX MVP — `$PROJECT/knowledge/design/ux-mvp.md`
- Design: Metro One Application Structure — `$PROJECT/knowledge/design/overview.md`
- Design: Metro One Components — `$PROJECT/knowledge/design/components.md`
- ADR: Metro One Tone.js Playback Services — `$PROJECT/knowledge/adr/tonejs.md`
- Example Application: Studio Sandbox — `$STUDIO/src/audio/`
- Research: Stackfoo Studio audio POC and sample mapping — `$PROJECT/knowledge/research/stackfoo-studio-audio-poc.md`

## Items:

| Iteration / Instructions                                          | Status |
| ----------------------------------------------------------------- | ------ |
| Iteration: Wire Playback for Audible Proof (inlined in iteration) | `DONE` |

### Iteration: Wire Playback for Audible Proof

**Id:** `wire-playback-audible-proof`

**Status:** `DONE`

**Purpose:** Turn the currently inert Start Metronome control into a small, testable end-to-end playback slice.

**Description:** Integrate the existing playback services with the Visualization screen, explicitly bridge tempo to Tone.Transport, use the established 100 BPM and 4/4 defaults, load verified samples, and expose current-beat progress without implementing the full Flash design.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Metro One has no documented app-specific public-asset convention or existing `public/` directory; its Vite configuration does not override the default `publicDir`. Create `$APP/public/audio/metronome/` and copy only `$STACKFOO_STUDIO/src/samples/wood.mp3` to `$APP/public/audio/metronome/wood.mp3` and `$STACKFOO_STUDIO/src/samples/click.wav` to `$APP/public/audio/metronome/click.wav`. Vite publishes these at `/audio/metronome/wood.mp3` and `/audio/metronome/click.wav` respectively. The Metro checkout contains no audio media files; service-test strings are fixtures, not shipped assets.
- Load `/audio/metronome/wood.mp3` into the ordinary slot and `/audio/metronome/click.wav` into the measure-start slot. Do not copy `clave.wav` (no use was found in the inspected POC playback path), and do not modify the source POC. Research found no provenance/license evidence; the requester's authorization is the project-use decision, not a basis for claiming the files have a particular license.
- Wire screen startup through `metronomeService.start()` so Tone context startup remains initiated by the user gesture. The current `MetronomeService` does not depend on `TempoService`, and `TransportService` only starts/stops and schedules a fixed `'4n'` repeat. Add the narrowest service-level bridge: provide tempo to metronome orchestration and a transport operation that sets `Tone.Transport.bpm.value` from `tempoService.bpm()` after Tone is ready and before playback starts. Keep Tone.Transport access inside its service; do not imply the BPM is already connected.
- Use the existing signature service and 4/4 defaults for the repeating beat cycle: the metronome's signature numerator drives the beat count, and a quarter-note repeat is the correct beat interval for the default denominator 4. Do not claim denominator-aware scheduling for other signatures; defer that broader behavior with settings decisions.
- Load the copied `wood.mp3` and `click.wav` into the existing ordinary and measure-start sampler slots respectively. Confirm ordinary beats sound and beat one prefers the measure-start sound, with the sampler's documented ordinary-sample fallback when the measure-start slot is not ready.
- Wire the existing Start Metronome control to `metronomeService`. Remove the separate oscillator test-tone control from the primary Visualization flow; do not repurpose it as metronome playback.
- Show a compact progress label such as `Beat {currentBeat} of {signatureService.num()}` plus playing/stopped state. Subscribe to the metronome's reactive accessors so the value advances on scheduled beats and returns to beat 1 after Stop. Do not implement Flash's full-screen beat layout, colour states, or typography.
- Provide Stop behavior for this slice so the repeating schedule can be ended and reset; prevent duplicate starts while playback is active and surface a useful failure state if Tone startup rejects.
- Add focused UI tests with existing Tone, Sampler, and Transport test doubles: verify Start invokes the service, scheduled callback updates visible beat, beat one and ordinary beats request the expected sample path, Stop resets to beat 1, and rejected startup does not leave the UI claiming playback is active.
- Run the Metro One package test, type-check, lint, and build checks. Confirm the build output contains both files at `dist/audio/metronome/wood.mp3` and `dist/audio/metronome/click.wav`. Separately record a manual browser listening check that confirms both URLs load and the samples play, because mocked tests cannot establish audible output. This plan implements and verifies Start/Stop/reset and requires listening to that behavior; human acceptance is the gate before later detailed Flash/settings planning, not a blocker for this slice.

**Instructions:**

Execute the Changes listed above in `$APP` (inside `$METRO`); treat `$STUDIO` and `$STACKFOO_STUDIO` as read-only references and do not move this plan or edit the milestone/index.

Before starting:

- Follow the Metro repository/package setup instructions in `$METRO/_guide.md` and `$APP/_guide.md` (run `npm ci` from `$METRO` if dependencies are not installed).
- Confirm the only sample files copied are the two requester-authorized files named above; keep provenance/license status unknown.

After executing:

- Run the Metro One package checks from `$APP`: `npm run lint`, `npm run type-check`, `npm run test -- --run`, and `npm run build` (or the package-equivalent commands). Confirm `dist/audio/metronome/wood.mp3` and `dist/audio/metronome/click.wav` exist after build.
- Record a manual browser listening check (separate from mocked tests) confirming both published URLs load and audible ordinary/measure-start playback works for Start/Stop/reset.
- Commit `wire-playback-audible-proof` locally only if checks pass, using the commit blueprint message and `MANUAL` policy; do not push.

**Dependencies:**

- Both POC analysis plans are `DONE`; apply their evidence and decisions before implementing the audible slice.
- No prior implementation plan blocks service wiring: Phase 2 playback services and Phase 1 screen shell are already marked DONE in the milestone. Later detailed Flash/settings plans should retain and build on this proof's metronome-service integration; this iteration itself implements Start/Stop/reset.
- **User-approved sample files** — `wood.mp3` and `click.wav` are available in the read-only Stackfoo Studio source and authorized for this project; copy them into the app using its existing asset convention. Their source/license provenance remains unknown and must not be overstated.

#### Commits:

| ID                            | Repository / Checkout / Branch               | Policy   | Commit message                                      | Hash                                       | Status      |
| ----------------------------- | -------------------------------------------- | -------- | --------------------------------------------------- | ------------------------------------------ | ----------- |
| `wire-playback-audible-proof` | Stickfoo Metro / `$METRO` / (current branch) | `MANUAL` | `build(playback): Wire the audible playback proof.` | `0231915e2c86aa0286a86cecf194383534ccf874` | `COMMITTED` |

`MANUAL` means the worker may create this implementation commit locally after the planned checks pass; it does not authorize pushing. Pushing requires requester instruction. The commit message follows the workspace format and allowed `build` / feature-scope pairing.

### Work

#### Next

Requester manually tested commit `0231915e2c86aa0286a86cecf194383534ccf874`: the metronome plays a 4-beat loop and Start/Stop work as expected. Human listening evidence accepted; continue with Phase 3 Flash planning.

#### Blockers

- None. The requester authorized reuse of the Stackfoo Studio `wood.mp3` and `click.wav` files; their provenance/license details remain unknown and must be represented accurately.

---

## Operating Instructions

- **Setting Up:** Follow the Metro repository and package setup instructions before running checks.
- **Verifying Completion:** Run the Metro One package lint, type-check, unit tests, and build. A browser listening check is separately required to establish actual audible output.
- **Writing Commit Message:** Use the commit blueprint above and follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art`; local commit only, with no push absent requester instruction.

## Coordination

### Not In Scope

- **Full Flash redesign** — no full-screen beat spaces, colour transitions, typography treatment, or accessibility/contrast design; this is a minimal status/progress proof only.
- **Settings editing** — no BPM or time-signature input controls; retain existing service defaults.
- **Additional playback features** — no pause, seek, subdivisions, muting, patterns, loop editing, or elapsed/bar counters.
- **Service rewrite** — reuse existing Tone, Tempo, Signature, Sampler, Transport, and Metronome services; limit service changes to necessary integration such as applying current BPM to transport timing.
- **Reference-source changes or asset invention** — do not modify Studio Sandbox or Stackfoo Studio, and do not fabricate samples; copy only the two explicitly authorized files into `$APP`.
- **Commit or push during planning** — this document is a plan only. The implementation commit is permitted locally under the `MANUAL` policy after checks; pushing requires requester instruction.

### Evidence

- **Visible progress** — pressing Start shows playback active and advances the displayed beat repeatedly; Stop ends playback and resets the display to beat 1.
- **Audible repetition and asset publication** — build output contains both assets at the specified `dist/audio/metronome/` paths; a manual browser check confirms both URLs load and repeated `wood.mp3` ordinary beats and the `click.wav` measure-start sound on beat one. **Manual listening evidence is `PENDING HUMAN EVIDENCE`** — in a real browser with audio output, confirm `/audio/metronome/wood.mp3` and `/audio/metronome/click.wav` load, Start plays repeating ordinary beats at 100 BPM with `click.wav` on beat 1 and visible beat advancement through 4/4, and Stop halts audio and resets to Beat 1. Headless checks and mocks do not establish audible output.
- **Automated coverage** — focused tests verify UI/service integration, scheduled beat progression, sample paths for beat one and ordinary beats, duplicate-start guard, Stop/reset, and rejected startup; tests clearly distinguish mocked assertions from real-device listening evidence.
- **Package checks** — worker reported and reviewer reproduced `npm run lint`, `npm run type-check`, `npm run test` (8 files / 64 tests), and `npm run build` as PASS from `$APP`; `dist/audio/metronome/wood.mp3` and `dist/audio/metronome/click.wav` exist after build.
- **Delegation review** — `review-work` verdict `PASS`, next move `integrate`; no `MUST` or `SHOULD` findings. Review verified the local commit, scope, tempo bridge, sample mapping, Start/Stop/reset behavior, duplicate-start guard, rejected-startup state, scope discipline, and reproduced checks.

### Findings

- **Existing integration gap** — `VisualizationScreen` renders a Start Metronome button with no handler, while `AudioProof` separately starts a short oscillator and does not call `metronomeService`.
- **Services exist** — the metronome service already awaits Tone startup, schedules a repeating quarter-note callback, updates a reactive current beat, wraps by signature numerator, and resets on stop.
- **Tempo is not applied** — `tempoService` defaults to 100 BPM but currently does not update `Tone.Transport.bpm`; `MetronomeService` does not receive tempo and `TransportService` exposes no tempo setter. The proof must add a narrow service bridge and apply 100 BPM before transport start.
- **Signature denominator is not applied** — the current metronome wraps beats using the signature numerator and Transport schedules `'4n'` regardless of denominator. This works for the default 4/4 proof; support for other denominators is not established by existing services and remains deferred.
- **Sample sources** — Metro One contains no audio media files; the requester authorized `wood.mp3` for ordinary beats and `click.wav` for measure-start, copied from Stackfoo Studio. Their provenance/license remains unknown; `clave.wav` is excluded because no playback use was found.
- **MVP stop behavior** — the UX MVP requires Stop to halt playback and reset visualization to beat 1.
- **Deferred review NITPICKs** — optional chaining remains on required `tempoService`/`transportService` dependencies in `createMetronomeService.ts`, and unused oscillator mock exports remain in `toneMock.ts` after `AudioProof` removal. Both are non-blocking and no corrective work is scheduled.

### Decisions

- **Defaults and wiring** — keep the current `100 BPM` and `4/4` service defaults. Explicitly apply the BPM accessor's value to Tone.Transport through the transport service before starting; use the existing quarter-note schedule for denominator 4 and do not imply general denominator handling.
- **Minimal progress** — show current beat out of the configured numerator and a simple playing/stopped indication, rather than implement full Flash.
- **Beat-one sample** — prefer the measure-start sample on beat one and ordinary sample on remaining beats, reusing existing sampler fallback semantics.
- **Asset decision** — use the requester's explicitly authorized Stackfoo Studio samples (`wood.mp3` ordinary, `click.wav` measure-start), copy them to the specified Vite-default `$APP/public/audio/metronome/` paths, and preserve the research's unknown provenance/license status without claiming a particular license.
- **Scheduling** — keep the existing quarter-note repeating schedule for the default 4/4 configuration; broader denominator-sensitive timing remains a separate decision.
- **Durable control wiring** — this proof wires the existing Start Metronome control to the lasting `metronomeService` path and implements Stop/reset; do not add parallel orchestration.
- **Sequence gate** — capture human listening evidence for this Start/Stop slice before advancing to later detailed Flash/settings planning.

### Follow Ups

- **Full Flash experience** — continue with the separate Phase 3 plans for Flash rendering and visual state.
- **Settings overlay** — implement editable BPM/signature separately.
- **Sample provenance** — retain the documented unknown source/license status for the POC audio; do not infer a license from inclusion or from the requester's project-use authorization.

### Feedback

- **Test command** — `$APP`'s `test` script already appends `--run`; use `npm run test`. The plan's `npm run test -- --run` form double-flags `vitest` and is not usable in this package. The reviewer reproduced the package-equivalent command successfully.
