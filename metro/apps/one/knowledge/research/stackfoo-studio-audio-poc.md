# Stackfoo Studio Audio POC Research

## Scope and method

This is a static, read-only comparison of Stackfoo Studio's Preact/Zustand/Tone audio POC with Metro One's audio services and current screen. POC citations use `$STACKFOO_STUDIO/...`; Metro One citations use `$APP/...`. Source links identify paths and line ranges where available.

The POC source tree and hidden files were inventoried, and the audio hooks, stores, panels, sample imports, README, and package metadata were read. Metro One review was limited to `$APP/src` and `$APP/package.json`. Asset metadata was inspected with `file`, Python's standard-library `wave` reader, and a read-only MPEG frame-header scan. `ffprobe` was unavailable. No application was launched and no tests or builds were run; runtime audio behavior is therefore not verified.

## Architecture and state

### Stackfoo Studio observations

- The POC declares Preact 10.13.1, Zustand 4.3.8, and Tone 14.8.49 as dependencies; the README describes the same stack (`$STACKFOO_STUDIO/package.json:12-22`, `$STACKFOO_STUDIO/README.md:5-10`).
- `App` selects the splash or main screen from the Tone store's `isReady` flag. The splash button calls `context.resume()` through `setIsReady`; the main screen then renders the `TimeStack`, which contains the transport and metronome panels (`$STACKFOO_STUDIO/src/app.tsx:9-13`, `$STACKFOO_STUDIO/src/stores/toneStore.tsx:9-15`, `$STACKFOO_STUDIO/src/screens/SplashScreen/SplashScreen.tsx:10-25`, `$STACKFOO_STUDIO/src/stacks/TimeStack/TimeStack.tsx:7-17`).
- Zustand stores hold tempo, signature, and the UI-facing `isPlaying` flag. Tempo updates also write `Transport.bpm.value`; numerator/divider updates write `Transport.timeSignature = num / (div / 4)` (`$STACKFOO_STUDIO/src/stores/tempoStore.tsx:14-24`, `$STACKFOO_STUDIO/src/stores/signatureStore.tsx:18-35`, `$STACKFOO_STUDIO/src/stores/transportStore.tsx:3-13`).
- `useMetronome` owns local enabled/readiness state and a Tone `Sampler`. It loads `click.wav` at C1 and `wood.mp3` at C2, then marks itself ready on Tone's sampler `onload` callback (`$STACKFOO_STUDIO/src/hooks/useMetronome.ts:6-43`).
- The stores for tracks, lanes, parts, channels, and instruments contain example data, but the inspected metronome playback path does not consume them. The example `nena` instrument hook schedules a repeating callback that logs position; it does not trigger an instrument sound (`$STACKFOO_STUDIO/src/stores/tracksStore.tsx:9-20`, `$STACKFOO_STUDIO/src/stores/lanesStore.tsx:9-17`, `$STACKFOO_STUDIO/src/stores/partsStore.tsx:9-27`, `$STACKFOO_STUDIO/src/stores/channelsStore.tsx:9-13`, `$STACKFOO_STUDIO/src/stores/instrumentsStore.tsx:9-15`, `$STACKFOO_STUDIO/src/instruments/nena/useInstrumentNena.ts:4-18`).

### Metro One observations

- Metro One uses SolidJS signals behind small audio-service interfaces and Tone.js 14.9.17 (`$APP/package.json:43-50`). Tone startup is lazy and coalesces concurrent startup calls while resuming the audio context (`$APP/src/app/audio/services/Tone/createToneService.ts:5-35`).
- `createMetronomeService` receives Tone, signature, sampler, and transport services. It tracks playing/current-beat state, waits for Tone startup before scheduling, uses a generation counter to avoid starting after a stop during asynchronous startup, and unschedules/stops/resets on stop (`$APP/src/app/audio/services/Metronome/createMetronomeService.ts:5-60`).
- The transport adapter wraps Tone's global transport and repeats a callback at `'4n'`; the metronome passes Tone's scheduled audio time to the sampler (`$APP/src/app/audio/services/Transport/createTransportService.ts:5-27`, `$APP/src/app/audio/services/Metronome/createMetronomeService.ts:15-22`).
- Metro One has service tests for startup, scheduling, sample selection, stop/reset, and audio-time forwarding. These use mocks and establish tested service contracts, not actual browser playback or timing (`$APP/src/app/audio/services/Metronome/createMetronomeService.test.ts:38-50`, `:52-97`, `:99-170`, `$APP/src/app/audio/services/Sampler/createSamplerService.test.ts:88-176`).

## Scheduling and transport

### Stackfoo Studio

- The transport panel toggles Tone `Transport.start()`/`pause()` and synchronizes a Zustand boolean; rewind assigns `Transport.position = 0` (`$STACKFOO_STUDIO/src/hooks/useTransport.ts:5-24`). The panel polls position with a Tone `Loop` at `16n` and displays a formatted position (`$STACKFOO_STUDIO/src/panels/TransportPanel/TransportPanel.tsx:15-33`, `:35-49`).
- The metronome only schedules while the shared transport is playing, its local enable toggle is on, and `mute` is false. It repeats at `${div}n`, beginning at zero, and clears the repeat event when the effect is cleaned up or its dependencies change (`$STACKFOO_STUDIO/src/hooks/useMetronome.ts:71-79`).
- The panel passes `isDetecting` from tap-tempo detection as the hook's `mute` argument. Thus, source code shows tap-tempo collection suppressing this metronome schedule; it is not a separate user-selected mute control (`$STACKFOO_STUDIO/src/panels/MetronomePanel/MetronomePanel.tsx:24-30`).
- The repeat callback receives Tone's scheduled `time` and forwards it to `triggerAttackRelease`, but derives beat/subdivision from `Transport.position` instead of from that callback time (`$STACKFOO_STUDIO/src/hooks/useMetronome.ts:45-69`). Whether this position read corresponds to each scheduled event under Tone's look-ahead scheduling needs runtime verification.
- The transport effect's cleanup returns `loop.dispose` rather than calling it (`$STACKFOO_STUDIO/src/panels/TransportPanel/TransportPanel.tsx:28-33`). Static inspection therefore does not show explicit disposal of the loop; verify cleanup behavior at runtime or correct it before relying on unmount lifecycle cleanup.
- Rewind changes position but does not change `isPlaying` or stop the transport. Whether playback resumes from zero without a perceptible interruption is runtime behavior (`$STACKFOO_STUDIO/src/hooks/useTransport.ts:8-17`, `$STACKFOO_STUDIO/src/panels/TransportPanel/TransportPanel.tsx:19-26`).

### Metro One

- Metro One's metronome schedules once at `'4n'` and advances a counter from beat 1 through the signature numerator, wrapping back to 1 (`$APP/src/app/audio/services/Transport/createTransportService.ts:14-20`, `$APP/src/app/audio/services/Metronome/createMetronomeService.ts:15-22`).
- The signature service stores both numerator and denominator, validates supported values, and defaults to 4/4 (`$APP/src/app/audio/services/Signature/constants.ts:1-6`, `$APP/src/app/audio/services/Signature/createSignatureService.ts:11-54`). The metronome currently reads only the numerator; its transport interval remains `'4n'`. The denominator therefore has no visible effect on scheduling in the inspected service flow.
- The tempo service stores and clamps BPM (30–260, default 100), but only updates its Solid signal. The metronome has no tempo-service dependency, and the inspected Tempo service contains no Tone transport BPM write (`$APP/src/app/audio/services/Tempo/constants.ts:1-3`, `$APP/src/app/audio/services/Tempo/createTempoService.ts:6-19`, `$APP/src/app/audio/services/Metronome/types.ts:8-20`). Tempo-to-playback wiring remains an integration gap in the inspected code.

## Controls and playback mappings

### Stackfoo Studio

- The metronome panel exposes BPM (30–300), numerator (2–16), denominator options 4 and 8, an on/off button, and tap tempo (`$STACKFOO_STUDIO/src/stores/tempoStore.tsx:4-8`, `$STACKFOO_STUDIO/src/stores/signatureStore.tsx:4-10`, `$STACKFOO_STUDIO/src/panels/MetronomePanel/MetronomePanel.tsx:47-109`).
- BPM is rounded to two decimal places and clamped before updating Tone's transport BPM (`$STACKFOO_STUDIO/src/stores/tempoStore.tsx:14-23`). Tap tempo averages up to five tap timestamps, clamps the inferred BPM, and clears detection after 2.5 seconds of inactivity (`$STACKFOO_STUDIO/src/hooks/useTempoDetector.ts:5-8`, `:26-55`, `:60-77`).
- The signature divider both changes Tone's `timeSignature` value and sets the repeat interval and note duration to `${div}n` (`$STACKFOO_STUDIO/src/stores/signatureStore.tsx:18-35`, `$STACKFOO_STUDIO/src/hooks/useMetronome.ts:61-65`, `:71-79`).
- A numerator-indexed `steps` table supplies accent indices for 3–16. The callback parses `Transport.position` as bars:beats:sixteenths; source code sets velocity to 1 for a zero beat, 0.2 for nonzero subdivisions, 1 for listed accent indices, and 0.5 otherwise. It selects C1 only at zero beat/zero subdivision and C2 otherwise, mapping to click and wood samples respectively (`$STACKFOO_STUDIO/src/hooks/useMetronome.ts:9-27`, `:45-65`). The intended musical interpretation of the table and whether those indices align with the scheduled beat under all signatures are not established statically.
- Tap feedback separately loads `click.wav` at A1 and triggers it when a tap is registered, if that sampler is ready (`$STACKFOO_STUDIO/src/hooks/useAudioFeedback.ts:4-24`, `$STACKFOO_STUDIO/src/panels/MetronomePanel/MetronomePanel.tsx:24-36`).
- There is no sample selector in the inspected panel; the playback sample mapping is hard-coded in the hook. `clave.wav` is present in the sample directory but was not found in the inspected source imports/search.

### Metro One

- The sample service exposes ordinary and measure-start slots. It creates a Tone sampler per loaded slot, tracks readiness, ignores stale load callbacks, disposes a replaced sampler, and plays a ready measure-start sample on beat 1 or the ordinary sample otherwise. Playback uses C4 for `'8n'` and forwards the scheduled time (`$APP/src/app/audio/services/Sampler/constants.ts:1-4`, `$APP/src/app/audio/services/Sampler/createSamplerService.ts:18-85`).
- The metronome service supplies beat number and scheduled audio time to that sample service. The service tests confirm beat-one selection, fallback to the ordinary slot while the measure-start sample is not ready, and no playback when the selected sample is unavailable (`$APP/src/app/audio/services/Metronome/createMetronomeService.ts:15-22`, `$APP/src/app/audio/services/Metronome/createMetronomeService.test.ts:99-143`, `$APP/src/app/audio/services/Sampler/createSamplerService.test.ts:106-176`).
- The sample service accepts a source string or `AudioBuffer`, but no POC sample file is imported or loaded by the inspected Metro One source (`$APP/src/app/audio/services/Sampler/types.ts:1-8`, `$APP/src/app/audio/services/Sampler/createSamplerService.ts:34-55`).

## Sample inventory and evidence

Metadata below describes the checked-in files only. It does not establish who created them, their provenance, or permission to use them.

| Asset       | Verified metadata                                                                                                                                                                                  | Source references and use                                                                                                                                                                                                |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `click.wav` | WAVE/RIFF, PCM, 16-bit, stereo, 44,100 Hz; 48,762 frames; 1.105714 s; 195,092 bytes.                                                                                                               | `$STACKFOO_STUDIO/src/samples/click.wav`; imported at C1 by the metronome and at A1 by tap feedback (`$STACKFOO_STUDIO/src/hooks/useMetronome.ts:6-8`, `:36-43`; `$STACKFOO_STUDIO/src/hooks/useAudioFeedback.ts:4-17`). |
| `wood.mp3`  | MPEG-1 Layer III, 256 kbps, 44,100 Hz, joint stereo; 59 parsed audio frames; frame-derived duration approximately 1.541 s; 53,416 bytes. Audible duration may differ due to encoder delay/padding. | `$STACKFOO_STUDIO/src/samples/wood.mp3`; imported at C2 by the metronome (`$STACKFOO_STUDIO/src/hooks/useMetronome.ts:6-8`, `:36-43`).                                                                                   |
| `clave.wav` | WAVE/RIFF, PCM, 16-bit, stereo, 44,100 Hz; 22,050 frames; 0.500000 s; 88,930 bytes.                                                                                                                | `$STACKFOO_STUDIO/src/samples/clave.wav`; no source import was found in the inspected POC tree.                                                                                                                          |

Repository-local licensing/provenance findings:

- The POC README identifies the software stack but provides no sample attribution. The POC package metadata has no `license` field, and the hidden-aware POC inventory showed no repository `LICENSE` file or sample-specific attribution document (`$STACKFOO_STUDIO/README.md:1-10`, `$STACKFOO_STUDIO/package.json:1-24`).
- No source, creator, recording date, acquisition path, or license terms for these three audio files were found in the inspected POC files. Their provenance and licensing are **unknown**; inclusion in the repository and use in code do not establish permission.
- Metro One's app package declares MIT for that package (`$APP/package.json:10-15`), but that declaration is not evidence of a license for Stackfoo Studio's separately sourced audio files.

## Metro One comparison

| Concern                 | Stackfoo Studio POC                                                                                                                                                                                                                                           | Metro One inspected state                                                                                                                                                                                                                                                                                                                                                                                                                      |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| UI/framework and state  | Preact components with Zustand stores; hooks construct samplers and schedule directly.                                                                                                                                                                        | SolidJS UI with service interfaces and Solid signals; Tone operations are wrapped in injectable services (`$STACKFOO_STUDIO/package.json:12-22`, `$APP/package.json:43-50`, `$APP/src/app/audio/services/Metronome/types.ts:8-20`).                                                                                                                                                                                                            |
| Startup                 | A splash-screen user action resumes the Tone context before showing the main screen; sampler readiness is a separate `onload` state (`$STACKFOO_STUDIO/src/screens/SplashScreen/SplashScreen.tsx:10-25`, `$STACKFOO_STUDIO/src/hooks/useMetronome.ts:29-43`). | Tone service lazily imports Tone and resumes context when playback starts; metronome waits for startup and guards against a concurrent stop (`$APP/src/app/audio/services/Tone/createToneService.ts:9-29`, `$APP/src/app/audio/services/Metronome/createMetronomeService.ts:24-38`).                                                                                                                                                           |
| Scheduling              | POC schedules at the selected denominator and derives accent/beat data from `Transport.position`; selected samples are assigned to C1/C2.                                                                                                                     | Metro One schedules every quarter note, advances an explicit beat counter, and selects ordinary/measure-start slots. Tempo and denominator are not currently connected to this scheduling path (`$STACKFOO_STUDIO/src/hooks/useMetronome.ts:45-79`, `$APP/src/app/audio/services/Transport/createTransportService.ts:14-20`, `$APP/src/app/audio/services/Metronome/createMetronomeService.ts:15-22`).                                         |
| Current screen          | Includes BPM/meter controls, tap tempo, metronome enable, transport play/pause, and rewind.                                                                                                                                                                   | Visualization screen renders a “Start metronome” button with no handler, plus a separate “Play test tone” action. The settings dialog says metronome settings will be available later (`$STACKFOO_STUDIO/src/panels/MetronomePanel/MetronomePanel.tsx:47-109`, `$STACKFOO_STUDIO/src/panels/TransportPanel/TransportPanel.tsx:35-49`, `$APP/src/app/screens/VisualizationScreen.tsx:24-33`, `$APP/src/app/settings/SettingsDialog.tsx:16-27`). |
| Playback/UI integration | The metronome hook is used by its panel.                                                                                                                                                                                                                      | In the inspected `$APP/src`, the metronome service is constructed/exported in its service index and covered by tests, but the screen does not import it; `AudioProof` instead resumes Tone and plays a 440 Hz oscillator for 0.2 seconds (`$APP/src/app/audio/services/Metronome/index.ts:1-15`, `$APP/src/app/audio/AudioProof.tsx:6-19`, `$APP/src/app/screens/VisualizationScreen.tsx:4-29`).                                               |

## Reusable patterns, differences, and risks

### Reusable patterns

- Preserve the Metro One service boundary and dependency-injected metronome design rather than transplanting Preact/Zustand hooks. Its separation of Tone startup, transport, signature, sampler, and metronome responsibilities gives explicit seams for tests (`$APP/src/app/audio/services/Metronome/types.ts:8-20`, `$APP/src/app/audio/services/Metronome/createMetronomeService.ts:5-60`).
- Retain the scheduled audio-time handoff and explicit sample-readiness behavior when integrating sample playback (`$APP/src/app/audio/services/Metronome/createMetronomeService.ts:15-18`, `$APP/src/app/audio/services/Sampler/createSamplerService.ts:34-78`).
- The POC demonstrates a compact user-facing control set and sample-based click timbres, but its fixed sample assignment should be treated as a behavior reference, not as evidence of cleared assets (`$STACKFOO_STUDIO/src/panels/MetronomePanel/MetronomePanel.tsx:47-109`, `$STACKFOO_STUDIO/src/hooks/useMetronome.ts:36-65`).

### Differences and risks

- Metro One's visible start button is not wired to the metronome service; the working audio proof is a separate oscillator test. Shipping the service without UI wiring means the visible control does not yet start the metronome (`$APP/src/app/screens/VisualizationScreen.tsx:24-29`, `$APP/src/app/audio/AudioProof.tsx:6-19`).
- Tempo state currently does not drive Tone's playback tempo, and signature denominator is stored but does not change Metro One's quarter-note schedule. A UI could appear to accept values without changing playback as users expect (`$APP/src/app/audio/services/Tempo/createTempoService.ts:6-19`, `$APP/src/app/audio/services/Metronome/types.ts:8-20`, `$APP/src/app/audio/services/Transport/createTransportService.ts:14-20`, `$APP/src/app/audio/services/Signature/createSignatureService.ts:25-33`).
- The POC's use of global transport position within a scheduled callback, its `Loop` cleanup expression, and its accent indexing need runtime validation before copying their behavior (`$STACKFOO_STUDIO/src/hooks/useMetronome.ts:45-69`, `$STACKFOO_STUDIO/src/panels/TransportPanel/TransportPanel.tsx:28-33`).
- No POC sample license or provenance evidence was found. Reuse creates a legal/attribution risk until the rightsholder, source, and terms are confirmed. `clave.wav` has no discovered use in the inspected source (`$STACKFOO_STUDIO/src/samples/clave.wav`, `$STACKFOO_STUDIO/src/hooks/useMetronome.ts:6-8`).
- Static tests in Metro One exercise mock services and do not prove browser audio-context policy, downloaded sample playback, actual tempo/meter feel, or scheduling accuracy (`$APP/src/app/audio/services/Metronome/createMetronomeService.test.ts:18-29`, `$APP/src/app/audio/AudioProof.test.tsx:20-37`).

## Recommendations

1. Wire the visible Metro One metronome control to the existing metronome service and expose playing/current-beat state in the UI; keep the oscillator proof as a distinct diagnostic action or remove it when no longer needed (`$APP/src/app/screens/VisualizationScreen.tsx:24-29`, `$APP/src/app/audio/services/Metronome/index.ts:10-15`).
2. Before adding tempo and meter controls, define and test how BPM and denominator should map to Tone scheduling. Make the selected tempo reach the Tone transport and ensure the scheduler's beat unit matches the selected denominator; extend tests for representative signatures such as 3/4 and 7/8 (`$APP/src/app/audio/services/Tempo/createTempoService.ts:6-19`, `$APP/src/app/audio/services/Signature/createSignatureService.ts:11-54`, `$APP/src/app/audio/services/Transport/createTransportService.ts:14-20`).
3. Keep sample loading behind the sampler service's slots/readiness contract, and only add `click.wav`, `wood.mp3`, or `clave.wav` after their source and usage rights are documented. Consider using replaceable app-owned or explicitly licensed audio if that evidence cannot be obtained.
4. Validate scheduling against actual Tone callbacks and browser audio startup, including stop during startup, rewind while playing, repeated start/stop, meter changes, and accent timing. Fix and test the POC loop disposal issue if that lifecycle pattern is adopted.

## Unanswered questions

- Who recorded or supplied each POC sample, from what source, and under what license/attribution requirements?
- Is `clave.wav` an intended alternate metronome sound, a future feature asset, or unused material?
- What should each accent-table entry mean musically, and should accents select a stronger velocity, a distinct sample, or both?
- Should denominator changes alter the perceived beat duration, the number of metronome events per bar, or only displayed time-signature notation?
- How should Metro One's tempo state affect Tone's global transport, and how should a tempo/meter edit behave during playback?
- Do runtime/browser tests confirm sample load readiness, exact callback-to-position mapping, stop/pause/rewind behavior, and cleanup of scheduled loops?

## Verification record

- `file` identified WAV PCM format and MP3 stream properties. Python's `wave` reader reported WAV frame counts/durations; a read-only MPEG frame scan reported the MP3 frame count/duration. `ffprobe` was attempted but is not installed.
- A hidden-aware inventory and source search under `$STACKFOO_STUDIO` found no sample attribution/license documentation or `LICENSE` file; sample names were not found as source imports except the click/wood mappings described above.
- Metro source search confirmed the metronome service's app-source references are its service index and tests; the visualization screen instead imports `AudioProof`.
- Before authoring, scoped `git status --short` checks were clean for `$STACKFOO_STUDIO`, `$APP/src` plus `$APP/package.json`, and this research artifact path.
- No source code, tests, configuration, dependencies, or audio assets were changed. No runtime tests/builds were run.
