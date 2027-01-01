# Parking Lot: Stickfoo Project Roadmap

WIP tracker for actionable, pending, blocking, and follow-up work. Completed items and resolved blockers are removed from this file and tracked in milestones.

## Ongoing

- **Metro One MVP** — Phases 1 and 2 complete; Phase 3 in progress (Flash DONE; settings overlay DONE including `ui-review`; `consolidate-flash-tests` READY and unblocked) [Milestone: Metro One MVP](../plan/metro/apps/one/_roadmap/4-next/milestone-metro-one-mvp/milestone.md)
- **Port Studio Service Layer** — `READY` plan (instructions written) porting the Studio Sandbox timeline/scheduler (fixes beat-unit no-op); milestone Phase 4 row added.

---

## ACTIONABLE

- Delegate `consolidate-flash-tests` iterations in order (`consolidate-beat-space-coverage` then `split-flash-playback-coverage`, `consolidate-settings-coverage`, `consolidate-app-surface-coverage`) in delegator mode.
- Refine `port-studio-service-layer` (`port-music-time-foundation` to `PLANNING` plus instructions), then delegate port iterations 1–3 in order.

## PENDING

- Which first: delegate `consolidate-flash-tests` or refine `port-studio-service-layer`?

## BLOCKER

None.

---

## Follow-ups

- **Native wrapper selection** — remains TBD (tracked in the milestone).
- **Upstream `onDiscard`** — revisit `deferDetachedDialogShow` when the fixed `@no-comply/standard-ui` release lands.
