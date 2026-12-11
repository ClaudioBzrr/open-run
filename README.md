# Open Run

[![Latest release](https://img.shields.io/github/v/release/ClaudioBzrr/open-run?label=download)](https://github.com/ClaudioBzrr/open-run/releases/latest)
[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-ea4aaa?logo=github&logoColor=white)](https://github.com/sponsors/ClaudioBzrr)

[Website and screenshots](https://claudiobzrr.github.io/open-run/) · [Português](https://claudiobzrr.github.io/open-run/pt/) · [Source](https://github.com/ClaudioBzrr/open-run)

A local-first Android app for recording walks and runs. Java + XML Views, no
Compose, no backend and no account.

## Status

This is the `0.6.6` local-first slice:

- Start a run or a walk
- Foreground location service with a 1 Hz high-accuracy request
- Live moving time, distance, current/average pace, accuracy and GPS-loss state
- Pause / resume / finish, with persisted pause intervals
- Room persistence for sessions, track points, pauses and kilometre splits
- Crash/session recovery: resume an unfinished activity or finish/discard it
- Side drawer with language selection, all activities and encrypted backup actions
- Home screen with the 3 most recent activities and **View all**
- Dedicated all-activities screen with swipe-to-delete
- Activity detail screen with a rounded route map, start/end times and total duration
- Pace and elevation performance charts derived from exact moving time
- Kilometre splits list with persisted durations and pace
- Delete activity action with confirmation
- Save or share a PNG activity card with the route and stats
- Export an activity as PDF, Excel (`.xlsx`), GPX (`.gpx`) or Garmin FIT (`.fit`)
- Encrypted local backup/restore (`.runbackup`) using PBKDF2 + AES-256-GCM
- Barometer-assisted elevation, Doppler-assisted live pace and display route smoothing
- In-app language selector (English / Portuguese)
- English (default) and Portuguese (`values-pt`) resources
- Gradient home screen, redesigned live-recording screen and sneaker icon
- No account or cloud sync; Android backups disabled

New in 0.6.6:

- Distance no longer freezes or counts only a small fraction of the route when GPS noise is high. The confirmation tolerance now scales with the reported accuracy instead of using a fixed 4-6 m window, so real movement is no longer mistaken for a new stationary period.
- Movement confirmation also uses a median of the latest five seconds of fixes. This rejects stationary jitter without letting alternating GPS noise reset the distance counter.
- Added regression tests for noisy straight routes, noisy curves and alternating GPS noise, at the filter and tracking-engine levels.

New in 0.6.5:

- Distance is now accumulated from dense fixes while moving instead of collapsing the path between distant anchors into straight chords. Winding runs and walks no longer come out significantly shorter than the distance actually covered.
- Recording starts as soon as a fix meets the activity accuracy limit. Previously a stricter warmup check could keep the session in **Finding GPS** and discard the first part of the activity.
- Stationary jitter is still rejected: movement is confirmed with Doppler speed or a consistent displacement window, and the anchor does not advance while the phone is standing still.

New in 0.6.4:

- Stationary GPS jitter is now rejected using Doppler speed, an accuracy-scaled movement threshold and short confirmation windows. Stale location fixes older than 2 seconds are ignored.

New in 0.6.3:

- The home hero no longer shows the kicker line, reducing its height.

New in 0.6.2:

- The navigation menu button is now on the left side of the home hero.

New in 0.6.1:

- A navigation drawer replaces the language chip. It contains system/English/
  Portuguese language choices, a link to the complete activity history, and
  **Export encrypted backup** / **Restore encrypted backup** actions.
- The home screen now shows at most the three most recent activities. A
  **View all** action opens the dedicated history screen with the full list.
- The dedicated history screen defaults to the four most recent activities when
  opened from the drawer; its **View all** action expands the complete list.
  It uses the same swipe-to-delete behavior and opens the existing detail
  screen.
- Backup import/export moved out of the long home feed and into the drawer.

New in 0.6.0:

- Session recovery. If the process or service dies during a recording, the
  unfinished session is kept in Room. On the next launch the app offers
  **Resume**, **Finish and save** or **Discard**. Resuming restores points,
  distance, pauses and splits and resumes the foreground service. The service
  also uses `START_STICKY` while active so Android can restart it in the same
  boot.
- GPX 1.1 and Garmin FIT export from the activity export menu. FIT uses the
  official Garmin SDK and includes records, laps, session and activity
  messages.
- Encrypted backup/restore from the navigation drawer. The `.runbackup` file contains
  finished sessions, points, pauses and splits, encrypted with a
  passphrase-derived AES-256-GCM key. Salt and nonce are per export; the
  passphrase is never stored. Import merges newer sessions by UUID.
- Pauses are persisted as intervals and every accepted point now stores its
  exact moving elapsed time. Kilometre splits are persisted and shown in the
  detail screen. Charts use the per-point moving clock instead of scaling the
  wall clock.
- Barometric altitude is calibrated against the first valid GPS altitude and
  preferred over GPS elevation. Live pace prefers Doppler speed when it is
  valid. The detail map and share card smooth the route for display only; raw
  accepted points remain the source of truth for distance and exports.

New in 0.5.3:

- Recent activity rows no longer show a trash button. Swipe a row to the left
  to delete it; the confirmation dialog is unchanged.
- The activity detail delete action now uses a high-contrast red-and-white
  icon, so the trash glyph stays readable in dark mode without relying on menu
  icon tinting.

New in 0.5.2:

- Export from the detail toolbar: a one-page PDF report with route sketch,
  stats and charts, or an Excel workbook with a summary sheet and every track
  point
- Toolbar actions now tint their icons explicitly, so the delete icon keeps
  its destructive color in light and dark themes

New in 0.5.1:

- Rounded route-map card with a loading state, adaptive height and a
  recenter/fit-route control
- Thicker route line with a light casing, rounded caps and circular start/end
  markers; improved readability for long, zoomed-out routes
- Delete button on every history row and swipe-left-to-delete, both with a
  destructive-color confirmation dialog
- Improved share-card route rendering for long routes and a cleaner fallback
  map background
- OpenStreetMap user agent with project contact information

New in 0.5.0:

- Pace chart with a rolling 30-second window and downsampling
- Elevation chart from barometer/GPS altitude samples
- Custom dependency-free chart view
- Delete activity from the detail toolbar; Room cascades the track points
- GPS precision pass: fix timestamps use `elapsedRealtimeNanos`, vertical
  accuracy is filtered, run accuracy thresholds are tighter, and the timeout
  path no longer accepts a deliberately inaccurate first fix
- Minimum accepted movement segment increased to reduce stationary jitter

New in 0.4.0:

- Shareable 1080x1350 PNG card with the route on an OpenStreetMap background
- Start/end markers, distance, duration, pace, start/end time and elevation
- **Save image** via the system file picker and **Share** via the Android share sheet
- Share-card tile cache in app-private cache storage
- Graceful fallback to a clean map-style background when tiles cannot be loaded

New in 0.3.0:

- Route map after finishing (osmdroid + OpenStreetMap tiles)
- Start/end markers and automatic zoom to the recorded route
- Start time, end time, total duration and moving time on the detail screen
- Tapping a history item opens the same detail screen
- Language chip in the home header with English, Portuguese and system default
- `INTERNET` is requested only to load map tiles

Fixed in 0.2.0:

- Added the missing `WAKE_LOCK` permission, which caused a `SecurityException`
  and closed the app as soon as recording started
- Foreground service start is deferred until the activity is resumed and is
  protected against platform/API failures
- FusedLocation initialisation and update failures are handled without
  crashing

Not implemented yet:

- Importing GPX/FIT files into the app (export is supported; backups are the
  import path)
- Auto-pause UI toggle, cadence, heart rate
- Battery-optimization onboarding for aggressive OEMs
- Automatic background resurrection after a force-stop or reboot; the app asks
  the user before resuming in those cases
- Play Store publishing (not planned for now)

## Requirements

- JDK 17
- Android SDK with platform 35 and build-tools 35.0.0
- Google Play Services on the device (FusedLocationProvider)
- Internet access for map tiles; tiles are cached by osmdroid
- Gradle is provided by the wrapper

This repository was built with:

- JDK 17.0.20.1 (Temurin)
- Android SDK 35
- Gradle 8.10.2
- Android Gradle Plugin 8.7.3

On this machine the tools live outside the repository. Set them for the
current PowerShell session:

```powershell
$env:JAVA_HOME = "C:\dev\tools\jdk17\jdk-17.0.20.1+1"
$env:ANDROID_HOME = "C:\dev\tools\android-sdk"
$env:ANDROID_SDK_ROOT = $env:ANDROID_HOME
$env:PATH = "$env:JAVA_HOME\bin;$env:ANDROID_HOME\platform-tools;$env:PATH"
```

Create `local.properties` with the SDK path:

```properties
sdk.dir=C:/dev/tools/android-sdk
```

`local.properties` is intentionally ignored by Git.

`targetSdk` is 34 in this first slice. Moving to 35 requires handling
edge-to-edge window insets in all activities; that is deliberately left for the
next UI pass.

## Build and test

```powershell
# Unit tests for the pure-Java core and export writers
.\gradlew.bat :core:test :app:testDebugUnitTest

# Debug APK and instrumented-test APK (compile)
.\gradlew.bat :app:assembleDebug :app:assembleDebugAndroidTest

# Instrumented tests (connected device/emulator)
.\gradlew.bat :app:connectedDebugAndroidTest

# Signed release APK (requires keystore.properties or CI env vars)
.\gradlew.bat :app:assembleRelease

# Lint report
.\gradlew.bat :app:lintDebug
```

APK outputs:

```text
app/build/outputs/apk/debug/app-debug.apk
app/build/outputs/apk/release/app-release.apk
```

GitHub Actions runs unit tests, assembles debug/test APKs and lint on every
push/PR, and runs the instrumented tests on an API 34 emulator. The release
workflow builds and attaches a signed APK when a `v*` tag is pushed.

If you are updating from `0.1.0`, the first launch recreates the local
development database because the Room schema changed in `0.2.0`. Updates from
`0.2.0` keep the existing activities. Version `0.6.0` adds a non-destructive
Room migration from schema 2 to 3.

### Release signing

`app/build.gradle` reads signing values from an ignored
`keystore.properties` file in the repository root, or from these environment
variables in CI:

- `OPENRUN_KEYSTORE_FILE`
- `OPENRUN_KEYSTORE_PASSWORD`
- `OPENRUN_KEY_ALIAS`
- `OPENRUN_KEY_PASSWORD`

This workspace has a local release keystore outside the repository at
`C:\dev\open-run-keystore\openrun-release.jks`, with the matching
`keystore.properties` in the repository root (ignored by Git). Back up both
files somewhere safe: losing the keystore means future APKs cannot update an
installed release.

For GitHub Actions, create these repository secrets:

- `OPENRUN_KEYSTORE_BASE64`: base64 of the `.jks` file
- `OPENRUN_KEYSTORE_PASSWORD`
- `OPENRUN_KEY_ALIAS`
- `OPENRUN_KEY_PASSWORD`

```powershell
[Convert]::ToBase64String(
  [IO.File]::ReadAllBytes("C:\dev\open-run-keystore\openrun-release.jks")
)
```

Pushing a `v*` tag runs `.github/workflows/release.yml`, builds
`app-release.apk` and attaches it to a GitHub release.

Install on a connected device:

```powershell
& "$env:ANDROID_HOME\platform-tools\adb.exe" install -r app\build\outputs\apk\debug\app-debug.apk
```

The project is designed to be built from the command line. It does not rely on
Android Studio previews.

## Manual test checklist

There is no emulator image in this workspace; use a physical device with Google
Play Services.

1. Install the debug APK and open the app.
2. Tap **Start a walk**. Grant precise location and notifications.
3. Wait for the status to change from **Finding GPS…** to **Recording**.
4. Walk at least 100 m and confirm that distance and pace update.
5. Turn the screen off for two minutes. Confirm that the notification remains
   and that distance continues to increase.
6. Pause and resume from the notification. Confirm that paused time does not
   increase the moving time.
7. Finish from the app. The detail screen must open with the map, route line,
   start/end markers, start/end times and total duration.
8. Confirm that the pace and elevation charts are drawn below the details.
9. Go back home and tap the saved activity. The same detail screen must open.
10. Confirm that the home screen shows at most three recent activities and that
    **View all** opens the complete history screen, including swipe-to-delete.
11. Open the drawer from the menu button and select **All activities**. Confirm
    that it shows the four most recent by default and that **View all** expands
    the complete history.
12. Confirm that the **Splits** card lists each kilometre with duration and pace.
13. Change the app language from the drawer. The UI must switch immediately and
    survive an app restart; the selected language must be checked in the drawer.
14. Open the activity detail and use **Share**. The generated card must show the
    route, start/end markers, start/end times, duration and stats.
15. Use **Save image** and choose a destination in the system file picker.
16. Use **Export** and save **PDF**, **Excel**, **GPX** and **Garmin FIT**. Check
    the GPX in any GPX viewer and the FIT in Garmin Connect/Strava or a FIT
    parser.
17. Use the trash icon in the detail toolbar to delete an activity. Confirm that
    it disappears from the history after returning home.
18. Export an encrypted backup from the drawer, restore it with the correct
    passphrase, and confirm the activity returns. A wrong passphrase must show
    an error and must not change the database.
17. Force-stop the app during a session and reopen it. The recovery dialog must
    offer **Resume**, **Finish and save** and **Discard**. Resume must restore
    the route, moving time, splits and pause state.
18. While paused, force-stop and reopen. Resume must restore the paused state;
    finish must save the activity with the pause included.
19. On a device with a pressure sensor, compare a hilly activity's elevation
    with GPS-only output. Without a barometer, elevation must fall back to GPS.
20. Reboot the phone during a session and reopen the app. Resume must not be
    offered across a reboot; **Finish and save** must preserve the stored data.

## Project layout

```text
core/                       Pure Java domain module, no Android imports
  model/                    ActivityType, RawFix, TrackPoint, Split,
                            TrackingSnapshot, SessionSummary
  stats/                    GeoMath, TrackFilter, TrackingEngine

app/
  data/                     Room entities, DAO, database, repository
  tracking/                 Foreground service, FusedLocation, state holder,
                            barometer and recovery policy
  ui/                       MainActivity, RecordActivity,
                            SessionDetailActivity, AllActivitiesActivity,
                            PerformanceChartView, history adapter,
                            shared delete dialog
  util/                     Formatting, in-app language selection,
                            PerformanceSeriesBuilder, ShareCardGenerator,
                            SessionPdfWriter, SessionXlsxWriter,
                            SessionGpxWriter, SessionFitWriter,
                            BackupManager
  res/values/               English strings and colors
  res/values-pt/            Portuguese strings
  res/values-night/         Dark palette
  res/xml/locales_config.xml  Android 13 per-app language metadata
  res/xml/file_paths.xml    FileProvider path for generated share cards
```

The route map and the share-card background use
[osmdroid](https://github.com/osmdroid/osmdroid) with OpenStreetMap tiles. No
Google Maps API key is required. Tile requests use the app package name as the
HTTP user agent and include the required OpenStreetMap attribution in the map
and on the generated card. For a public release with significant traffic, switch
to a tile provider whose usage policy covers your distribution.

### Why the core is separate

`core` is a `java-library` module and must not import `android.*`. The tracking
state machine and all math can be tested on the JVM by replaying synthetic
location fixes. This is also the part most likely to be reused if the app ever
gets an iOS sibling.

## How recording works

1. `RecordActivity` requests fine location (and notifications) and starts
   `TrackingService` as a foreground service.
2. The service creates a session row, starts a 1 Hz
   `PRIORITY_HIGH_ACCURACY` request and feeds fixes to `TrackingEngine`.
3. `TrackFilter` rejects bad accuracy, duplicate/stale timestamps, impossible
   jumps and stationary jitter. The minimum movement threshold scales with
   accuracy, and Doppler speed keeps a stationary phone from generating a
   wandering route.
4. Accepted points are written to Room in order with their moving elapsed
   time. Summaries are persisted every five seconds and on state changes.
5. Pause/resume writes a pause interval; splits are persisted as each kilometre
   is crossed.
6. Finishing closes any open pause, persists remaining splits, computes the
   final summary, marks the session `FINISHED`, updates the Room row and posts a
   one-shot event to the UI.
7. `RecordActivity` opens `SessionDetailActivity`, which loads the accepted
   points, splits and route.
8. The notification actions pause, resume and finish without opening the app.
9. If the service/process dies, the unfinished row remains. The next launch
   restores it after the user chooses **Resume**. Sessions interrupted by a
   reboot or an older incompatible row are finished/discarded explicitly.

The service holds a partial wake lock while recording and releases it on
stop/destroy.

### GPS and movement accuracy

- Sampling uses `PRIORITY_HIGH_ACCURACY` at 1 Hz while a foreground service
  keeps the process alive with the screen off.
- Point timing uses the fix's `elapsedRealtimeNanos`, not the time at which the
  callback happened to run. Batched or delayed fixes therefore keep their real
  spacing.
- Runs accept horizontal accuracy up to 25 m; walks use 30 m. A fix within that
  limit starts the recording immediately. Points with altitude vertical
  accuracy worse than 30 m are stored without altitude instead of polluting
  elevation data.
- The session stays in **Finding GPS** until a fix within the accuracy
  threshold arrives. It does not start the stopwatch with a known-bad fix.
- Distance uses Haversine between accepted points and rejects implied speeds
  above the activity limit. Once movement is confirmed, fixes are kept dense:
  the minimum segment is 1 m and grows only mildly with accuracy (up to 3 m),
  so curves are preserved instead of being replaced by long chords.
- While Doppler speed is near zero, the filter keeps the previous anchor until
  the displacement is clearly outside the current accuracy radius. Without a
  reliable speed, movement must show a consistent direction over a short time
  window. The confirmation tolerance scales with accuracy, and a median of the
  latest fixes provides a second, noise-resistant movement signal, so GPS
  jitter cannot reset the count and freeze distance. A single multipath jump
  never becomes a track segment.
- Location requests reject cached fixes older than two seconds, so a stale
  position is not mistaken for new movement.
- A pressure sensor, when present, provides barometric altitude after a GPS
  calibration at the first valid altitude. GPS altitude is the fallback.
- Doppler speed from the location fix is preferred for live current pace when
  valid; average pace and distance still come from accepted positions.
- Pausing resets the segment anchor so movement while paused is not added to
  the route. Pause intervals are stored in Room.
- The detail map and share card smooth the route for display only. Raw accepted
  points remain the source of truth for distance and GPX/FIT exports.

The performance charts are derived from accepted points. Each point stores a
moving elapsed time that excludes pauses; pace uses a rolling 30-second window
on that clock and elevation uses a smoothed altitude series. Both are
downsampled for drawing and do not require a network connection. Kilometre
splits are computed from the same moving clock and persisted.

## Localization

All user-facing text lives in resources:

- `app/src/main/res/values/strings.xml` — English (default)
- `app/src/main/res/values-pt/strings.xml` — Portuguese

Language can be changed inside the app from the navigation drawer. The
language submenu offers system default, English and Portuguese. On Android
13+ the choice is persisted by the platform per-app language mechanism; on
older versions the choice is stored in app preferences and applied on startup.

To add another language, copy `values/strings.xml` to
`values-<language>/strings.xml`, translate the values and add the locale to
`res/xml/locales_config.xml`. Units are metric (km and min/km). Numeric
formatting uses the device or in-app locale, so Portuguese shows `5,00 km` and
`6:30 /km`.

## Privacy notes

- The app has no account and no cloud sync. Activity data stays in the
  app-private Room database.
- `INTERNET` is requested only for OpenStreetMap map tiles in the detail screen
  and for the optional share-card background. Loading or panning the map sends
  the viewed tile coordinates to the tile server; the recorded track is not
  uploaded as a file.
- `android:allowBackup="false"` plus backup exclusion rules keep the database
  out of Google backups.
- Location samples never leave the device in this version.
- The `.runbackup` file is a user-initiated local export. It is encrypted with
  a passphrase-derived AES-256-GCM key; the passphrase is not stored by the
  app. GPX and FIT exports are intentionally unencrypted interoperability
  formats, so treat them as you would any other location file.

## Support

If Open Run is useful to you, you can support development via
[GitHub Sponsors](https://github.com/sponsors/ClaudioBzrr).

## Next milestone

The next high-value work is:

1. GPX/FIT import and a stable backup merge preview.
2. Auto-pause controls and a pause-aware splits chart.
3. Battery-optimization onboarding for aggressive OEMs.
4. More instrumented coverage for the recording service and recovery flow.

Play Store publishing is intentionally out of scope for now; APKs are
distributed through GitHub Releases.
