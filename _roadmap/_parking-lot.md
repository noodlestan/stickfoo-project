# Parking Lot: Stickfoo Project Roadmap

WIP tracker for actionable, pending, blocking, and follow-up work. Completed items and resolved blockers are removed from this file and tracked in milestones.

## Ongoing

- **Metro One MVP** — Phases 1 and 2 complete; Phase 3 in progress (Flash DONE; settings overlay DONE including `ui-review`; Studio service-layer port DONE, fixed, and documented in stickfoo-metro knowledge; `consolidate-flash-tests` READY and unblocked — next) [Milestone: Metro One MVP](../plan/metro/apps/one/_roadmap/4-next/milestone-metro-one-mvp/milestone.md)

---

## ACTIONABLE

- Delegate `consolidate-flash-tests` iterations in order (`consolidate-beat-space-coverage` then `split-flash-playback-coverage`, `consolidate-settings-coverage`, `consolidate-app-surface-coverage`) in delegator mode.

## PENDING

None.

## BLOCKER

None.

---

## Follow-ups

- **Native wrapper selection** — remains TBD (tracked in the milestone).
- **Upstream `onDiscard`** — revisit `deferDetachedDialogShow` when the fixed `@no-comply/standard-ui` release lands.
- **Pre-extraction seams** — signature-push inversion, transport injection, folder-cycle break; recorded in stickfoo-metro `knowledge/design/workarounds-and-technical-debt.md`.
