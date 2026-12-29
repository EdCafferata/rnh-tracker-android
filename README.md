# RNH Tracker (Android)

🔒 Laatste security check: 2026-12-25 13:18 CET

[![Get it on Google Play](https://img.shields.io/badge/Google%20Play-live%20🟢-brightgreen)](https://play.google.com/store/apps/details?id=info.cafferata.rnhtracker)

Android port of [RNH GPX Tracker](https://github.com/EdCafferata/RNH-GpxTracker) (internally `OpenRHNTracker`), a free GPX tracker originally built for the Ronde om Noord-Holland.

🟢 **Live on Google Play** since 29 November 2026 (1.1.0, vc3): https://play.google.com/store/apps/details?id=info.cafferata.rnhtracker

This is a rebrand of [BVK Tracker Android](https://github.com/EdCafferata/bvk-tracker-android) — the iOS app is itself a clone of BVK GPX Tracker, so the Android port follows the same pattern: same architecture, different branding, colors, and default map location. See that repo's README for the shared feature list and for what is not ported yet.

## Status

**Working (same as BVK Tracker Android):**
- Map view (osmdroid): OpenStreetMap, Carto DB, Carto DB Retina, OpenTopoMap, Carto DB Dark Matter, with an OpenSeaMap sea-marks overlay toggle
- Live GPS tracking via a foreground service (plain platform `LocationManager`, no Play Services dependency), start/stop, live distance + speed, "follow my location"
- Save as standard `.gpx`, share via the system share sheet, saved-tracks list with delete
- Verified end-to-end on the emulator with simulated GPS movement near the route's IJmuiden starting point

**New in 1.1.0:**
- Wind, temperature and water level (Open-Meteo and Rijkswaterstaat) for a fixed point at IJmuiden; your own location is not sent for this. Missing values show as "—"
- Recovery copy of the running recording, put back as a normal file if Android closed the app
- Optional live sharing on [alltrexx.live](https://alltrexx.live) (info menu), off by default, at most one position every 15 seconds

**Not yet ported:** same list as BVK Tracker Android — waves, air pressure, rain and visibility, OpenWeatherMap tile overlays, scale bar, full preferences, translations, Wear OS companion.

## Requirements

- JDK 17+ (project built and tested with Homebrew's `openjdk@21`)
- Android SDK, compileSdk 36, minSdk 26
- Gradle 9.6.1+ (via the included wrapper)

## Build

```bash
export JAVA_HOME=/opt/homebrew/opt/openjdk@21/libexec/openjdk.jdk/Contents/Home
export ANDROID_HOME=/opt/homebrew/share/android-commandlinetools   # or your own SDK path
./gradlew assembleDebug
```

The debug APK lands at `app/build/outputs/apk/debug/app-debug.apk`.

## Licence

GPL-3.0 — see [LICENSE](LICENSE), same as the iOS app.
