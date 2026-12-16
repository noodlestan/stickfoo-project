# Design: Metro One Application Structure

**Purpose:** Describe the implemented Phase 1 application entry, provider and route boundaries, and verification surface.

## Application Entry

The browser document is `apps/one/index.html`. It provides the `root` element and loads `apps/one/src/index.tsx`, which mounts the default `App` export with SolidJS `render`.

The application composition is owned by `apps/one/src/app.tsx`. It places `SystemContextProvider` outside `Router`, supplies `AppRoot` as the router root, and renders the route declarations inside the router.

`apps/one/src/app/AppRoot.tsx` composes `AppServicesProvider` outside `UIRootProvider`. The implemented provider order is:

1. `SystemContextProvider`
2. `Router`
3. `AppServicesProvider`
4. `UIRootProvider`
5. The active route screen

The router must remain outside `AppServicesProvider`: the service provider reads router location state. The UI root consumes system and settings contexts provided by the surrounding application boundary.

## Routes and Screens

`apps/one/src/app/navigation/Routes.tsx` declares `/` as the default `VisualizationScreen` route and `/about` as the `AboutScreen` route. The About screen returns to `/`, which renders Visualization. These are the implemented Phase 1 screen boundaries.

The Settings overlay is opened from Visualization and starts closed. `VisualizationScreen` owns its visibility with local SolidJS signal state; `SettingsTrigger` exposes the trigger and expanded state, while `SettingsDialog` owns the dialog content and close action. Opening and closing the overlay leaves the Visualization route in place.

The prototype establishes screen composition and navigation only. Playback and audio behavior are outside this implemented structure.

## Phase 1 Verification

Run these commands from the Stickfoo Metro repository root unless a command names a workspace:

```bash
npm run test:unit --workspace @stickfoo/metro-one -- --run
npm run test:unit --workspace @stickfoo/metro-one -- --run --coverage
npm run build --workspace @stickfoo/metro-one
npm run dev --workspace @stickfoo/metro-one
npm run ci
```

The package's Vitest configuration is in `apps/one/vite.config.ts`. Coverage includes application and provider source, excludes tests and test helpers, and declares no numeric threshold.

Phase 1 implementation plans keep each plan's implementation in one local `NOPUSH` commit. This delivery boundary applies to the Phase 1 implementation plans, not the earlier scaffold and convention setup plans.
