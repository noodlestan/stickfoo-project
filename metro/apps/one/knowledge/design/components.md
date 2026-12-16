# Design: Metro One Components

**Purpose:** Identify ownership and boundaries of the implemented Phase 1 application components.

## App

**Responsibility:** Compose the application-wide system context, router, root providers, and route table.

**Location:** `apps/one/src/app.tsx`

**Relationships:** Wraps the router with `SystemContextProvider`; configures `AppRoot` as the router root and renders `Routes` inside the router.

## AppRoot

**Responsibility:** Establish the application service and UI-root provider boundary for the active route.

**Location:** `apps/one/src/app/AppRoot.tsx`

**Relationships:** The router renders this root around its route content. It nests `UIRootProvider` inside `AppServicesProvider`.

## VisualizationScreen

**Responsibility:** Render the default `/` screen, the prototype Visualization content boundary, navigation to About, and the Settings overlay owner state.

**Location:** `apps/one/src/app/screens/VisualizationScreen.tsx`

**Relationships:** Uses `SettingsTrigger` and `SettingsDialog`; navigates to `/about`. The local visibility signal controls only whether the dialog is shown.

## SettingsTrigger

**Responsibility:** Render the Settings button and expose dialog semantics and current expanded state.

**Location:** `apps/one/src/app/settings/SettingsTrigger.tsx`

**Relationships:** Receives visibility and open-handler props from `VisualizationScreen`.

## SettingsDialog

**Responsibility:** Render the Settings modal shell, placeholder content, and close action.

**Location:** `apps/one/src/app/settings/SettingsDialog.tsx`

**Relationships:** Receives visibility and close-handler props from `VisualizationScreen`. It uses `deferDetachedDialogShow` as a temporary workaround for the installed Standard UI dialog behavior; the helper is pending an upstream fix.

## AboutScreen

**Responsibility:** Render the About destination and return to the default Visualization route.

**Location:** `apps/one/src/app/screens/AboutScreen.tsx`

**Relationships:** Registered by `Routes` at `/about` and navigates to `/` through the existing router.

## Test Helpers

**Responsibility:** Keep browser API doubles separate from application tests.

**Location:** `apps/one/src/test/helpers/browser/`

**Ownership:** `installDialogMethodsStub.ts` supplies and restores the dialog method doubles used by browser-render tests in jsdom. `installMatchMediaStub.ts` supplies and restores the `matchMedia` double. The consolidated Phase 1 screen and interaction tests are in `apps/one/src/app.test.tsx`; coverage excludes the helper directory.
