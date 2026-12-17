# Studio Sandbox Playback and Visualization POC

## Scope and method

This is a read-only source comparison, not a runtime evaluation.

| Alias     | Source                                                           |
| --------- | ---------------------------------------------------------------- |
| `$STUDIO` | `apps/sandbox` within the Studio repository checkout (read-only) |
| `$APP`    | `apps/one` within the Metro checkout (read-only)                 |

The inspection followed the Studio Sandbox Tone, Tempo, Signature, Sampler, Transport, and Metronome services; its audio types and metronome data; the Metro screen, controls, visualizations, and route/service wiring; and Metro One's corresponding services, screen, and tests. Source paths below are relative to the relevant repository root and include symbols and line ranges.

**Evidence labels**

- **Static evidence** means behavior directly visible in source.
- **Test evidence** means behavior asserted in an existing test. Tests were inspected, not run.
- **Runtime assumption** means behavior that depends on Tone.js, Solid's reactive runtime, browser audio permissions, loaded samples, or other runtime behavior and was not exercised here.
- **Unknown** marks behavior not established by the inspected sources.

## Architecture and data flow

**Static evidence — Studio Sandbox.** `src/index.tsx` wraps the UI in `ServiceRegistry` (`$STUDIO/src/index.tsx#L23-L30`). `studio/inject.ts` adapts `solid-services`' `useService` (`$STUDIO/src/studio/inject.ts#L1-L5`); services are factory-backed and acquire dependencies by injecting other services. The root `App` displays the splash route until the Tone service reports readiness (`$STUDIO/src/ui/main/App.tsx#L11-L15`). Choosing Metro sets the route and starts Tone from the splash button handler (`$STUDIO/src/ui/screens/SplashScreen/SplashScreen.tsx#L20-L35, L41-L46`).

On the Metro route, `MetroScreen` loads `METRO_SONG`, rewinds to the transport start, configures the time window and loop, and enables the metronome (`$STUDIO/src/ui/screens/MetroScreen/MetroScreen.tsx#L24-L36`). The transport owns the shared playback position and scheduled callbacks; it reads the timeline and signature, while the metronome schedules its beat callback through that transport (`$STUDIO/src/audio/services/Transport/Transport.ts#L34-L41, L91-L103, L105-L129`; `$STUDIO/src/audio/services/Metronome/Metronome.ts#L33-L49`). Transport time updates feed the visualizations (`$STUDIO/src/ui/instruments/MetronomeLightViz/MetronomeLightViz.tsx#L8-L21`; `$STUDIO/src/ui/instruments/MetronomeNumbersViz/MetronomeNumbersViz.tsx#L8-L15`).

**Runtime assumption.** This wiring implies service instances are resolved and shared by `solid-services` as intended; no browser session or audio output was exercised.

## Service-by-service analysis

### Tone

**Static evidence.** Studio's Tone service resumes the Tone context, sets `Transport.timeSignature = 1`, and sets a readiness signal (`$STUDIO/src/audio/services/Tone/Tone.ts#L11-L22`). The splash flow calls `start()` in response to a route-selection click (`$STUDIO/src/ui/screens/SplashScreen/SplashScreen.tsx#L25-L35`). This provides the user-gesture entry point for audio startup.

**Runtime assumption.** Whether context resume succeeds depends on browser audio policy and device state; neither was tested.

### Tempo

**Static evidence.** Tempo exposes a BPM signal and clamps/rounds updates to the service's minimum and maximum, writes the result to `Tone.Transport.bpm.value`, and updates its store (`$STUDIO/src/audio/services/Tempo/Tempo.ts#L7-L25`; `$STUDIO/src/audio/services/Tempo/constants.ts#L1-L4`). The Tempo panel presents a numeric BPM input and Tap control, but tap-related behavior is currently placeholder/logging code (`$STUDIO/src/ui/panels/TempoPanel/TempoPanel.tsx#L16-L20, L38-L42, L53-L77`).

### Signature

**Static evidence.** Signature exposes numerator and denominator signals and derives signature-track events from arrangement events, falling back to default signature events when none are present (`$STUDIO/src/audio/services/Signature/Signature.ts#L15-L22, L24-L59`). Transport changes the active signature when jumping to a measure and at measure boundaries (`$STUDIO/src/audio/services/Transport/Transport.ts#L68-L79, L105-L115`). Defaults are 4/4; supported denominator options are 4 and 8 (`$STUDIO/src/audio/services/Signature/constants.ts#L4-L22`).

### Sampler

**Static evidence.** The Studio sampler factory wraps Tone's `Sampler`, exposes an `isReady` signal set by `onload`, and connects the sampler to the destination (`$STUDIO/src/audio/services/Sampler/Sampler.ts#L11-L18, L20-L32`). The metronome creates one sampler mapped to the `click.wav` and `wood.mp3` assets (`$STUDIO/src/audio/services/Metronome/Metronome.ts#L12-L13, L33-L40`).

**Runtime assumption.** Playback depends on sample loading and audio output; readiness is exposed but no playback or load timing was observed.

### Transport

**Static evidence.** Studio's transport maps its custom `FooTime` to/from Tone time, maintains playback and position signals, offers toggle/rewind/seek/loop and schedule/unschedule operations, and invokes registered callbacks when its timeline tick reaches their next division (`$STUDIO/src/audio/services/Transport/Transport.ts#L21-L32, L59-L103, L105-L129`). Tone's transport is ticked at quarter-note intervals; a second 32nd-note schedule refreshes timeline position for consumers (`$STUDIO/src/audio/services/Transport/Transport.ts#L143-L155`). The helper registers a service callback only while transport is playing and its optional scheduling predicate is true (`$STUDIO/src/audio/services/Transport/createTransportSchedule.ts#L9-L23`).

The Transport panel supplies position editing, rewind, play/pause, and loop controls (`$STUDIO/src/ui/panels/TransportPanel/TransportPanel.tsx#L22-L44, L46-L76`).

### Metronome model and service

**Static evidence.** Audio types define `FooTime` as measure/beat/frame, `FooSignature` as numerator/denominator, and `SongPart.metronome` as a mode and count-in value (`$STUDIO/src/audio/types.ts#L21-L30, L128-L142`). The type also declares `MetronomeTrackEvent` and `MetronomeTrack` (`$STUDIO/src/audio/types.ts#L228-L235`). The inspected playback path does not read the part-level metronome mode or count-in: its service reads the current Signature service values and transport time, then calls `getMetronomeNotes` (`$STUDIO/src/audio/services/Metronome/Metronome.ts#L33-L49`). The Metro song has a part with mode `on` and count-in `0` (`$STUDIO/src/data/songs/Metro/index.ts#L4-L16`), but `MetroScreen` separately sets the service's `isOn` state to true (`$STUDIO/src/ui/screens/MetroScreen/MetroScreen.tsx#L24-L36`).

The service's `isOn` is a scheduling gate, not the transport's playing state: the callback is scheduled at beat intervals while the transport plays and `isOn` is true (`$STUDIO/src/audio/services/Metronome/Metronome.ts#L40-L51`; `$STUDIO/src/audio/services/Transport/createTransportSchedule.ts#L14-L22`). Its return value includes `isReady`, `isOn`, `toggle`, and `setIsOn` (`$STUDIO/src/audio/services/Metronome/Metronome.ts#L53-L58`).

## Note/accent generation and playback

**Static evidence.** `getMetronomeNotes(num, div, time)` constructs one note per numerator beat. Its accent lookup table is indexed by numerator; beat zero at frame zero uses `C1` at velocity 1, other beats use `C2`, accent-table beats use velocity 1, ordinary beats use 0.5, and nonzero frames use 0.2. For denominator 8, it adds a second note at frame 2 per beat (`$STUDIO/src/audio/services/Metronome/private/getMetronomeNotes.ts#L5-L23, L25-L57`). It filters the generated notes to the current beat, then converts each note's measure-relative beat/frame position to an offset in seconds (`$STUDIO/src/audio/services/Metronome/private/getMetronomeNotes.ts#L60-L77`).

The Metronome service calls that generator on each scheduled beat. Each returned note is sent to Tone's sampler using the current denominator as the note-duration suffix and a Tone-time-adjusted scheduled time (`$STUDIO/src/audio/services/Metronome/Metronome.ts#L17-L31, L42-L49`). The sampler map pairs `C1` with the click and `C2` with the wood sample (`$STUDIO/src/audio/services/Metronome/Metronome.ts#L12-L13, L37-L39`).

**Runtime assumption.** The conversion from custom frame units to Tone time and the audible timing/velocity interpretation depend on Tone's time parser and scheduler. The source establishes the calculations, not their measured timing.

## Visualizations and screen controls

**Static evidence.** `MetroScreen` renders `MetronomeLightViz`, `MetronomeNumbersViz`, and a `TransportPanel`; it does not render `MetronomePanel` (`$STUDIO/src/ui/screens/MetroScreen/MetroScreen.tsx#L55-L73`). It enables metronome scheduling on route entry, but transport playback still requires the separate play button (`$STUDIO/src/ui/panels/TransportPanel/TransportPanel.tsx#L58-L75`).

`MetronomeLightViz` reads transport time and `isPlaying`. It applies a measure class at beat zero and a beat class on other beats while frame is below 0.25, and only the playing classes change the background (`$STUDIO/src/ui/instruments/MetronomeLightViz/MetronomeLightViz.tsx#L8-L21`; `$STUDIO/src/ui/instruments/MetronomeLightViz/MetronomeLightViz.css#L13-L21`). `MetronomeNumbersViz` displays `time().beat + 1` (`$STUDIO/src/ui/instruments/MetronomeNumbersViz/MetronomeNumbersViz.tsx#L8-L15`). **Runtime assumption:** Solid reactivity is expected to update these elements as transport state changes; no visual session was run.

`MetronomePanel`, used elsewhere, has a sound toggle disabled until the sampler reports ready, but that panel is not part of this Metro screen (`$STUDIO/src/ui/panels/MetronomePanel/MetronomePanel.tsx#L14-L29`; `$STUDIO/src/ui/screens/MetroScreen/MetroScreen.tsx#L68-L73`). This means the Metro screen's metronome enablement is automatic on route entry rather than user-controlled through that panel.

## Tests and verification evidence

**Studio Sandbox static inspection.** Scoped filename searches did not find files named as tests/specs or containing “test” under `$STUDIO`. This is a search result, not proof that no external or differently named test harness exists. No Studio test or runtime command was run.

**Metro One test evidence (tests inspected, not run).**

- Metronome tests cover initial stopped state, Tone startup and transport scheduling, stop-during-start cancellation, beat advancement/sample choice/scheduled-time forwarding, and stop/reset behavior (`$APP/src/app/audio/services/Metronome/createMetronomeService.test.ts#L38-L50, L52-L66, L68-L97, L99-L144, L146-L170`).
- Transport tests cover inert construction, lifecycle delegation, quarter-note scheduling, scheduled-time forwarding, and clearing event IDs (`$APP/src/app/audio/services/Transport/createTransportService.test.ts#L23-L29, L31-L39, L41-L68, L70-L78`).
- Tempo tests cover default, updates, clamping, and two-decimal rounding (`$APP/src/app/audio/services/Tempo/createTempoService.test.ts#L5-L57`).
- Signature tests cover defaults, supported values, atomic validation, and instance isolation (`$APP/src/app/audio/services/Signature/createSignatureService.test.ts#L11-L99`).
- Sampler tests cover independent service slots, readiness, replacement/disposal, sample selection, scheduled-time forwarding, fallback, and unavailable samples (`$APP/src/app/audio/services/Sampler/createSamplerService.test.ts#L21-L85, L88-L176`).
- Tone tests cover lazy startup, readiness, and concurrent start de-duplication (`$APP/src/app/audio/services/Tone/createToneService.test.ts#L13-L43`). The `AudioProof` UI test covers click-triggered context resume and a short oscillator (`$APP/src/app/audio/AudioProof.test.tsx#L20-L41`).

These Metro One tests use Tone mocks; they verify service contracts and scheduling calls, not browser audio output or rendered metronome visualization.

## Metro One comparison

| Area                   | Studio Sandbox                                                                                                                                                                                                                                        | Metro One                                                                                                                                                                                                                                                                                                                        |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Tone startup           | Static Tone import/service resumes context; splash route selection invokes it (`$STUDIO/src/audio/services/Tone/Tone.ts#L1-L22`; `$STUDIO/src/ui/screens/SplashScreen/SplashScreen.tsx#L25-L35`).                                                     | Tone is dynamically imported when `start()` is called; concurrent requests share a pending promise (`$APP/src/app/audio/services/Tone/createToneService.ts#L5-L36`).                                                                                                                                                             |
| Tempo                  | BPM service also writes to Tone Transport and the panel exposes BPM input; Tap remains placeholder (`$STUDIO/src/audio/services/Tempo/Tempo.ts#L12-L25`; `$STUDIO/src/ui/panels/TempoPanel/TempoPanel.tsx#L16-L20, L53-L77`).                         | BPM is a validated/clamped state service; the inspected Metro screen does not expose a BPM control or connect it to Tone Transport (`$APP/src/app/audio/services/Tempo/createTempoService.ts#L6-L20`).                                                                                                                           |
| Signature              | Signature events can be derived from song arrangement; active signature is propagated by transport (`$STUDIO/src/audio/services/Signature/Signature.ts#L24-L59`; `$STUDIO/src/audio/services/Transport/Transport.ts#L68-L79`).                        | A service stores numerator/denominator and rejects unsupported updates (`$APP/src/app/audio/services/Signature/createSignatureService.ts#L11-L55`).                                                                                                                                                                              |
| Sampler                | One sampler mapping serves click/wood metronome timbres, with a single readiness signal (`$STUDIO/src/audio/services/Metronome/Metronome.ts#L33-L47`).                                                                                                | Separate ordinary and measure-start slots, replacement cleanup, readiness guards, and sample selection (`$APP/src/app/audio/services/Sampler/createSamplerService.ts#L18-L55, L57-L78`).                                                                                                                                         |
| Transport / metronome  | Custom measure/beat/frame timeline, beat-based metronome generation, route-driven enablement, loop and seek UI (`$STUDIO/src/audio/services/Transport/Transport.ts#L21-L32, L91-L155`; `$STUDIO/src/ui/screens/MetroScreen/MetroScreen.tsx#L24-L36`). | Thin Tone transport wrapper with explicit schedule/unschedule; metronome service owns beat state and lifecycle (`$APP/src/app/audio/services/Transport/createTransportService.ts#L5-L28`; `$APP/src/app/audio/services/Metronome/createMetronomeService.ts#L5-L59`).                                                             |
| Screen / visualization | Dedicated Metro screen with light and beat-number visualizations (`$STUDIO/src/ui/screens/MetroScreen/MetroScreen.tsx#L55-L73`).                                                                                                                      | `VisualizationScreen` has a “Start metronome” button without a handler, plus a separate `AudioProof` oscillator button and an empty visualization-content placeholder (`$APP/src/app/screens/VisualizationScreen.tsx#L24-L33`). `AudioProof` is not wired to the metronome service (`$APP/src/app/audio/AudioProof.tsx#L4-L18`). |
| Tests                  | No tests discovered in the scoped Sandbox filename search.                                                                                                                                                                                            | Focused mocked-unit tests exist for audio services and audio proof (listed above).                                                                                                                                                                                                                                               |

**Static evidence.** Metro One's metronome service is constructed from Tone, Signature, Sampler, and a new Transport service (`$APP/src/app/audio/services/Metronome/index.ts#L1-L15`). The inspected `AppServicesProvider` creates navigation/settings/context services, not audio services (`$APP/src/providers/AppServices/AppServicesProvider.tsx#L23-L40, L42-L60`). The current screen does not import or call `metronomeService` (`$APP/src/app/screens/VisualizationScreen.tsx#L1-L35`).

## Reusable patterns

- Keep Tone context startup behind an explicit user gesture; Metro One's service makes startup idempotent and de-duplicates concurrent requests (`$APP/src/app/audio/services/Tone/createToneService.ts#L9-L29`).
- Put transport schedule IDs behind a service API and provide explicit unscheduling/stop behavior (`$APP/src/app/audio/services/Transport/createTransportService.ts#L14-L26`; `$APP/src/app/audio/services/Metronome/createMetronomeService.ts#L40-L52`).
- Model sample readiness and fallback explicitly rather than assuming asynchronous assets are loaded (`$APP/src/app/audio/services/Sampler/createSamplerService.ts#L34-L55, L61-L78`).
- Treat playback state and visualization state as one observable transport model; Sandbox derives both visualizations from transport position (`$STUDIO/src/ui/instruments/MetronomeLightViz/MetronomeLightViz.tsx#L8-L18`; `$STUDIO/src/ui/instruments/MetronomeNumbersViz/MetronomeNumbersViz.tsx#L8-L14`).
- Test schedule timing and service lifecycle with controlled Tone mocks, while keeping browser-output claims separate from those unit-test guarantees (`$APP/src/app/audio/services/Metronome/createMetronomeService.test.ts#L99-L144`; `$APP/src/app/audio/AudioProof.test.tsx#L20-L37`).

## Differences, risks, and recommendations

### Differences and risks

1. **Feature maturity differs.** Sandbox includes a dedicated transport-driven visualization flow. Metro One currently has audio service building blocks and a service test suite, but its visible “Start metronome” control is not connected to the service (`$APP/src/app/screens/VisualizationScreen.tsx#L24-L33`).
2. **Tempo is not end-to-end in Metro One.** Its Tempo service updates state, while the inspected Transport wrapper does not consume that value and the screen has no BPM control (`$APP/src/app/audio/services/Tempo/createTempoService.ts#L6-L20`; `$APP/src/app/audio/services/Transport/createTransportService.ts#L5-L28`; `$APP/src/app/screens/VisualizationScreen.tsx#L24-L33`).
3. **Sandbox model fields may overstate current behavior.** `SongPart.metronome.mode` and `countIn` are represented in data, but the inspected metronome service uses `isOn`, signature, and transport callbacks rather than those fields (`$STUDIO/src/audio/types.ts#L128-L142`; `$STUDIO/src/audio/services/Metronome/Metronome.ts#L33-L51`). The type also declares `MetronomeTrack.events` as `TempoTrackEvent[]` while defining `MetronomeTrackEvent` separately (`$STUDIO/src/audio/types.ts#L218-L235`); whether this is stale or intentional is unknown.
4. **Visualization parity is not established by tests.** Metro One tests verify mocked service behavior, not a reactive visualization, real Tone timing, or audible output (for example `$APP/src/app/audio/services/Metronome/createMetronomeService.test.ts#L99-L144`).
5. **Sandbox readiness control may be ineffective.** `MetronomePanel` receives `isReady` as an accessor but passes `!isReady` to `disabled`, rather than calling `isReady()`; the expression appears to leave the button enabled regardless of load readiness (`$STUDIO/src/ui/panels/MetronomePanel/MetronomePanel.tsx#L14-L26`). This panel is not rendered by `MetroScreen`.

### Recommendations

- Wire the Metro One screen's start/stop control to `metronomeService.start()` / `.stop()`, reflect `isPlaying()` in the control, and display `currentBeat()`; retain `AudioProof` as a separate diagnostic rather than treating it as metronome playback.
- Connect BPM state to Tone's transport or explicitly define another tempo owner before implementing timing-dependent UI.
- Add screen-level tests for start/stop state and beat visualization updates, plus a browser/manual audio check for context startup, sample readiness, and audible scheduled timing.
- For any Sandbox-derived port, first decide whether song-level mode/count-in and the declared metronome track types are supported contracts or unused/stale data, then align implementation and tests.

## Open questions

1. Should Metro One's MVP screen implement the metronome service now, or is the unwired button intentionally a placeholder?
2. Which component should own BPM-to-Tone-Transport synchronization in Metro One?
3. Does the Sandbox POC intend `SongPart.metronome.mode` and `countIn` to govern playback? The inspected path does not use them.
4. Is `MetronomeTrack.events: TempoTrackEvent[]` intentional, or should it use `MetronomeTrackEvent[]`?
5. What user-visible beat emphasis and subdivision behavior is required for Metro One, and should it reuse the Sandbox accent table?

## POC boundary

Studio Sandbox here means the source rooted at `$STUDIO`, despite its splash-screen “StackFoo Studio” label. The separate Stackfoo Studio POC and its `src/hooks/useMetronome.ts` are excluded from this analysis and are not evidence for Sandbox behavior.
