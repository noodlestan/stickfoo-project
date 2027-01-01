# Parking Lot: Stickfoo Project Roadmap

WIP tracker for actionable, pending, blocking, and follow-up work. Completed items and resolved blockers are removed from this file and tracked in milestones.

## Ongoing

- **Metro One MVP** — Phases 1 and 2 complete; Phase 3 in progress (Flash DONE; settings overlay DONE including `ui-review`; `consolidate-flash-tests` READY and unblocked) [Milestone: Metro One MVP](../plan/metro/apps/one/_roadmap/4-next/milestone-metro-one-mvp/milestone.md)
- **Port Studio Service Layer** — `DONE` plan in `1-done` porting the Studio Sandbox timeline/scheduler (fixes beat-unit no-op).

---

## ACTIONABLE

- Delegate `consolidate-flash-tests` iterations in order (`consolidate-beat-space-coverage` then `split-flash-playback-coverage`, `consolidate-settings-coverage`, `consolidate-app-surface-coverage`) in delegator mode.

## PENDING

- Which first: delegate `consolidate-flash-tests` or the `port-studio-service-layer` implementation?

## BLOCKER

None.

---

## Follow-ups

- **Native wrapper selection** — remains TBD (tracked in the milestone).
- **Upstream `onDiscard`** — revisit `deferDetachedDialogShow` when the fixed `@no-comply/standard-ui` release lands.
