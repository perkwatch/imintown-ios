# Town — iOS app (the NEW Town)

A Capacitor shell over the live Town at **https://imintown.app** — the
Dec 2026 Town (the sketch-page build + accounts service that is live today).
This is the new Town app, bundle **`app.imintown.town`**. It is not the old
Town app (the locked `town-fullset` build / `perkwatch/town-ios`), which
stands untouched.

## Automatic updates (by architecture)

The shell loads the live product (`server.url = https://imintown.app` in
`capacitor.config.json`). Nothing of Town's pages is bundled — `www/` holds
only an offline fallback page. Any update to imintown.app is what the app
shows on its next load: no resubmission, no user action. Only native-shell
changes (plugins, icon, permissions) ever need a new build.

## Build

CI: `build-imintown.yml` in `perkwatch/perkwatch-ios` (dispatch-only,
self-hosted Mac runner). `mode=compile` = unsigned build check.
`mode=release` = ASC pre-step (bundle ID + "Town App Store" profile via the
API), archive, TestFlight upload — gated on the App Store Connect app
record existing (portal-only step, named in the workflow's gate message).

Local shape follows the estate pattern (Baby's First Tracker,
`perkwatch/lasttime-ios`): XcodeGen spec at `ios/App/project.yml` compiles
the Capacitor runtime from `node_modules` directly (no CocoaPods on the
runner). Committed `CURRENT_PROJECT_VERSION` base must equal the last
uploaded TestFlight build number; bookkeeping commits carry `[skip ci]`.
