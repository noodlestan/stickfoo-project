# Roadmap: Metro One

Roadmap ideas are future possibilities, not MVP commitments. Ordering beyond metronome first, then pattern mode, then song mode, remains open.

Each feature is captured as a **feature card** with a stable `id`, user value, dependencies/readiness, and verification method (ear/browser/test). Status: `candidate` (in backlog), `prototype` (spike in the prototype milestone), `selected` (in the next product milestone), `deferred`.

## Metronome Setup

### `save-setup` — Save and recall named setups

- **Status:** `candidate`
- **Value:** A practising user switches between grooves/editions in one tap instead of re-entering tempo, signature, and beat unit every session.
- **Depends on:** An app-owned song/setup store (debt card `audio-services-provider` provides the composition seam first).
- **Verify:** browser — save a setup, reload, recall it, playback matches.

### `browse-setups` — Browse saved setups

- **Status:** `candidate`
- **Value:** Saved setups are discoverable and manageable, not just recallable by name.
- **Depends on:** `save-setup`.
- **Verify:** browser list/recall flow at narrow viewport.

## Play and Tempo Controls

### `tempo-slider` — BPM range slider with text editing

- **Status:** `candidate`
- **Value:** Fast, tactile tempo changes during practice without typing.
- **Depends on:** none.
- **Verify:** browser + existing live-tempo behaviour (Transport sync effect).

### `tempo-steppers` — `+1`, `+5`, `-1`, `-5` BPM buttons

- **Status:** `candidate`
- **Value:** Precise small tempo increments while playing.
- **Depends on:** none.
- **Verify:** browser clicks apply live.

### `bar-counter` — Bar count and elapsed time

- **Status:** `candidate`
- **Value:** Practice sessions are measurable in bars/time.
- **Depends on:** `CurrentMeasure`/`loopCount` already exist; needs display wiring.
- **Verify:** browser — counter advances per loop, elapsed derives from play state.

### `pause` — Pause without resetting bar number or elapsed time

- **Status:** `candidate`
- **Value:** Stop and resume a practice run where they left off.
- **Depends on:** `getLoopWindow` honouring loop subranges (Transport currently has pause+rewind `stop()` only); bar-counter state.
- **Verify:** browser pause/resume across a tempo change.

## Additional Settings

### `accents` — Beat accents (toggle, defaults, editor)

- **Status:** `candidate` — **trust fix, do first**
- **Value:** Users can silence the inherited PoC accent pattern (e.g. velocity-1 beats 4 and 6 in 7/4) or design their own; the beat-4 loudness surprise becomes an intentional, visible setting.
- **Scope (split into three layers, ship in this order):**
  1. `accentsEnabled` toggle, **default off** — when off, no accent velocities (ordinary beats unified). Beat 1's distinct measure-start sample stays (decide explicitly whether its volume also normalizes; default: sample stays distinct, accent velocity is what the toggle controls).
  2. Factory defaults from the ported PoC table (`steps[num]` in `getMetronomeNotes.ts`) used to populate the pattern on first enable.
  3. Accent editor UI: per-beat toggles for the current numerator, preset buttons (group-in-2s/3s/default), reset-to-default, live preview. Storage decision: on the song part (like signature/tempo) vs per-numerator — recommend song part so it composes with `save-setup`.
- **Depends on:** none for layer 1; editor layer benefits from `audio-services-provider` (owned settings state).
- **Verify:** browser listening at 4/4, 7/4, 12/8 with accents off/on; unit tests for note velocities.

### `subdivisions` — Subdivision selection

- **Status:** `candidate`
- **Value:** Click only eighths/sixteenths patterns or mute downbeats per practice need.
- **Depends on:** `accents` (shared per-beat pattern model).
- **Verify:** browser listening per subdivision setting.

### `tempo-automation` — Change tempo every N bars

- **Status:** `candidate`
- **Value:** Gradual tempo ramps for endurance practice.
- **Depends on:** looping/bar counting; conflicts with live-tempo semantics (define precedence).
- **Verify:** browser over several loops.

### `muting` — Beat and bar muting

- **Status:** `candidate`
- **Value:** Silent beats/bars for internal-pulse training.
- **Depends on:** `accents` pattern model (mute is velocity 0 in the same editor).
- **Verify:** browser listening.

## Visualisation

### `flash-options` — Extend Flash with colour and display options

- **Status:** `candidate`
- **Value:** Users tune contrast/size to their environment.
- **Depends on:** none.
- **Verify:** browser at narrow/wide viewports.

### `physical-metronome` — Swinging-arm physical metronome

- **Status:** `prototype`
- **Value:** A second, analog-feel visualisation mode.
- **Depends on:** Flash transport-time wiring (exists).
- **Verify:** browser animation sync with clicks at several BPMs.

### `led-visualisation` — LED visualisation

- **Status:** `prototype`
- **Value:** High-contrast peripheral beat indication.
- **Depends on:** Flash transport-time wiring (exists).
- **Verify:** browser sync with clicks.

## Samples

### `sample-selection` — Select predefined samples

- **Status:** `candidate`
- **Value:** Choose click sounds per beat role instead of one fixed pair.
- **Depends on:** `accents` pattern model (sample per beat role).
- **Verify:** browser — selected sample audible on the right beats.

### `sample-level` — Set sample sound level

- **Status:** `candidate`
- **Value:** Balance click vs measure-start loudness.
- **Depends on:** `sample-selection` or independent gain in Sampler.
- **Verify:** browser relative loudness.

### `sample-upload` — Upload and record samples

- **Status:** `candidate` (later)
- **Value:** Use your own click sounds/recorded patterns.
- **Depends on:** `sample-selection`; storage/licensing decisions.
- **Verify:** browser import + playback; provenance recorded.

## Pattern Mode

### `pattern-lines-ui` — Select samples per pattern line; add/edit pattern lines

- **Status:** `candidate` (later milestone)
- **Value:** Drum-machine-style per-step patterns.
- **Depends on:** Transport scheduler intervals (`sixteenth`/`frame` schedules exist as pure math), `sample-selection`, `save-setup` storage.
- **Verify:** browser step playback matches the grid.

### `pattern-persistence` — Save and load patterns

- **Status:** `candidate` (later milestone)
- **Value:** Patterns survive reloads and are shareable.
- **Depends on:** `pattern-lines-ui`, `save-setup`.
- **Verify:** browser save/reload/playback.

## Song Mode

### `song-sequencing` — Sequence patterns with repetitions

- **Status:** `candidate` (later milestone)
- **Value:** Full practice routines: grooves switching every X measures.
- **Depends on:** `pattern-lines-ui`; Timeline arrangement model already supports repeats/multi-part (unit-tested, unproven by ear — debt D5).
- **Verify:** browser over a multi-section routine.

### `song-browse` — Save, browse, and recall songs

- **Status:** `candidate` (later milestone)
- **Value:** Routines are reusable like setups.
- **Depends on:** `save-setup`, `song-sequencing`.
- **Verify:** browser save/recall/playback.

### `song-visualisation` — Visualise the song sequence while it plays

- **Status:** `candidate` (later milestone)
- **Value:** See current section/pattern during playback.
- **Depends on:** `CurrentMeasure` adopting the sounding snapshot (debt D6) or a snapshot accessor.
- **Verify:** browser highlight follows playback.

## Technical Debt (first-class roadmap cards)

### `audio-services-provider` — Provider-owned AudioServices context

- **Status:** `selected` — **first plan of the next milestone**
- **Value:** Factories run only inside a provider context value factory; screens/settings consume via a public `useAudioServices()` hook. No import-time singletons, no BPM-reach-through workarounds in consumers.
- **Scope:** Single `AudioServicesProvider` (per the align pattern, flattened): `contexts/` value factory creating the full graph once (SongParts → Song → Signature → Timeline → Transport → Metronome/CurrentMeasure, seeded) and returning a typed bundle; `private/providers/` with the Solid context constant + private hooks hidden (never exported from the public index); `providers/` with the provider component + public `useAudioServices()` hook. All `export const …Service = create…()` singleton lines are removed from service `index.ts` files; `SettingsForm`/`VisualizationScreen` (and their tests, via a test provider/harness) consume the hook. No plural module directories — one provider, kept flat.
- **Depends on:** none. **Unblocks:** `accents` editor state, `save-setup` store, signature-push inversion.
- **Verify:** full suite green; no `*Service` singleton exports remain (`grep` proof); browser smoke (settings open/edit, play/stop).

### `signature-push-inversion` — Transport emits, app owns the sounding signature

- **Status:** `selected` — second plan position in the next milestone (kept alongside the provider work)
- **Value:** One owner for the sounding signature; measure/loop events flow out of Transport instead of Transport writing the store, so future edit paths (setups loader, accents) cannot reintroduce stale-display bugs.
- **Scope:** Transport exposes measure/loop events (or a sounding-snapshot accessor the app subscribes to); the app/provider layer syncs the sounding store. Paired with `audio-services-provider` so the sync owner lives in the provider composition.
- **Depends on:** `audio-services-provider`.
- **Verify:** existing suite green incl. stopped-edit/next-loop pins; browser flash-back regression check.

### `tsconfig-strictness` — Remove app tsconfig overrides

- **Status:** `candidate` (small, any time)
- **Value:** The shared `@noodlestan/tsconfig` strictness applies unmodified; overrides in `apps/one/tsconfig.json` (`declaration`, `noPropertyAccessFromIndexSignature`, `noUncheckedIndexedAccess`) were added to avoid refactoring.
- **Scope:** SCSS-module typing so `styles.BeatSpaces`/`styles.Flash` resolve as known keys (or bracket access), bracket access on handler records in tests, explicit return-type annotation on the Tone context mocks (TS2742). Then delete the three overrides.
- **Verify:** `tsc --noEmit` clean with overrides removed; full CI green.

### `library-extraction` — Extract music-time / timeline / transport-scheduler packages

- **Status:** `candidate` (later milestone)
- **Value:** The ported layer powers other musical apps without a second rewrite.
- **Depends on:** `audio-services-provider`, `signature-push-inversion`, transport injection (Tone `getTransport()`/`getDraw()` injected into the factory), `time/` folder-cycle break (done in the architecture milestone; verify at extraction time).
- **Verify:** extraction spike consumer app compiles against the packages.

### `mock-fidelity` — Transport double contract fidelity

- **Status:** `candidate` (ongoing)
- **Value:** Mock-land stops hiding real Tone defects (it hid two during the port).
- **Scope:** Argument-faithful `getTicksAtTime`, Tone-accurate `loopStart` domains, loop-stamp modelling — incremental, driven by each new timing feature's tests. Browser listening remains the oracle for timing (see `design/testing-and-mocking.md`).
- **Depends on:** none.
- **Verify:** each timing fix lands with a contract test that fails on the old double semantics.

## Selection for the Next Milestone (proposal)

**Milestone: Metronome Essentials + Accents** (name provisional), in order:

1. `audio-services-provider` (debt, first) → 2. `signature-push-inversion` (debt) → 3. `accents` layers 1–2 (toggle + defaults; editor UI as a following plan) → 4. `save-setup` → 5. `tempo-slider` + `tempo-steppers` → 6. `bar-counter`. `pause` only if `bar-counter` lands early. Prototype spikes (`physical-metronome`, `led-visualisation`) run in the prototype milestone in parallel and feed later selection. Everything else stays `candidate` for the milestone after.
