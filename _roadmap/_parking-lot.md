# Parking Lot: Stickfoo Project Roadmap

WIP tracker for actionable, pending, blocking, and follow-up work. Completed items and resolved blockers are removed from this file and tracked in milestones.

## Ongoing

- **Metro One MVP** — Phases 1 and 2 complete; Phase 3 in progress (Flash DONE; settings overlay DONE including `ui-review`; `consolidate-flash-tests` READY and unblocked) [Milestone: Metro One MVP](../plan/metro/apps/one/_roadmap/4-next/milestone-metro-one-mvp/milestone.md)
- **Port Studio Service Layer** — `READY` plan in `3-now` (instructions written) porting the Studio Sandbox timeline/scheduler (fixes beat-unit no-op); milestone Phase 4 row added, ready for delegation.

---

## ACTIONABLE

- Delegate `consolidate-flash-tests` iterations in order (`consolidate-beat-space-coverage` then `split-flash-playback-coverage`, `consolidate-settings-coverage`, `consolidate-app-surface-coverage`) in delegator mode.
- Delegate `port-studio-service-layer` iterations in order after greenlight (`port-music-time-foundation` → `port-timeline-services` → `port-transport-scheduler` → `rewire-metronome-consumer` → `wire-flash-settings-loop`); plan validated and `READY` in `3-now`.

## PENDING

- Which first: delegate `consolidate-flash-tests` or the `port-studio-service-layer` implementation?

## BLOCKER

None.

---

## Follow-ups

- **Native wrapper selection** — remains TBD (tracked in the milestone).
- **Upstream `onDiscard`** — revisit `deferDetachedDialogShow` when the fixed `@no-comply/standard-ui` release lands.
