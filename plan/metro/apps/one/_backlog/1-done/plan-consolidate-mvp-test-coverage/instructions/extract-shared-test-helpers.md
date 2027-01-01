# Instructions: `extract-shared-test-helpers`

**Plan:** `consolidate-mvp-test-coverage`

**Iteration Id:** `extract-shared-test-helpers`

**Plan file:** `$PROJECT/_backlog/1-done/plan-consolidate-mvp-test-coverage/plan.md`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

RULE: If a file listed under `## Mandatory Reading` cannot be read, execute the "## How to Report Back to the Delegator" section reporting a BLOCKER and STOP.

## How to Report Back to the Delegator

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill (`$WORKSPACE/.agents/skills/render-template/SKILL.md`) with the `$DOMAINS/plans/templates/instructions-report.tart` template to render your report and write it to `$PROJECT/_backlog/1-done/plan-consolidate-mvp-test-coverage/instructions/extract-shared-test-helpers__report.md`.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `extract-shared-test-helpers`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

The rendered report MUST include: the outcome (`COMPLETED` or `BLOCKER`), a **Files changed** table with one row per created/modified file, the exact baseline and final test commands with pass/fail evidence and runtime test counts (191 before, 190 after), the commit hash and exact message, and a **Blockers** section (write `NONE` when there are none).

## Path Variables

| Variable     | Resolved Path                                    | Purpose                                    |
| ------------ | ------------------------------------------------ | ------------------------------------------ |
| `$WORKSPACE` | Workspace root                                   | Shared workspace and verification context. |
| `$PROJECT`   | `checkouts/stickfoo-project/plan/metro/apps/one` | Planning artefacts and product knowledge.  |
| `$METRO`     | `checkouts/stickfoo-metro`                       | Metro implementation repository.           |
| `$APP`       | `$METRO/apps/one`                                | Metro One application package.             |
| `$DOMAINS`   | `$WORKSPACE/.agents/domains`                     | Domain resources directory.                |

## Working Agreements

The plan workflow (see the entry point guide → Planning Workflow → Working Together) runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `extract-shared-test-helpers`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Replace the duplicated transport-driving, timeline-fixture, recording-sampler, and DOM setup copied across the service, screen, settings, and app suites with shared helpers under `$APP/src/test/helpers/`, without dropping any unique assertion and without changing production behaviour. This is iteration 1 of 3 in **Consolidate MVP Test Coverage** (`extract-shared-test-helpers` → `pin-settings-playback-seam` → `confirm-coverage-and-ci-wiring`); it lands as exactly one `NOPUSH` commit from `$METRO`.

The doubles themselves are already shared (`transportMock`, `scheduledRepeats`, `ToneSamplerDouble`, browser stubs). What moves is the driving layer around them: transport resets, repeat-callback lookup, tick/loop-start firing, `FooMeasure`/`TimelineTrack` fixtures, recording samplers, render/flush harnesses, and labelled-control/button/input queries. Two semantic differences MUST survive the move: first-match repeat lookup (`Array.find`) in the Transport and Metronome suites versus last-match (`filter(...).at(-1)`) in the Visualization screen suite, and the screen suite's deliberate non-resets in its `beforeEach` (no BPM reset, and no clearing of the singleton's scheduled repeats/handlers — see Step 9). The only test removed is the proven subset case `renders the current signature` in `SettingsForm.test.tsx` (191 runtime tests become 190). No other test title or assertion changes.

## Mandatory Reading

Plan and process:

- `$PROJECT/_backlog/1-done/plan-consolidate-mvp-test-coverage/plan.md` — read the Summary, iteration `extract-shared-test-helpers`, its commit blueprint and green-state conditions, Findings, and Decisions.
- `$WORKSPACE/_guide.md`
- `$PROJECT/_guide.md`
- `$METRO/_guide.md`
- `$APP/_guide.md`
- `$WORKSPACE/knowledge/conventions/writing-commit-message.art`
- `$WORKSPACE/.agents/skills/render-template/SKILL.md`
- `$DOMAINS/plans/templates/instructions-report.tart`
- `$DOMAINS/commits/types/commit-policy.art`
- `$METRO/node_modules/@noodlestan/conventions-typescript/art/index.md`
- `$METRO/node_modules/@noodlestan/conventions-typescript-testing/art/index.md`

Code this iteration changes or reads (under `$APP/src/` unless stated):

- `app.test.tsx` — `renderApp` (`:24-44`), plural `findButtonsByAccessibleName` (`:46-55`), `flushAsync` (`:76-79`).
- `app/screens/VisualizationScreen.test.tsx` — recording sampler inside `vi.mock` (`:29-34`), non-resetting `beforeEach` (`:44-53`), DOM helpers (`:97-132`), last-match repeat drivers (`:134-152`), `renderVisualizationApp` (`:176-198`).
- `app/settings/SettingsForm.test.tsx` — document-scoped `findControl` (`:53-62`), `setValue`/`setSelectValue` (`:64-72`), subset case to delete (`:141-148`) and its superset (`:150-167`).
- `app/audio/services/Transport/createTransportService.test.ts` — fixtures (`:35-58`), first-match `getRepeatCallback` (`:76-84`), `getLoopStartHandler` (`:86-95`), resetting `beforeEach` (`:147-162`).
- `app/audio/services/Metronome/createMetronomeService.test.ts` — `RecordingSamplerDouble` (`:21-26`), fixtures (`:50-72`), `getTickCallback`/`tickAt`/`fireLoopStart` (`:114-139`), resetting `beforeEach` (`:141-156`), direct `32n` lookup in the last case (`:318-324`).
- `app/audio/services/Sampler/createSamplerService.test.ts` — counting `RecordingSamplerDouble` (`:10-22`); keeps its `toDestination` override.
- `app/audio/services/Tone/createToneService.test.ts` — read-only: explicitly unchanged (partial Tone mock needs none of the extracted drivers).
- `app/audio/time/utils.test.ts` — read-only: explicitly unchanged. It has its own same-named `makeMeasureFixture` with a different default (`startBeat: 0`, `:16-28`); do not migrate it in this iteration.
- `test/helpers/transport/transportMock.ts` — `getDrawMock` to remove (`:27`); keep `drawMock` and all other exports.
- `test/helpers/transport/scheduledRepeats.ts`, `test/helpers/transport/transportBpmMock.ts` — read-only inputs to the new reset helper.
- `test/helpers/sampler/ToneSamplerDouble.ts` — base class for the recording-sampler factory.
- `test/helpers/browser/installDialogMethodsStub.ts`, `test/helpers/browser/installMatchMediaStub.ts` — stubs the shared render harness installs.
- `test/helpers/tone/contextMock.ts`, `test/helpers/tone/contextResumeMock.ts` — read-only; existing suite wiring keeps using them.
- `app/audio/types.ts` — `FooMeasure`/`TimelineTrack` shapes for the fixture helper.
- `knowledge/design/testing-and-mocking.md` — read-only in this iteration (iteration 3 aligns it).

- RULE: You MUST follow any links under `## Mandatory Reading` sections found in the listed files.
- RULE: If you are unable to read a file linked under `## Mandatory Reading` you must stop and REPORT A BLOCKER.

## Operating Instructions

### Setting Up

From `$METRO`:

```bash
npm ci # to install dependencies.
```

`$APP` has no lockfile of its own; install from the `$METRO` root.

### Verifying Completion

From `$APP`:

```bash
npm run ci # prettier check, eslint, tsc --noEmit, vite build, vitest run --coverage.
```

Focused tests for this iteration (from `$APP`):

```bash
npm run test -- src/app.test.tsx src/app/screens/VisualizationScreen.test.tsx src/app/settings/SettingsForm.test.tsx src/app/audio/services/Transport/createTransportService.test.ts src/app/audio/services/Metronome/createMetronomeService.test.ts src/app/audio/services/Sampler/createSamplerService.test.ts
```

Runtime count evidence (from `$APP`): `npm run test` prints the file/test totals; record them in the report.

Formatting before verification (from `$APP`), over exactly the files this commit creates/modifies (adjust only if a listed path differs because you created it with the name given in the Steps):

```bash
npx prettier --write src/test/helpers/transport/resetTransportMock.ts src/test/helpers/transport/getRepeatCallback.ts src/test/helpers/transport/transportMock.ts src/test/helpers/timeline/makeTimelineFixture.ts src/test/helpers/sampler/createRecordingSamplerDoubleClass.ts src/test/helpers/browser/flushAsync.ts src/test/helpers/browser/findLabelledControl.ts src/test/helpers/browser/findButtonByAccessibleName.ts src/test/helpers/browser/setInputValue.ts src/test/helpers/browser/renderApplication.tsx src/app.test.tsx src/app/screens/VisualizationScreen.test.tsx src/app/settings/SettingsForm.test.tsx src/app/audio/services/Transport/createTransportService.test.ts src/app/audio/services/Metronome/createMetronomeService.test.ts src/app/audio/services/Sampler/createSamplerService.test.ts
```

### Writing Commit Message

Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art` and use the exact commit blueprint message in the commit step below.

## Changes

This iteration creates nine shared helper files, removes `getDrawMock`, migrates six suites to the shared helpers, and deletes one subset test case. No production file changes.

- Step 1 / 11 — Confirm setup, baseline count, and duplication inventory
- Step 2 / 11 — Create transport helpers: reset, repeat/loop-start drivers
- Step 3 / 11 — Create the timeline-fixture and recording-sampler helpers
- Step 4 / 11 — Create the browser helpers and shared render harness
- Step 5 / 11 — Remove the unused `getDrawMock` export
- Step 6 / 11 — Migrate the Transport and Metronome suites
- Step 7 / 11 — Migrate the Sampler suite onto the shared recording class
- Step 8 / 11 — Migrate `app.test.tsx` and `SettingsForm.test.tsx`; delete the subset case
- Step 9 / 11 — Migrate `VisualizationScreen.test.tsx`, preserving first/last and non-reset semantics
- Step 10 / 11 — Format, run focused tests, run `$APP` `npm run ci`, greps, and count check
- Step 11 / 11 — Commit `extract-shared-test-helpers` (`NOPUSH`, from `$METRO`)

RULE: No production (`src/app/**` non-test, `src/providers/**`, `src/app.tsx`, `src/index.tsx`) file may change. The diff touches only test files and `$APP/src/test/helpers/`.

## Steps

### Step `1 / 11` — Confirm setup, baseline count, and duplication inventory

Read every file under `## Mandatory Reading`.

From `$METRO`, run `npm ci`. Work on branch `main` in `$METRO`. Confirm the baseline from `$APP` with `npm run ci`; it MUST be green with **191 runtime tests in 17 files** before you edit. If the baseline is already red, record the exact output and REPORT A BLOCKER if it prevents verifying this iteration — do not fix unrelated failures.

Verify the duplication inventory read-only (from `$APP`):

- `grep -rn "getDrawMock" src` — exactly one hit, the definition at `src/test/helpers/transport/transportMock.ts:27`; zero consumers.
- `grep -rn "function makeMeasureFixture\|function tickAt\|function flushAsync\|function getRepeatCallback\|function renderApp\|function renderVisualizationApp" src/app.test.tsx src/app/screens/VisualizationScreen.test.tsx src/app/settings/SettingsForm.test.tsx src/app/audio/services/Transport/createTransportService.test.ts src/app/audio/services/Metronome/createMetronomeService.test.ts src/app/audio/services/Sampler/createSamplerService.test.ts` — the local copies named in Mandatory Reading.
- `grep -rn "renders the current signature" src/app/settings/SettingsForm.test.tsx` — the subset case at `:141-148` only.

If any inventory fact differs materially (for example `getDrawMock` gains a consumer, or a production file consumes a helper being moved), REPORT A BLOCKER instead of improvising.

### Step `2 / 11` — Create transport helpers: reset, repeat/loop-start drivers

Create `$APP/src/test/helpers/transport/resetTransportMock.ts` with exactly this content:

```ts
import { scheduledRepeats } from './scheduledRepeats';
import { transportBpmMock } from './transportBpmMock';
import { transportHandlers, transportMock, transportTicksMock } from './transportMock';

export function resetTransportMock(
  options: { clearScheduledRepeats?: boolean; resetBpm?: boolean } = {},
): void {
  const { clearScheduledRepeats = true, resetBpm = false } = options;

  if (clearScheduledRepeats) {
    scheduledRepeats.length = 0;

    for (const event of Object.keys(transportHandlers)) {
      delete transportHandlers[event];
    }
  }

  transportMock.position = '100:0:0';
  transportMock.loop = false;
  transportMock.loopStart = '0:0:0';
  transportMock.loopEnd = '0:0:0';
  transportMock.timeSignature = 4;
  transportTicksMock.value = undefined;

  if (resetBpm) {
    transportBpmMock.value = 120;
  }
}
```

Semantics to preserve in the migrations (Step 6 and Step 9): Transport and Metronome call `resetTransportMock({ resetBpm: true })` (clearing is the default); the screen suite calls it with clearing disabled and never resets BPM.

Create `$APP/src/test/helpers/transport/getRepeatCallback.ts` with exactly this content:

```ts
import { scheduledRepeats } from './scheduledRepeats';
import { transportHandlers, transportMock, type TransportHandler } from './transportMock';

export type RepeatSelection = 'first' | 'last';

export function getRepeatCallback(
  interval: string,
  selection: RepeatSelection = 'first',
): (scheduledTime: number) => void {
  const repeat =
    selection === 'last'
      ? scheduledRepeats.filter(candidate => candidate.interval === interval).at(-1)
      : scheduledRepeats.find(candidate => candidate.interval === interval);

  if (repeat === undefined) {
    throw new Error(`Expected a scheduled repeat for interval "${interval}".`);
  }

  return repeat.callback;
}

export function getLoopStartHandler(): TransportHandler {
  const handlers = transportHandlers.loopStart ?? [];
  const handler = handlers[0];

  if (handler === undefined) {
    throw new Error('Expected a loopStart handler to be registered.');
  }

  return handler;
}

export function tickAt(
  position: string,
  scheduledTime: number,
  selection: RepeatSelection = 'first',
): void {
  transportMock.position = position;
  getRepeatCallback('4n', selection)(scheduledTime);
}

export function refreshAt(position: string, selection: RepeatSelection = 'first'): void {
  transportMock.position = position;
  getRepeatCallback('32n', selection)(0);
}
```

`'first'` is the `Array.find` semantics of the Transport (`createTransportService.test.ts:76-84`) and Metronome (`:114-122`) suites; `'last'` is the screen suite's `filter(...).at(-1)` semantics (`VisualizationScreen.test.tsx:134-142`). `tickAt` is the `4n` driver, `refreshAt` the screen suite's `32n` driver at scheduled time `0` (`:149-152`). Do not add further exports.

### Step `3 / 11` — Create the timeline-fixture and recording-sampler helpers

Create `$APP/src/test/helpers/timeline/makeTimelineFixture.ts` (new `timeline/` directory under `src/test/helpers/`) with exactly this content:

```ts
import type { FooMeasure, TimelineTrack } from '../../../app/audio/types';

export function makeMeasureFixture(overrides: Partial<FooMeasure> = {}): FooMeasure {
  return {
    index: 0,
    part: 'metro',
    signature: { num: 4, div: 4 },
    beats: 4,
    startBeat: 100,
    partIndex: 0,
    arrangementIndex: 0,
    repeat: 1,
    ...overrides,
  };
}

export function makeTimelineFixture(measures: FooMeasure[]): TimelineTrack {
  return { measures, offset: 0 };
}

export function makeDefaultTimelineFixture(): TimelineTrack {
  return makeTimelineFixture([
    makeMeasureFixture(),
    makeMeasureFixture({ index: 1, startBeat: 104, end: true }),
  ]);
}
```

This covers the Transport suite's parameterised fixtures (`createTransportService.test.ts:35-58`, including its `makeDefaultTimelineFixture`) and the Metronome suite's fixed default timeline (`:50-72`; its explicit `beats: 4` on the end measure equals the shared default). Subject-specific composition (`makeTransportService`, `makeSongTransportService`, `makeRealTimelineService`, `makeMetronomeService`, the timeline-service doubles) stays in its suite.

Create `$APP/src/test/helpers/sampler/createRecordingSamplerDoubleClass.ts` with exactly this content:

```ts
import { ToneSamplerDouble } from './ToneSamplerDouble';

export function createRecordingSamplerDoubleClass(
  instances: ToneSamplerDouble[],
): typeof ToneSamplerDouble {
  return class RecordingSamplerDouble extends ToneSamplerDouble {
    constructor(...args: ConstructorParameters<typeof ToneSamplerDouble>) {
      super(...args);
      instances.push(this);
    }
  };
}
```

### Step `4 / 11` — Create the browser helpers and shared render harness

Create `$APP/src/test/helpers/browser/flushAsync.ts` with exactly this content (the identical double-timeout flush at `app.test.tsx:76-79` and `VisualizationScreen.test.tsx:129-132`):

```ts
export async function flushAsync(): Promise<void> {
  await new Promise<void>(resolve => window.setTimeout(resolve, 0));
  await new Promise<void>(resolve => window.setTimeout(resolve, 0));
}
```

Create `$APP/src/test/helpers/browser/findLabelledControl.ts` with exactly this content (merges the screen suite's root-scoped lookup, `VisualizationScreen.test.tsx:97-108`, with the Settings suite's document-scoped lookup, `SettingsForm.test.tsx:53-62`; the control id is still resolved through `document.getElementById`):

```ts
export function findLabelledControl<T extends HTMLElement>(
  root: HTMLElement | Document,
  labelText: string,
): T {
  const label = Array.from(root.querySelectorAll('label')).find(
    candidate => candidate.textContent?.trim() === labelText,
  );
  const control = label?.htmlFor === undefined ? null : document.getElementById(label.htmlFor);

  if (control === null) {
    throw new Error(`Expected the ${labelText} control to be rendered.`);
  }

  return control as T;
}
```

Create `$APP/src/test/helpers/browser/findButtonByAccessibleName.ts` with exactly this content — the singular throwing lookup from the screen suite (`:110-122`) plus the plural filtering lookup the app suite uses (`app.test.tsx:46-55`), so neither suite changes its assertions:

```ts
export function findButtonByAccessibleName(
  root: HTMLElement,
  accessibleName: string,
): HTMLButtonElement {
  const button = Array.from(root.querySelectorAll<HTMLButtonElement>('button')).find(candidate => {
    const candidateName = candidate.getAttribute('aria-label') ?? candidate.textContent;

    return candidateName?.trim() === accessibleName;
  });

  if (button === undefined) {
    throw new Error(`Expected a "${accessibleName}" button to be rendered.`);
  }

  return button;
}

export function findButtonsByAccessibleName(
  root: HTMLElement,
  accessibleName: string,
): HTMLButtonElement[] {
  return Array.from(root.querySelectorAll<HTMLButtonElement>('button')).filter(candidate => {
    const candidateName = candidate.getAttribute('aria-label') ?? candidate.textContent;

    return candidateName?.trim() === accessibleName;
  });
}
```

Create `$APP/src/test/helpers/browser/setInputValue.ts` with exactly this content (input setter from `VisualizationScreen.test.tsx:124-127` / `SettingsForm.test.tsx:64-67`, select variant from `SettingsForm.test.tsx:69-72`):

```ts
export function setInputValue(input: HTMLInputElement, value: string): void {
  input.value = value;
  input.dispatchEvent(new Event('input', { bubbles: true }));
}

export function setSelectValue(select: HTMLSelectElement, value: string): void {
  select.value = value;
  select.dispatchEvent(new Event('change', { bubbles: true }));
}
```

Create `$APP/src/test/helpers/browser/renderApplication.tsx` with exactly this content — one harness for `renderApp` (`app.test.tsx:24-44`, synchronous/unflushed) and `renderVisualizationApp` (`VisualizationScreen.test.tsx:176-198`, flushed). The `.tsx` extension (not `.ts`) is required for the JSX it contains; that is the only deviation from the plan's file list. Stub-install order, the `/` replaceState, and the dispose order are preserved exactly from both suites:

```tsx
import { render } from 'solid-js/web';

import App from '../../../app';

import { flushAsync } from './flushAsync';
import { installDialogMethodsStub } from './installDialogMethodsStub';
import { installMatchMediaStub } from './installMatchMediaStub';

export async function renderApplication(
  options: { flush?: boolean } = {},
): Promise<{ container: HTMLDivElement; dispose: () => void }> {
  const { flush = true } = options;
  const container = document.createElement('div');

  document.body.append(container);

  const restoreMatchMedia = installMatchMediaStub();
  const restoreDialogMethods = installDialogMethodsStub();

  window.history.replaceState(null, '', '/');
  const dispose = render(() => <App />, container);

  if (flush) {
    await flushAsync();
  }

  return {
    container,
    dispose: () => {
      dispose();
      container.remove();
      restoreDialogMethods();
      restoreMatchMedia();
    },
  };
}
```

### Step `5 / 11` — Remove the unused `getDrawMock` export

In `$APP/src/test/helpers/transport/transportMock.ts`, delete line 27, `export const getDrawMock = vi.fn(() => drawMock);`. Keep the `drawMock` export above it and every other export byte-identical.

### Step `6 / 11` — Migrate the Transport and Metronome suites

`$APP/src/app/audio/services/Transport/createTransportService.test.ts`:

- Delete the local `makeMeasureFixture`, `makeTimelineFixture`, and `makeDefaultTimelineFixture` (`:35-58`), `getRepeatCallback` (`:76-84`), and `getLoopStartHandler` (`:86-95`).
- Add imports: `makeDefaultTimelineFixture`, `makeMeasureFixture`, `makeTimelineFixture` from `'../../../../test/helpers/timeline/makeTimelineFixture'`; `getLoopStartHandler`, `getRepeatCallback` from `'../../../../test/helpers/transport/getRepeatCallback'`; `resetTransportMock` from `'../../../../test/helpers/transport/resetTransportMock'`.
- Replace the whole `beforeEach` body (`:147-162`) with:

  ```ts
  beforeEach(() => {
    vi.clearAllMocks();
    resetTransportMock({ resetBpm: true });
  });
  ```

- Remove now-orphaned imports: `type TransportHandler` from the `transportMock` import (only the deleted `getLoopStartHandler` used it) and `FooMeasure` from the `../../types` type import (only the deleted fixtures used it). Keep `scheduledRepeats`, `transportHandlers`, `transportMock`, `transportTicksMock`, `transportBpmMock`, and the `FooSignature`/`FooTime`/`TimelineTrack` types — all still used.
- Every call site (`getRepeatCallback('4n')`, `getLoopStartHandler()(...)`, `makeMeasureFixture(...)`, `makeTimelineFixture(...)`, `makeTransportService()`'s default) keeps its exact current form; the shared defaults reproduce the local semantics. Keep the local composition helpers (`createTimelineServiceDouble`, `makeTransportService`, `makeSongTransportService`, `makeRealTimelineService`) and the local `vi.mock('tone')` factory unchanged.

`$APP/src/app/audio/services/Metronome/createMetronomeService.test.ts`:

- Delete the local `RecordingSamplerDouble` class (`:21-26`), `makeMeasureFixture` and its no-arg `makeTimelineFixture` (`:50-72`), `getTickCallback` (`:114-122`), and `tickAt` (`:124-127`).
- Add imports: `tickAt`, `getRepeatCallback`, `getLoopStartHandler` from `'../../../../test/helpers/transport/getRepeatCallback'`; `resetTransportMock` from `'../../../../test/helpers/transport/resetTransportMock'`; `makeDefaultTimelineFixture` from `'../../../../test/helpers/timeline/makeTimelineFixture'`; `createRecordingSamplerDoubleClass` from `'../../../../test/helpers/sampler/createRecordingSamplerDoubleClass'`.
- Replace the deleted class with `const RecordingSamplerDouble = createRecordingSamplerDoubleClass(samplerMocks);` immediately after the `samplerMocks` declaration (`:19`). Keep `createSamplerServiceDouble()` and its `as unknown as typeof Sampler` cast unchanged.
- In `createTimelineServiceDouble()` (`:74-78`), replace `makeTimelineFixture()` with `makeDefaultTimelineFixture()`.
- Keep the local `fireLoopStart()` wrapper (`:129-139`) but reimplement its body via the shared handler, preserving the position set and the Tone-style arguments `(1, 60)`:

  ```ts
  function fireLoopStart(): void {
    transportMock.position = '100:0:0';
    getLoopStartHandler()(1, 60);
  }
  ```

- Replace the `beforeEach` body (`:141-156`) with:

  ```ts
  beforeEach(() => {
    vi.clearAllMocks();
    samplerMocks.length = 0;
    resetTransportMock({ resetBpm: true });
  });
  ```

  Note: the shared helper also resets `transportTicksMock` to `undefined`, which this suite never set — behaviour is unchanged.

- In the last case (`:312-327`), replace the direct lookup (`const uiTick = scheduledRepeats.find(...'32n'...); if (...) throw ...; uiTick.callback(0);` at `:318-324`) with `getRepeatCallback('32n')(0);`, keeping the preceding `transportMock.position = '103:0:0';` line and the assertion.
- Remove now-orphaned imports: `scheduledRepeats` and `transportHandlers` (no remaining use after the reset/`fireLoopStart` migration) and the `FooMeasure`/`TimelineTrack` type import at `:9` (only the deleted fixtures used them). Keep `ToneSamplerDouble` (types/`samplerMocks`), `transportMock`, `transportBpmMock`, and the local `vi.mock('tone')` factory unchanged. Every remaining `tickAt(...)` call site keeps its exact current two-argument form (shared default selection `'first'` reproduces `getTickCallback`'s `Array.find` on `'4n'`).

### Step `7 / 11` — Migrate the Sampler suite onto the shared recording class

`$APP/src/app/audio/services/Sampler/createSamplerService.test.ts`:

- Add the import `createRecordingSamplerDoubleClass` from `'../../../../test/helpers/sampler/createRecordingSamplerDoubleClass'`.
- Keep `const samplerMocks: RecordingSamplerDouble[] = [];` (`:8`) and its `beforeEach` reset. Replace the base class of the local subclass: declare `const BaseRecordingSamplerDouble = createRecordingSamplerDoubleClass(samplerMocks);` before the class, then change `class RecordingSamplerDouble extends ToneSamplerDouble` to `class RecordingSamplerDouble extends BaseRecordingSamplerDouble`, deleting the subclass constructor (`:13-16`, registration now happens in the shared base). Keep exactly, unchanged: the `destinationCallCount` field, the `override toDestination(): this` counting body (`:18-22`), `createSamplerServiceDouble()`, the local `vi.mock('tone')` factory, and every test.

### Step `8 / 11` — Migrate `app.test.tsx` and `SettingsForm.test.tsx`; delete the subset case

`$APP/src/app.test.tsx`:

- Delete `renderApp` (`:24-44`), the plural `findButtonsByAccessibleName` (`:46-55`), and `flushAsync` (`:76-79`). Keep the app-specific local helpers `findHeadings`, `findLandmarksByAccessibleName`, and `findBeatSpaces` unchanged.
- Imports: remove `render` from `'solid-js/web'`, the `App` import, and both browser-stub imports. Add `flushAsync` from `'./test/helpers/browser/flushAsync'`, `findButtonsByAccessibleName` from `'./test/helpers/browser/findButtonByAccessibleName'`, and `renderApplication` from `'./test/helpers/browser/renderApplication'`. Keep the local `vi.mock('tone')` factory unchanged.
- Replace every `renderApp()` call site (6) with `await renderApplication({ flush: false })`, and make the four currently synchronous cases (`:81-128`) `async`; the two already-async cases keep their form. No title or assertion changes. (The harness with `flush: false` is the synchronous render the suite already relied on; the `await` only yields a microtask after the synchronous render.)

`$APP/src/app/settings/SettingsForm.test.tsx`:

- Delete `findControl` (`:53-62`), `setValue` (`:64-67`), and `setSelectValue` (`:69-72`). Keep `configuredSignature`, `renderForm`, the `afterEach` service resets, and the local `vi.mock('tone')` factory unchanged.
- Add imports: `findLabelledControl` from `'../../test/helpers/browser/findLabelledControl'` and `setInputValue`, `setSelectValue` from `'../../test/helpers/browser/setInputValue'`.
- Replace every `findControl<T>(label)` call with `findLabelledControl<T>(document, label)` and every `setValue(` call with `setInputValue(` (`setSelectValue(` call sites keep their name, now the shared export).
- Delete the entire case `renders the current signature` (`:141-148`, including its `it(...)` wrapper). This is the plan's only test removal: its `6`/`8` input-value assertions are a strict subset of the following case (`WHEN rendered while stopped it reflects the current tempo and the configured and sounding signature`, `:150-167`), same setup, strictly more assertions. Keep both invalid-numerator loops (`:114-121` and `:181-196`) exactly as they are.

### Step `9 / 11` — Migrate `VisualizationScreen.test.tsx`, preserving first/last and non-reset semantics

`$APP/src/app/screens/VisualizationScreen.test.tsx`:

- In the `vi.mock('tone')` factory (`:22-42`): add `import('../../test/helpers/sampler/createRecordingSamplerDoubleClass')` to the existing `Promise.all` imports, delete the in-factory `RecordingSamplerDouble` class (`:29-34`), and instead declare, before the returned object: `const RecordingSamplerDouble = recordingSamplerFactories.createRecordingSamplerDoubleClass(samplerRegistry.instances);` — naming the destructured fourth import element `recordingSamplerFactories` (or an equivalent local name you keep consistent). The hoisted `samplerRegistry` (`:19`) is passed exactly as before. Keep the returned mock object shape unchanged.
- Before-each reset: replace the field assignments at `:46-50` with the shared call, keeping `vi.clearAllMocks();` first and keeping the explanatory comment (extend it to cover both non-resets):

  ```ts
  beforeEach(() => {
    vi.clearAllMocks();
    // The singleton tempo effect applies the default BPM at import; do not
    // reset the BPM mock here or nothing re-applies it before the Start test.
    // The singleton's scheduled repeats/handlers likewise stay registered.
    resetTransportMock({ clearScheduledRepeats: false });
  });
  ```

  CRITICAL: do not pass `resetBpm` and do not enable clearing here — the transport singleton created this module's repeats once at import, and clearing them would break every `tickAt`/`refreshAt` in this file. (The helper's `transportTicksMock` reset to `undefined` is a no-op here: no screen case sets it.)

- Delete the local helpers: `findLabelledControl` (`:97-108`), `findButtonByAccessibleName` (`:110-122`), `setInputValue` (`:124-127`), `flushAsync` (`:129-132`), `getRepeatCallback`/`tickAt`/`refreshAt` (`:134-152`), and `renderVisualizationApp` (`:176-198`). Keep the suite-specific locals unchanged: `beatStates`, `findButton`, `findSettingsTrigger`, `findSettingsDialog`, `countRepeats`, `findSamplerBySource`, `loadMetronomeSamples`, `startMetronome`, and the `afterEach` service resets.
- Imports: remove `render` from `'solid-js/web'`, the `App` import, and both browser-stub imports. Add, from `'../../test/helpers/browser/...'`: `flushAsync`, `findLabelledControl`, `findButtonByAccessibleName`, `setInputValue`, `renderApplication`; add `tickAt`, `refreshAt` from `'../../test/helpers/transport/getRepeatCallback'` and `resetTransportMock` from `'../../test/helpers/transport/resetTransportMock'`. Do NOT import `setSelectValue` yet (iteration 2 adds its first use). Keep `ToneSamplerDouble`, `contextResumeMock`, `scheduledRepeats` (still used by `countRepeats`), `transportBpmMock`, `transportHandlers`, `transportMock`, and all service imports.
- Call-site conversions (titles and assertions unchanged):
  - Every `await renderVisualizationApp()` becomes `await renderApplication()` (default `flush: true` reproduces the old harness).
  - Every `tickAt(position, time)` becomes `tickAt(position, time, 'last')` — last-match is this suite's current semantics; omitting it would silently switch to first-match.
  - Every `refreshAt(position)` becomes `refreshAt(position, 'last')`.
  - `findLabelledControl(dialog, ...)`, `findButtonByAccessibleName(dialog, ...)`, `setInputValue(...)`, and `await flushAsync()` keep their exact current forms (now shared exports).

### Step `10 / 11` — Format, run focused tests, run `$APP` `npm run ci`, greps, and count check

From `$APP`:

1. Run the Prettier command from `## Operating Instructions` over all created/modified files.
2. Run the focused test command from `## Operating Instructions`. All six suites MUST pass (SettingsForm now 13 cases).
3. Run the full verification: `npm run ci`. It MUST pass (Prettier check, ESLint, `tsc --noEmit`, build, `test:ci` coverage run).
4. Count check: `npm run test` reports **17 files, 190 tests passed** (191 minus the one subset case). Record the exact totals.
5. Greps (from `$APP`):
   - `grep -rn "getDrawMock" src` — no matches.
   - `grep -rn "function makeMeasureFixture\|function tickAt\|function flushAsync\|function getRepeatCallback\|function getLoopStartHandler\|function renderApp\|function renderVisualizationApp\|function findLabelledControl\|function findControl\|function setValue" src/app.test.tsx src/app/screens/VisualizationScreen.test.tsx src/app/settings/SettingsForm.test.tsx src/app/audio/services/Transport/createTransportService.test.ts src/app/audio/services/Metronome/createMetronomeService.test.ts src/app/audio/services/Sampler/createSamplerService.test.ts` — no matches. (The Sampler suite's `class RecordingSamplerDouble extends BaseRecordingSamplerDouble` intentionally remains; `class RecordingSamplerDouble` must have no match in the Metronome and screen suites.)
   - `grep -rn "resetTransportMock(\|getRepeatCallback(\|tickAt(\|refreshAt(" src/app/screens/VisualizationScreen.test.tsx` — the screen `beforeEach` passes `clearScheduledRepeats: false` and no `resetBpm`; every screen `tickAt`/`refreshAt` call passes `'last'`.
   - `grep -rn "makeMeasureFixture" src/app/audio/time/utils.test.ts` — still matches (that file is explicitly unchanged).
6. From `$METRO`, `git status --porcelain` and `git diff --name-only`: confirm the changed set is exactly the 9 created helper files, `transportMock.ts`, and the 6 migrated suites listed in `## Operating Instructions` formatting — 16 files, nothing under `src/app/**` outside test files, nothing else in `$METRO`.

### Step `11 / 11` — Commit `extract-shared-test-helpers`

After all verification is green, create exactly one commit in `$METRO` on branch `main` with the exact message from the blueprint. Do NOT push.

#### Commit: `extract-shared-test-helpers`

**Policy:** `NOPUSH` — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
refactor(metro-one): Extract shared transport and DOM test helpers.

- Add reset, repeat, loop-start, and timeline-fixture helpers under `src/test/helpers`.
- Share flush, render, labelled-control, button, and input/set-value helpers across screen suites.
- Remove subset `renders the current signature` case and unused `getDrawMock` export.
```

Execute from `$METRO`:

1. Stage only the 16 files listed in Step 10 item 6, for example:

   ```bash
   git add apps/one/src/test/helpers/transport/resetTransportMock.ts apps/one/src/test/helpers/transport/getRepeatCallback.ts apps/one/src/test/helpers/transport/transportMock.ts apps/one/src/test/helpers/timeline/makeTimelineFixture.ts apps/one/src/test/helpers/sampler/createRecordingSamplerDoubleClass.ts apps/one/src/test/helpers/browser/flushAsync.ts apps/one/src/test/helpers/browser/findLabelledControl.ts apps/one/src/test/helpers/browser/findButtonByAccessibleName.ts apps/one/src/test/helpers/browser/setInputValue.ts apps/one/src/test/helpers/browser/renderApplication.tsx apps/one/src/app.test.tsx apps/one/src/app/screens/VisualizationScreen.test.tsx apps/one/src/app/settings/SettingsForm.test.tsx apps/one/src/app/audio/services/Transport/createTransportService.test.ts apps/one/src/app/audio/services/Metronome/createMetronomeService.test.ts apps/one/src/app/audio/services/Sampler/createSamplerService.test.ts
   ```

2. Commit with the exact message preserving line breaks:

   ```bash
   git commit -F - <<'EOF'
   refactor(metro-one): Extract shared transport and DOM test helpers.

   - Add reset, repeat, loop-start, and timeline-fixture helpers under `src/test/helpers`.
   - Share flush, render, labelled-control, button, and input/set-value helpers across screen suites.
   - Remove subset `renders the current signature` case and unused `getDrawMock` export.
   EOF
   ```

3. Do NOT run `git push`.
4. Record the resulting commit hash in the report.

## Final Verification

- Verify that exactly one local commit was created in `$METRO` on branch `main` with the exact blueprint message, and that nothing was pushed (`NOPUSH`).
- Verify `$APP` `npm run ci` passes and the runtime total is 190 tests in 17 files (191 minus the single subset case); no other test title or assertion was removed or weakened, and the commit diff touches only test files and `$APP/src/test/helpers/`.
- Verify the greps from Step 10: no `getDrawMock` hits; no local copies of the extracted helpers in the six migrated suites; the screen suite's `'last'` selections and non-clearing/non-BPM `beforeEach` reset intact; `utils.test.ts` unchanged.
- Verify the report was written to `$PROJECT/_backlog/1-done/plan-consolidate-mvp-test-coverage/instructions/extract-shared-test-helpers__report.md` with changed files, baseline/final test evidence, the commit hash, and blockers (`NONE` if none).
- Report according to the "How to Report Back to the Delegator" instructions.
