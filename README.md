# MTheme

**MTheme** is an Android customisation app for a Dynamic Island-style overlay, a wallpaper-layer Dock, fifteen home-screen widgets, live activity integrations, foldable-phone behaviour and coordinated themes. It is designed to work alongside the device's existing Android launcher rather than replacing it.

This README is the current project guide for the `com.mtheme` source tree. It explains the features that are actually present, where their code lives, how the Android components fit together, which permissions they use, how the isolated network worker is configured, and how to build and validate the project.

MTheme is not a replacement HOME launcher. It does not own the app drawer, launcher folders, Recent Apps, native launcher dock or the placement of ordinary Android widgets. Those remain under the user's installed launcher and Android.

---

## Contents

- [Project at a glance](#project-at-a-glance)
- [Feature overview](#feature-overview)
- [Get started](#get-started)
- [Project structure](#project-structure)
- [App UI and navigation](#app-ui-and-navigation)
- [Dynamic Island](#dynamic-island)
- [Notifications, calls, media and live activities](#notifications-calls-media-and-live-activities)
- [Foldable devices and Pixel Fold positioning](#foldable-devices-and-pixel-fold-positioning)
- [Dock](#dock)
- [Home-screen widgets](#home-screen-widgets)
- [Custom Widget Studio](#custom-widget-studio)
- [Sports and live match data](#sports-and-live-match-data)
- [Weather](#weather)
- [Themes, appearance and system colours](#themes-appearance-and-system-colours)
- [Languages](#languages)
- [Backup, restore and device migration](#backup-restore-and-device-migration)
- [Permissions and privacy](#permissions-and-privacy)
- [Android component registry](#android-component-registry)
- [Data storage and persistence](#data-storage-and-persistence)
- [Build, test and CI](#build-test-and-ci)
- [Code map](#code-map)
- [Troubleshooting](#troubleshooting)
- [Platform boundaries and known limitations](#platform-boundaries-and-known-limitations)
- [Safe-change checklist](#safe-change-checklist)

---

## Project at a glance

| Item | Current project value |
|---|---|
| Product / app name | **MTheme** |
| Android application ID | `com.mtheme` |
| Android namespace | `com.mtheme` |
| Main module | `:app` |
| Compile SDK | 36 |
| Target SDK | 35 |
| Minimum SDK | 33 (Android 13) |
| Java bytecode target | 17 |
| Kotlin | 2.0.20 |
| Android Gradle Plugin | 8.10.1 |
| Gradle distribution | 8.11.1 |
| UI toolkit | Jetpack Compose + Material 3; AppWidgets use `RemoteViews` |
| App languages | System default, English, Polish, French, German and Spanish |
| Registered AppWidget providers | 15 |
| Release build | R8 minification and resource shrinking enabled |

The main Gradle files are [`settings.gradle.kts`](settings.gradle.kts), [`build.gradle.kts`](build.gradle.kts), [`app/build.gradle.kts`](app/build.gradle.kts) and [`gradle.properties`](gradle.properties). The Android manifest and registered platform components are in [`AndroidManifest.xml`](app/src/main/AndroidManifest.xml).

### What MTheme includes

- A configurable Dynamic Island overlay with notification, call, media, navigation, sports and device-state presentation.
- A live-wallpaper Dock surface that appears behind launcher icons and ordinary launcher widgets.
- Fifteen Android AppWidget providers, including a visual Custom Widget Studio.
- Optional Live Sports using a dedicated process for network requests.
- A user-configured Weather feature using the same isolated network-enabled process.
- Foldable detection, hinge-driven visual transitions and separate Pixel Fold cover/inner Island positioning.
- Unified, custom and wallpaper-derived themes.
- An optional Material You / Android system-colour palette for the **MTheme app UI only**.
- English, Polish, French, German and Spanish app UI, plus follow-system language selection.
- Local settings backup and restore.

The current build does **not** register a Tasks widget, create a replacement launcher, or provide an app-icon pack/shortcut manager. The old unused Tasks metadata file is not an active provider.

---

## Feature overview

| Area | Main capability | Primary implementation |
|---|---|---|
| App navigation | Home, Dynamic Island, Dock, Widgets, Live Sports, Unified Themes and Settings | [`MainActivity.kt`](app/src/main/java/com/mtheme/ui/settings/MainActivity.kt) |
| Dynamic Island | Foreground overlay, expanded states, interaction and visibility rules | [`IslandService.kt`](app/src/main/java/com/mtheme/service/IslandService.kt), [`IslandOverlay.kt`](app/src/main/java/com/mtheme/ui/island/IslandOverlay.kt) |
| Notification/media bridge | Notifications, RemoteInput replies and media sessions | [`IslandNotificationListener.kt`](app/src/main/java/com/mtheme/service/IslandNotificationListener.kt) |
| Foldables | Hinge angle, posture selection, fold visual treatment and Pixel Fold geometry | [`FoldAnimationController.kt`](app/src/main/java/com/mtheme/service/FoldAnimationController.kt) |
| Dock | Wallpaper canvas, glass treatment, home visibility and transitions | [`DockWallpaperService.kt`](app/src/main/java/com/mtheme/service/DockWallpaperService.kt) |
| Widgets | 15 AppWidget providers and preview publishing | [`AndroidManifest.xml`](app/src/main/AndroidManifest.xml), [`WidgetPreviews.kt`](app/src/main/java/com/mtheme/service/WidgetPreviews.kt) |
| Custom widgets | Drag-and-drop visual builder and RemoteViews renderer | [`CustomWidgetStudioScreen.kt`](app/src/main/java/com/mtheme/ui/settings/CustomWidgetStudioScreen.kt), [`CustomWidgetLayoutRenderer.kt`](app/src/main/java/com/mtheme/service/CustomWidgetLayoutRenderer.kt) |
| Live Sports | ESPN/TheSportsDB scoreboards and event detail data | [`SportsNetworkService.kt`](app/src/main/java/com/mtheme/service/SportsNetworkService.kt) |
| Weather | Selected-city forecast, details page and local cache | [`WeatherNetworkJobService.kt`](app/src/main/java/com/mtheme/service/WeatherNetworkJobService.kt) |
| Themes | Presets, custom theme, wallpaper palette and app system colours | [`UnifiedThemePresets.kt`](app/src/main/java/com/mtheme/ui/settings/UnifiedThemePresets.kt), [`SettingsScreen.kt`](app/src/main/java/com/mtheme/ui/settings/SettingsScreen.kt) |
| Backup | Local ZIP export/import of portable settings and Dock wallpaper | [`SettingsBackupManager.kt`](app/src/main/java/com/mtheme/data/SettingsBackupManager.kt) |

---

## Get started

### Requirements

- Android Studio with support for Android Gradle Plugin 8.10.1.
- JDK 17.
- Android SDK Platform 36 installed.
- Gradle 8.11.1 for generating the missing Wrapper launcher files (see below).
- Internet access during development may be needed to resolve Gradle/Maven dependencies. This is separate from the MTheme app's runtime network policy.

### Open the project

1. Extract the project archive.
2. Open the **`MTheme` project root** in Android Studio (the folder containing `settings.gradle.kts`).
3. Set the Gradle JDK to JDK 17 and install Android SDK Platform 36 if prompted.
4. Generate the Gradle Wrapper files as described below, or configure Android Studio to use an installed Gradle 8.11.1 distribution.
5. Run Gradle Sync.

### Generate the Gradle Wrapper

The source archive includes the pinned Wrapper properties file and bootstrap scripts, but does not include `gradlew`, `gradlew.bat` or `gradle-wrapper.jar`. The scripts generate the Wrapper using Gradle 8.11.1 and verify the resulting Wrapper JAR checksum.

**Linux / macOS** — install Gradle 8.11.1 and run from the project root:

```bash
gradle --version
bash tools/bootstrap_gradle_wrapper.sh
```

**Windows PowerShell** — install Gradle 8.11.1 and run from the project root:

```powershell
gradle --version
powershell -ExecutionPolicy Bypass -File .\tools\bootstrap_gradle_wrapper.ps1
```

The expected distribution version and SHA-256 checksum are pinned in [`gradle-wrapper.properties`](gradle/wrapper/gradle-wrapper.properties). The wrapper bootstrap scripts are [`bootstrap_gradle_wrapper.sh`](tools/bootstrap_gradle_wrapper.sh) and [`bootstrap_gradle_wrapper.ps1`](tools/bootstrap_gradle_wrapper.ps1).

### Build commands

After the Wrapper has been generated:

```bash
# Compile and package a debug APK
./gradlew :app:assembleDebug

# Run local unit tests
./gradlew :app:testDebugUnitTest

# Build the minified and resource-shrunk release APK
./gradlew :app:assembleRelease

# Run all three release checks together
./gradlew :app:assembleDebug :app:testDebugUnitTest :app:assembleRelease
```

On Windows, use `gradlew.bat` instead of `./gradlew`.

The debug APK is normally written to `app/build/outputs/apk/debug/`; the release APK is normally written to `app/build/outputs/apk/release/`. Confirm the actual output path from the Gradle build log.

---

## Project structure

```text
MTheme/
├── .github/workflows/       # Android CI workflow
├── app/
│   ├── build.gradle.kts     # Android app module, SDK levels, dependencies, R8
│   ├── proguard-rules.pro   # Release shrinker rules
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml
│       │   ├── java/com/mtheme/
│       │   │   ├── data/       # Settings, presets, backup and device geometry
│       │   │   ├── domain/     # State, event models, ordering and pure logic
│       │   │   ├── service/    # Android services, widgets, receivers and workers
│       │   │   ├── sports/     # Sport catalogue and crest cache/download logic
│       │   │   ├── ui/         # Compose UI, overlay, screens and detail activities
│       │   │   └── util/       # Local logging helpers
│       │   └── res/            # Layouts, drawables, strings, XML provider metadata
│       └── test/java/com/mtheme/ # JUnit unit tests
├── gradle/wrapper/          # Pinned Gradle distribution properties
├── tools/                   # Wrapper bootstrap and static project validator
├── PACKAGE_MIGRATION.md     # Notes for the com.mtheme package change
├── README.md
├── build.gradle.kts
└── settings.gradle.kts
```

### Main package responsibilities

- [`data/`](app/src/main/java/com/mtheme/data/) — persistent Island/Dock settings, per-device Dock presets, camera cutout detection and portable backup/import.
- [`domain/`](app/src/main/java/com/mtheme/domain/) — Island state, activity ordering, match event merging and match-clock formatting.
- [`service/`](app/src/main/java/com/mtheme/service/) — Android-owned lifecycle components: overlay service, notification listener, accessibility service, live wallpaper, widget providers, broadcast receivers and scheduled jobs.
- [`sports/`](app/src/main/java/com/mtheme/sports/) — supported sports/league catalogue and locally cached team crests.
- [`ui/island/`](app/src/main/java/com/mtheme/ui/island/) — Compose overlay, glass materials, expanded match/media panels and Island view model.
- [`ui/settings/`](app/src/main/java/com/mtheme/ui/settings/) — main MTheme navigation, feature setup screens, widget editor, themes, language selection and detail screens.
- [`ui/reply/`](app/src/main/java/com/mtheme/ui/reply/) — inline-reply text-entry activity.
- [`res/`](app/src/main/res/) — AppWidget XML metadata and layouts, strings/locales, drawable assets and accessibility configuration.

---

## App UI and navigation

MTheme's main app is a Jetpack Compose application. The launcher entry point is [`MainActivity.kt`](app/src/main/java/com/mtheme/ui/settings/MainActivity.kt), which owns navigation between the app's feature screens and setup/permission flows.

The principal destinations are:

- **Home** — links to Dynamic Island, Dock, Widgets, Live Sports, Unified Themes and Settings. See [`HomeScreen.kt`](app/src/main/java/com/mtheme/ui/settings/HomeScreen.kt).
- **Dynamic Island** — overlay appearance, sizing, positioning, animation and visibility behaviour. See [`SettingsScreen.kt`](app/src/main/java/com/mtheme/ui/settings/SettingsScreen.kt).
- **Dock** — live-wallpaper surface, appearance, geometry and transitions. See [`DockScreen.kt`](app/src/main/java/com/mtheme/ui/settings/DockScreen.kt).
- **Widgets** — catalogue and setup entry points for the Android AppWidget providers. See [`WidgetsScreen.kt`](app/src/main/java/com/mtheme/ui/settings/WidgetsScreen.kt).
- **Live Sports** — sport/league/team selection and selected-match tracking. See [`LiveSportsScreen.kt`](app/src/main/java/com/mtheme/ui/settings/LiveSportsScreen.kt).
- **Unified Themes** — built-in theme presets, custom colours, Wallpaper Theme and backup/restore. See [`ThemesBackupScreen.kt`](app/src/main/java/com/mtheme/ui/settings/ThemesBackupScreen.kt).
- **Settings** — app language, app appearance and theme backup/import. See [`SettingsHubScreen.kt`](app/src/main/java/com/mtheme/ui/settings/SettingsHubScreen.kt).

The current in-app visual system is defined in [`SettingsDesign.kt`](app/src/main/java/com/mtheme/ui/settings/SettingsDesign.kt). It provides shared semantic colours, surfaces, cards, section labels, controls and icons. Feature screens reuse those shared components to keep the redesigned MTheme interface consistent.

### System colour option

**Settings → Appearance → Use system colours** optionally applies Android's Material You / Monet wallpaper palette to the MTheme app UI. On supported Android versions, the app reads `dynamicLightColorScheme()` or `dynamicDarkColorScheme()` according to the system's light/dark mode. The selection is stored locally and the palette is refreshed when the app returns to the foreground.

This option affects the **MTheme configuration app UI**. It does not overwrite the separately configured Dynamic Island, Dock or home-screen widget materials. Those are controlled by MTheme's own theme and widget appearance settings. Implementation: [`SettingsScreen.kt`](app/src/main/java/com/mtheme/ui/settings/SettingsScreen.kt), [`SettingsDesign.kt`](app/src/main/java/com/mtheme/ui/settings/SettingsDesign.kt), [`SettingsHubScreen.kt`](app/src/main/java/com/mtheme/ui/settings/SettingsHubScreen.kt) and [`MainActivity.kt`](app/src/main/java/com/mtheme/ui/settings/MainActivity.kt).

---

## Dynamic Island

The Dynamic Island is a foreground overlay service. Android's **Display over other apps** special access is required before MTheme can draw it over other applications.

### Rendering and lifecycle

- [`IslandService.kt`](app/src/main/java/com/mtheme/service/IslandService.kt) owns the overlay window, foreground-service lifecycle, touch target and service-side state wiring.
- [`IslandOverlay.kt`](app/src/main/java/com/mtheme/ui/island/IslandOverlay.kt) renders the compact and expanded Compose presentation.
- [`IslandViewModel.kt`](app/src/main/java/com/mtheme/ui/island/IslandViewModel.kt) connects display state to UI presentation.
- [`IslandStateHolder.kt`](app/src/main/java/com/mtheme/domain/IslandStateHolder.kt) owns prioritisation, alert state, dismissal and queue behaviour.
- [`AppStyles.kt`](app/src/main/java/com/mtheme/ui/island/AppStyles.kt), [`GlassEffect.kt`](app/src/main/java/com/mtheme/ui/island/GlassEffect.kt) and [`GlassCanvasRenderer.kt`](app/src/main/java/com/mtheme/ui/island/GlassCanvasRenderer.kt) define Island styling and glass rendering.

### What the Island can show

- Notifications and supported notification actions.
- Inline replies when the source notification publishes an Android `RemoteInput` action.
- Incoming and ongoing call notification states with a call timer.
- Active media sessions and available playback controls.
- Navigation notifications from supported apps, where those apps publish usable ongoing notification content.
- Selected Live Sports match information.
- Charging/battery and supported system activity indicators, including screen recording, VPN, hotspot and low-battery states where Android/OEM signals are available.
- Fold-transition visual effects on supported foldable devices.

Visibility options include idle/full-screen/landscape behaviour and lock-screen message-text handling. Some foreground-app and launcher-state decisions depend on Usage Access or accessibility signals exposed by the device firmware. They are best-effort integrations, not privileged SystemUI controls.

### Tap and expansion behaviour

The overlay maintains a separate touch target to improve responsiveness around the compact Island. Expanded content is rendered by the Compose overlay. Match-specific and media-specific expansion content is separated into [`MatchExpandedContent.kt`](app/src/main/java/com/mtheme/ui/island/MatchExpandedContent.kt) and [`MediaExpandedContent.kt`](app/src/main/java/com/mtheme/ui/island/MediaExpandedContent.kt).

### Service recovery

The Island service contains lifecycle recovery for supported service/overlay attachment problems. Android and device manufacturers still control process scheduling and special-access grants. A force-stop, permission revocation, vendor battery manager or firmware policy can prevent automatic operation.

---

## Notifications, calls, media and live activities

### Notification and media source

[`IslandNotificationListener.kt`](app/src/main/java/com/mtheme/service/IslandNotificationListener.kt) receives notification events after the user enables MTheme under Android's **Notification access** settings. It normalises notification fields, actions and available media-session metadata for the Island.

- Opening a notification uses its supplied content `PendingIntent` when available; the fallback can open the originating app if its launcher activity is resolvable.
- Reply uses the original notification's `RemoteInput` action. MTheme cannot create an inline-reply action that the source app did not publish.
- Media information and transport commands use Android's available media session/controller. MTheme does not stream or decode Spotify audio itself.
- Phone-call state and call controls remain owned by Android Telecom and the phone/dialer app. MTheme presents notification-derived call state; it is not a replacement dialer.

### Multiple overlapping activities

[`LiveActivityOrdering.kt`](app/src/main/java/com/mtheme/domain/LiveActivityOrdering.kt) assigns stable priorities to important/time-sensitive items. The Island has two visible activity slots; the secondary bubble can cycle through additional active entries while navigation remains pinned as the primary activity under the current ordering rules. Tests: [`LiveActivityOrderingTest.kt`](app/src/test/java/com/mtheme/domain/LiveActivityOrderingTest.kt).

### Stale activity reconciliation

While notification-listener access is connected, MTheme periodically compares its notification-backed state with Android's current active-notification snapshot. This catches missed removal callbacks for notifications from any app. It clears stale MTheme presentation state; it does not delete ordinary notifications from Android's notification shade. MTheme-generated transient battery cards have their own expiry handling.

### Additional indicators

- **Screen recording:** recognised from visible system/recorder notification text. Availability depends on a notification being published to Android's notification-listener API.
- **Hotspot:** detected from the Wi-Fi access-point state broadcast and/or system status notifications. This is OEM-dependent and best-effort.
- **VPN:** read from Android's default-network callback and VPN transport capability. This is local state; it does not make MTheme a VPN client.
- **Calls:** ringing/ongoing call transitions use notification updates and clear on an observed call-end state.
- **Low battery:** uses Android/SystemUI battery warning information and avoids duplicating the source heads-up alert where possible.

### FotMob match notifications

FotMob support is notification-driven. Install FotMob, follow matches there and enable its notifications. MTheme parses the information Android exposes from those notifications; it does not call FotMob's private service or use an independent FotMob polling API.

Relevant code: [`FotMobParser.kt`](app/src/main/java/com/mtheme/service/FotMobParser.kt), [`IslandNotificationListener.kt`](app/src/main/java/com/mtheme/service/IslandNotificationListener.kt) and [`SoccerEventMinuteFormatter.kt`](app/src/main/java/com/mtheme/domain/SoccerEventMinuteFormatter.kt). Match detail quality depends on FotMob's notification content. If the notification omits team/score context, MTheme cannot invent the missing information.

---

## Foldable devices and Pixel Fold positioning

Foldable support has two related but separate responsibilities: detecting physical posture and drawing an optional visual fold transition. The actual change between cover and inner displays remains controlled by Android and the device manufacturer.

### Detection and modes

The Pixel device preset includes **Automatic / Slab / Fold**:

- **Automatic** uses the Android hinge-angle sensor where available and known device/model identifiers as a fallback.
- **Slab** forces ordinary phone behaviour.
- **Fold** exposes foldable controls when automatic identification is unavailable or a manual override is preferred.

The implementation is in [`FoldAnimationController.kt`](app/src/main/java/com/mtheme/service/FoldAnimationController.kt), [`FoldAnimationMath.kt`](app/src/main/java/com/mtheme/service/FoldAnimationMath.kt) and the fold-animation preference helpers in the service package.

### Animation styles

- **iPhone Duo-inspired:** a perspective panel turns around a hinge pivot, with eased progress, rounded moving edges, crease/cast shadows, a moving highlight, a crisp hinge line and bounded compositor blur where supported. A directional frosted treatment is the fallback where live compositor blur is unavailable.
- **Fade to black:** follows the smoothed fold transition and clears during the cover/inner display handoff.
- **Fallback handoff:** if the hinge sensor is unavailable or becomes quiet, MTheme uses available display/configuration state to detect a posture change and play an eased transition.

The Android hinge sensor is an on-change sensor; a requested update rate does not guarantee a continuous stream of degree-by-degree values. The controller therefore smooths between actual readings and uses hysteresis for stable folded/unfolded selection. Frame callbacks and animators are cancelled when the visual overlay is detached or disabled.

### Pixel Fold Island geometry

The cover and inner X positions are stored separately. Current requested defaults:

| Setting | Cover display | Inner display |
|---|---:|---:|
| Width | 68 dp | 68 dp |
| Height | 34 dp | 34 dp |
| X offset | 0 dp | 334 dp |
| Y offset | 18 dp | 18 dp |

The inner X setting is applied as the same rightward WindowManager offset used by the normal Dynamic Island position control. Positive values move the Island right. The inner X slider has a wide range for calibration. Width, height and Y remain shared with the cover layout in the current implementation.

Fold geometry and animation preferences are local to the device and are not exported into portable backups. This prevents a Pixel Fold layout from being copied onto a different phone. The visual transition can be disabled independently from posture-based layout switching.

### Privacy boundary

The fold overlay does not capture screenshots, record the display, inspect other apps' rendered pixels or send screen images over the network. Android does not expose arbitrary live app pixels to a normal overlay without a user-approved capture session or privileged system integration. MTheme uses local transforms, shading and supported compositor effects only.

---

## Dock

MTheme's Dock is implemented as an Android live wallpaper, not as a floating overlay. [`DockWallpaperService.kt`](app/src/main/java/com/mtheme/service/DockWallpaperService.kt) draws the selected wallpaper image and Dock surface onto the wallpaper canvas. Launcher icons and ordinary home-screen widgets are drawn above that wallpaper surface, so the Dock appears behind them.

### Appearance and layout

The Dock supports its own saved background/material settings, including Solid, Frosted and Liquid Glass-style looks, tint/strength/blur-related settings, dimensions, position, transitions and selected wallpaper image. Dock settings are configured in [`DockScreen.kt`](app/src/main/java/com/mtheme/ui/settings/DockScreen.kt); the first-run device geometry is centralised in [`DockPresets.kt`](app/src/main/java/com/mtheme/data/DockPresets.kt).

The source defines presets for Pixel, REDMAGIC, Oppo, Nothing and Motorola families. Unknown devices fall back to the default preset. Manual width, height and position controls remain available.

### Visibility and editing state

The wallpaper engine detects whether the selected HOME launcher is foreground and whether its widget/editing UI is active. Accessibility window signals are primary where enabled; Usage Access is used as a fallback where available. OEM launchers expose different view hierarchies and foreground events, so the exact detection can vary by device. Dock diagnostics are in [`DockDiagnostics.kt`](app/src/main/java/com/mtheme/service/DockDiagnostics.kt).

### Important launcher boundary

The Dock is drawn on the wallpaper canvas. That surface cannot host an interactive third-party `AppWidgetHostView` inside the stock launcher's native Dock region. Android's launcher owns its native Dock cells. MTheme does not replace the launcher or claim to insert arbitrary widgets into that private area. Ordinary MTheme widgets are placed on the launcher workspace through Android's standard widget picker.

---

## Home-screen widgets

MTheme registers **15 active AppWidget providers**. Android's launcher owns widget placement, resizing and removal. MTheme supplies each provider's `RemoteViews`, metadata, update logic and configuration UI.

| Widget | Provider / implementation | Main setup UI | Data and interaction |
|---|---|---|---|
| Browser Search | [`BrowserSearchWidgetProvider.kt`](app/src/main/java/com/mtheme/service/BrowserSearchWidgetProvider.kt) | [`BrowserWidgetScreen.kt`](app/src/main/java/com/mtheme/ui/settings/BrowserWidgetScreen.kt) | Search/URL action and separate voice-search action through Android's browser/search handlers. |
| Photo | [`PhotoWidgetProvider.kt`](app/src/main/java/com/mtheme/service/PhotoWidgetProvider.kt) | [`PhotoWidgetScreen.kt`](app/src/main/java/com/mtheme/ui/settings/PhotoWidgetScreen.kt) | User-selected Photo Picker images; local saved URI access; deterministic daily image selection and shape options. |
| Clock & Calendar | [`ClockCalendarWidgetProvider.kt`](app/src/main/java/com/mtheme/service/ClockCalendarWidgetProvider.kt) | [`ClockCalendarWidgetScreen.kt`](app/src/main/java/com/mtheme/ui/settings/ClockCalendarWidgetScreen.kt) | Analog clock and month grid; clock and calendar have separate tap targets. Does not read calendar events. |
| Straight Clock | [`TimeWidgetProvider.kt`](app/src/main/java/com/mtheme/service/TimeWidgetProvider.kt) | [`ClockWidgetsScreen.kt`](app/src/main/java/com/mtheme/ui/settings/ClockWidgetsScreen.kt) | Digital local time with font controls; tap routes to the Android alarm/clock app. |
| Clock + Weather | [`TimeWidgetProvider.kt`](app/src/main/java/com/mtheme/service/TimeWidgetProvider.kt) | [`ExtraWidgetScreens.kt`](app/src/main/java/com/mtheme/ui/settings/ExtraWidgetScreens.kt) | Digital clock and weather summary with separate clock and weather tap targets. |
| Connected Devices | [`DevicesWidgetProvider.kt`](app/src/main/java/com/mtheme/service/DevicesWidgetProvider.kt) | [`DevicesWidgetScreen.kt`](app/src/main/java/com/mtheme/ui/settings/DevicesWidgetScreen.kt) | Bluetooth accessories and last-known battery information; tapping a remembered device opens its local detail page. |
| Sports | [`SportsWidgetProvider.kt`](app/src/main/java/com/mtheme/service/SportsWidgetProvider.kt) | [`SportsWidgetScreen.kt`](app/src/main/java/com/mtheme/ui/settings/SportsWidgetScreen.kt) | Cached scoreboard/fixtures, selected competitions and match selection for the Island. |
| Spotify Player | [`SpotifyWidgetProvider.kt`](app/src/main/java/com/mtheme/service/SpotifyWidgetProvider.kt) | [`SpotifyWidgetScreen.kt`](app/src/main/java/com/mtheme/ui/settings/SpotifyWidgetScreen.kt) | Active Android media-session metadata and transport controls. |
| Spotify Artwork | [`SpotifyWidget2Provider.kt`](app/src/main/java/com/mtheme/service/SpotifyWidget2Provider.kt) | [`SpotifyWidget2Screen.kt`](app/src/main/java/com/mtheme/ui/settings/SpotifyWidget2Screen.kt) | Alternate media artwork presentation sourced from the active media session. |
| Weather | [`WeatherWidgetProvider.kt`](app/src/main/java/com/mtheme/service/WeatherWidgetProvider.kt) | [`ExtraWidgetScreens.kt`](app/src/main/java/com/mtheme/ui/settings/ExtraWidgetScreens.kt) | Selected-city current conditions and forecast from the local weather cache. |
| Agenda | [`AgendaWidgetProvider.kt`](app/src/main/java/com/mtheme/service/AgendaWidgetProvider.kt) | [`ExtraWidgetScreens.kt`](app/src/main/java/com/mtheme/ui/settings/ExtraWidgetScreens.kt) | Upcoming Android Calendar events; requires the user to grant Calendar permission. |
| Activity | [`FitnessWidgetProvider.kt`](app/src/main/java/com/mtheme/service/FitnessWidgetProvider.kt) | [`ExtraWidgetScreens.kt`](app/src/main/java/com/mtheme/ui/settings/ExtraWidgetScreens.kt) | Step/activity information from the supported Android activity-recognition source; requires Activity Recognition permission. |
| Activity 2 | [`FitnessWidget2Provider.kt`](app/src/main/java/com/mtheme/service/FitnessWidget2Provider.kt) | [`FitnessWidget2Screen.kt`](app/src/main/java/com/mtheme/ui/settings/FitnessWidget2Screen.kt) | Steps, goal progress and optional calorie/distance summary. |
| System Information | [`SystemInfoWidgetProvider.kt`](app/src/main/java/com/mtheme/service/SystemInfoWidgetProvider.kt) | [`ExtraWidgetScreens.kt`](app/src/main/java/com/mtheme/ui/settings/ExtraWidgetScreens.kt) | Local battery, memory and storage metrics; opens the System details page. |
| Custom Widget | [`CustomWidgetProvider.kt`](app/src/main/java/com/mtheme/service/CustomWidgetStudio.kt) | [`CustomWidgetStudioScreen.kt`](app/src/main/java/com/mtheme/ui/settings/CustomWidgetStudioScreen.kt) | User-built component tree rendered into a real home-screen `RemoteViews` widget. |

The provider metadata and default sizes are in [`res/xml/`](app/src/main/res/xml/); layouts are in [`res/layout/`](app/src/main/res/layout/). The manifest is the source of truth for provider registration. The current build does not register a Tasks provider.

### Widget refresh and preview pipeline

[`WidgetRefreshManager.kt`](app/src/main/java/com/mtheme/service/WidgetRefreshManager.kt) coalesces bursts of refresh requests, runs widget refresh work off the main thread and isolates errors per provider. A failed refresh receives one bounded retry according to [`WidgetRefreshPolicy.kt`](app/src/main/java/com/mtheme/service/WidgetRefreshPolicy.kt). It does not add a permanent always-running refresh loop.

[`WidgetPreviews.kt`](app/src/main/java/com/mtheme/service/WidgetPreviews.kt) and [`WidgetPreviewExporter.kt`](app/src/main/java/com/mtheme/service/WidgetPreviewExporter.kt) publish provider previews using the real widget renderers. Android 15+ supports generated widget picker previews for the registered providers. Preview sample data is intentionally used where showing a user's private photo or real notification would be inappropriate.

---

## Custom Widget Studio

Open **Widgets → Create a custom widget**. The visual editor is implemented in [`CustomWidgetStudioScreen.kt`](app/src/main/java/com/mtheme/ui/settings/CustomWidgetStudioScreen.kt), stores its design model in [`CustomWidgetStudio.kt`](app/src/main/java/com/mtheme/service/CustomWidgetStudio.kt), and renders the same component tree through [`CustomWidgetLayoutRenderer.kt`](app/src/main/java/com/mtheme/service/CustomWidgetLayoutRenderer.kt) into a real `RemoteViews` widget.

### Components

- Vertical and horizontal containers / boxes.
- Card and pill-shaped boxes.
- Fixed text and bound live-data text.
- Images, including selected app icon or media artwork where available.
- Buttons for supported media actions or opening the selected app.
- Spacers and dividers.

### Canvas editing

- Tap a palette item to add it to the currently selected container or root.
- Long-press and drag a palette item onto the canvas or into a nested box.
- Long-press an existing component to move it to another container or back to the root.
- Select a component to adjust its text/data binding, size, colour, background, direction, padding, corner radius or image size.
- Move components up/down or delete them when needed.

The component tree is bounded at 48 components and four nested levels. This limits excessive imported layouts and protects the `RemoteViews` representation.

### Data sources

- Active Android media session: title, artist, album/artwork and playback state.
- Selected app notifications: latest notification title/text, when Notification access is enabled and the app has been selected as a source.
- Selected app name/icon and its launcher action.
- User-entered custom text.

MTheme cannot read another app's private database or arbitrarily reproduce that app's private widget. The Studio can use data the app exposes through supported Android surfaces, such as a media session, notification or launcher activity.

### Save and export format

Designs are stored locally in the `mtheme_custom_widget_studio` preferences group. JSON exports use the `mtheme-custom-widget` format with schema version 2 and a nested `elements` tree. Version 1 designs remain importable and are migrated to a starter tree. Exported designs contain layout/configuration, not live notification text, track metadata or account tokens.

Relevant source: [`CustomWidgetStudio.kt`](app/src/main/java/com/mtheme/service/CustomWidgetStudio.kt), [`CustomWidgetConfigureActivity.kt`](app/src/main/java/com/mtheme/service/CustomWidgetConfigureActivity.kt), [`CustomWidgetProvider.kt`](app/src/main/java/com/mtheme/service/CustomWidgetStudio.kt), [`CustomWidgetLayoutRenderer.kt`](app/src/main/java/com/mtheme/service/CustomWidgetLayoutRenderer.kt).

---

## Sports and live match data

Live Sports is optional. The user enables it and selects supported sport/competition/team/match preferences in [`LiveSportsScreen.kt`](app/src/main/java/com/mtheme/ui/settings/LiveSportsScreen.kt). The supported catalogue and provider routing are in [`SportsCatalog.kt`](app/src/main/java/com/mtheme/sports/SportsCatalog.kt).

### Data flow

1. The main app configures and binds to [`SportsNetworkService.kt`](app/src/main/java/com/mtheme/service/SportsNetworkService.kt) through [`SportsNetworkBridge.kt`](app/src/main/java/com/mtheme/service/SportsNetworkBridge.kt).
2. `SportsNetworkService` runs in the isolated `:sports_network` process.
3. The worker retrieves ESPN scoreboard/summary/team data and TheSportsDB competition/fixture/timeline data, according to the catalogue entry.
4. The service caches results and sends structured local messages back to the main app.
5. The Sports widget reads the local cached feed through [`SportsWidgetListService.kt`](app/src/main/java/com/mtheme/service/SportsWidgetListService.kt); the widget renderer itself does not make network requests.
6. Tapping a fixture uses [`SportsWidgetMatchReceiver.kt`](app/src/main/java/com/mtheme/service/SportsWidgetMatchReceiver.kt) to select the tapped match for the Island.

### Match event handling

Scoreboard data and event timelines are parsed and merged separately from presentation. [`SportsMatchEventParser.kt`](app/src/main/java/com/mtheme/service/SportsMatchEventParser.kt), [`MatchEventMerger.kt`](app/src/main/java/com/mtheme/domain/MatchEventMerger.kt), [`MatchTimeline.kt`](app/src/main/java/com/mtheme/domain/MatchTimeline.kt) and [`SoccerEventMinuteFormatter.kt`](app/src/main/java/com/mtheme/domain/SoccerEventMinuteFormatter.kt) are the key files for event normalisation, identity/deduplication and match-minute rendering.

Team crest retrieval is handled by [`SportsCrests.kt`](app/src/main/java/com/mtheme/sports/SportsCrests.kt). Downloads are HTTPS-only, host-allowlisted and size-limited; they are cached locally. A missing crest must not prevent a match from rendering with text/team-colour fallback.

Polling intervals vary with live state and kickoff proximity to balance freshness and provider load. Before adjusting them, inspect the scheduling and cache rules in `SportsNetworkService.kt`; a faster schedule changes battery/network cost and may hit provider rate limits.

The network service does not need GPS, calendar access, photo access or notification content. Sports requests include the selected sport/league/team/match identifiers and standard network connection metadata. MTheme does not require a user account for this feature.

---

## Weather

Weather is configured for a city the user enters. The initial city is resolved using Open-Meteo geocoding; forecast and air-quality details are fetched by [`WeatherNetworkJobService.kt`](app/src/main/java/com/mtheme/service/WeatherNetworkJobService.kt) inside the same `:sports_network` process. The result is published locally by [`WeatherDataReceiver.kt`](app/src/main/java/com/mtheme/service/WeatherDataReceiver.kt) and stored in the weather preference/cache group.

The Weather widget is [`WeatherWidgetProvider.kt`](app/src/main/java/com/mtheme/service/WeatherWidgetProvider.kt). Tapping it opens [`WeatherDetailsActivity.kt`](app/src/main/java/com/mtheme/ui/settings/WeatherDetailsActivity.kt). The Clock + Weather widget shares the selected-city weather data but keeps the clock and weather tap regions separate. Weather configuration is in [`ExtraWidgetScreens.kt`](app/src/main/java/com/mtheme/ui/settings/ExtraWidgetScreens.kt) and [`WeatherConfigActivity.kt`](app/src/main/java/com/mtheme/service/WeatherConfigActivity.kt).

### Cache and offline behaviour

- The weather worker checks its last successful refresh and avoids unnecessary network requests while the cached forecast is considered fresh.
- If a refresh fails for the same selected location, the last good forecast can remain visible offline.
- When the user selects a different city or coordinate pair, stale forecast fields are cleared before the new location is rendered.
- The cache policy is isolated in [`WeatherCachePolicy.kt`](app/src/main/java/com/mtheme/service/WeatherCachePolicy.kt) and covered by [`WeatherCachePolicyTest.kt`](app/src/test/java/com/mtheme/service/WeatherCachePolicyTest.kt).

Weather uses the location explicitly selected by the user; the manifest does not request device GPS/location permission for the Weather feature. The remote weather provider receives the city/geocoding query or selected coordinates as part of the forecast request.

---

## Themes, appearance and system colours

MTheme has separate but related appearance systems. Keep them distinct when changing the code:

### Unified Themes

[`ThemesBackupScreen.kt`](app/src/main/java/com/mtheme/ui/settings/ThemesBackupScreen.kt) exposes built-in coordinated presets, the custom theme editor and Wallpaper Theme. [`UnifiedThemePresets.kt`](app/src/main/java/com/mtheme/ui/settings/UnifiedThemePresets.kt) applies a coordinated theme to the existing Island/Dock/widget appearance settings.

### Custom theme

[`CustomThemeScreen.kt`](app/src/main/java/com/mtheme/ui/settings/CustomThemeScreen.kt) lets the user choose a background/glass tint, text colour, accent and material. The values are applied through the same theme manager used by built-in presets and retained locally for reopening the editor.

### Wallpaper Theme

Wallpaper Theme derives a palette from Android wallpaper colours and, for the Dock image, the already-loaded local wallpaper bitmap. While automatic Wallpaper Theme is enabled, wallpaper-colour changes can update the coordinated Island, Dock and compatible widget appearance through the existing shared theme path. Choosing a manual preset or Custom theme disables automatic wallpaper updates. The palette is stored separately from the custom theme.

Implementation: [`UnifiedThemePresets.kt`](app/src/main/java/com/mtheme/ui/settings/UnifiedThemePresets.kt), [`DockWallpaperService.kt`](app/src/main/java/com/mtheme/service/DockWallpaperService.kt), [`IslandService.kt`](app/src/main/java/com/mtheme/service/IslandService.kt), [`MainActivity.kt`](app/src/main/java/com/mtheme/ui/settings/MainActivity.kt).

### Android system colours / Material You

This is a different option from Wallpaper Theme. **Use system colours** reads Android's dynamic Material You palette for MTheme's own Compose screens. It does not alter the separately configured Island, Dock or widget styles. Implementation is described in [App UI and navigation](#app-ui-and-navigation).

### Shared widget material controls

Widget appearance is centralised in [`WidgetAppearance.kt`](app/src/main/java/com/mtheme/service/WidgetAppearance.kt). Shared preview components are in [`ThemeLivePreview.kt`](app/src/main/java/com/mtheme/ui/settings/ThemeLivePreview.kt). Individual providers can still have specialised appearance options or rendering constraints, so inspect the provider before changing a shared material rule.

---

## Languages

MTheme provides:

- System default / follow the phone.
- English (`en`).
- Polish (`pl`).
- French (`fr`).
- German (`de`).
- Spanish (`es`).

The locale list is declared in [`locales_config.xml`](app/src/main/res/xml/locales_config.xml). Language selection is in [`LanguagesScreen.kt`](app/src/main/java/com/mtheme/ui/settings/LanguagesScreen.kt), and `appText()` resolves app UI text through [`AppLanguage.kt`](app/src/main/java/com/mtheme/ui/settings/AppLanguage.kt). Base Android string resources are in [`values/strings.xml`](app/src/main/res/values/strings.xml); translated resource folders are `values-pl`, `values-fr`, `values-de` and `values-es`.

### Adding a language

1. Create `app/src/main/res/values-<tag>/strings.xml`, using the full set of current base string keys.
2. Add the BCP-47 language tag to `app/src/main/res/xml/locales_config.xml`.
3. Add the language option to [`LanguagesScreen.kt`](app/src/main/java/com/mtheme/ui/settings/LanguagesScreen.kt).
4. Translate normal Android string resources.
5. For `appText(english, polish)` strings, add the hashed resource `app_text_<unsigned-hex-of-English-String.hashCode()>` for the exact English source phrase. French, German and Spanish resolve those generated keys through Android resources; Polish uses the explicit Polish argument.
6. Preserve string formatting placeholders such as `%1$d`, `%s` and escaped apostrophes. The resource validator checks locale key coverage and format-placeholder parity.
7. Keep dynamically resolved `app_text_*` resources included in [`keep.xml`](app/src/main/res/raw/keep.xml), because release builds shrink resources.

Fallback to English prevents a missing translated key from crashing the UI, but it should not be used as a substitute for completing a locale.

---

## Backup, restore and device migration

MTheme's backup is a user-triggered local ZIP file. Its manager is [`SettingsBackupManager.kt`](app/src/main/java/com/mtheme/data/SettingsBackupManager.kt); the UI actions are in [`MainActivity.kt`](app/src/main/java/com/mtheme/ui/settings/MainActivity.kt) and [`SettingsHubScreen.kt`](app/src/main/java/com/mtheme/ui/settings/SettingsHubScreen.kt).

The current ZIP format is version 2 and contains `backup.json` plus an optional `dock_wallpaper.bin`. Version 1 plain-JSON backups remain importable.

### What the backup includes

- Portable Island appearance and behaviour preferences.
- Dock appearance settings and selected Dock wallpaper image.
- Unified/custom/wallpaper theme settings.
- Widget appearance and size/style preferences included in the backup allowlist.
- Custom Widget Studio designs.
- Fold animation preference/style where portable.
- The language selection.
- Placed-widget counts used to offer launcher re-placement after a restore.

### What it deliberately does not include

- Runtime caches or live match/weather data.
- Permission grants or enabled Android special-access services.
- Connected-device history or active Bluetooth state.
- Photo widget image contents/URIs as a portable photo library.
- Device-specific Island/Dock geometry and Pixel Fold cover/inner X calibration.
- Launcher-owned widget IDs and bindings.
- Account credentials or provider tokens.

After restoring, Android still requires the user to approve widget pinning and grant any needed permissions. The destination device keeps its own phone-specific layout preset rather than inheriting another phone's dimensions.

### Package identity change

MTheme's current Android application ID is `com.mtheme`. This differs from the earlier `com.example.floatingisland` identity, so Android treats the new package as a separate app. Follow [`PACKAGE_MIGRATION.md`](PACKAGE_MIGRATION.md) before uninstalling any older installation. Export supported settings from the old build, install `com.mtheme`, import the backup, re-grant package-scoped special access and add the new package's widgets again.

---

## Permissions and privacy

MTheme uses Android permissions and special access for specific user-facing functions. A manifest entry does not mean the user has granted the access; Android's settings pages and runtime permission prompts remain authoritative.

### Manifest permissions

| Permission | Why it is present | Feature |
|---|---|---|
| `SYSTEM_ALERT_WINDOW` | Draw the Island overlay above other apps | Dynamic Island |
| `FOREGROUND_SERVICE` | Run the visible Island foreground service | Dynamic Island lifecycle |
| `FOREGROUND_SERVICE_SPECIAL_USE` | Declare the overlay's special-use foreground-service type | Dynamic Island lifecycle |
| `POST_NOTIFICATIONS` | Show the foreground-service notification on Android 13+ | Service transparency / Android requirement |
| `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | Allow the user to request battery-optimisation exemption | Optional Island reliability setup |
| `RECEIVE_BOOT_COMPLETED` | Receive reboot broadcasts for supported startup/refresh restoration | Boot recovery |
| `VIBRATE` | Provide haptic feedback | Island interaction |
| `BLUETOOTH_CONNECT` | Read Bluetooth connection/device information | Connected Devices and supported device indicators |
| `READ_CALENDAR` | Read events from the Android Calendar provider | Agenda widget |
| `ACTIVITY_RECOGNITION` | Access supported step/activity recognition data | Activity widgets |
| `INTERNET` | Network permission, denied to the ordinary app process and allowed only to `:sports_network` by the manifest process policy | Opt-in Sports and selected-city Weather |
| `ACCESS_NETWORK_STATE` | Check network availability for scheduled network work and VPN transport state | Sports/Weather scheduling and VPN indicator |
| `PACKAGE_USAGE_STATS` | Read usage events when the user grants Usage Access in Settings | Dock foreground/home detection and relevant Island visibility fallback |

### Special access configured by the user

- **Display over other apps:** required for the Island overlay.
- **Notification access:** required for notification content/actions and active media sessions.
- **Accessibility service:** supports the Island's SystemUI notification-window ordering cases and Dock/launcher state detection. The implementation reads foreground window package/class information and inspects the selected default launcher's own edit-toolbar controls. It does not traverse arbitrary other apps' view hierarchies.
- **Usage Access:** used as a fallback for foreground/home detection when the accessibility signal is unavailable or insufficient.
- **Battery optimisation exemption:** optional user-controlled setting; Android/OEM power policy can still affect service lifetime.

### Network isolation

The manifest declares an explicit process policy in [`AndroidManifest.xml`](app/src/main/AndroidManifest.xml): the ordinary MTheme process is denied `INTERNET`, while the dedicated `:sports_network` process is allowed it. These network-enabled components live in that worker process:

- [`SportsNetworkService.kt`](app/src/main/java/com/mtheme/service/SportsNetworkService.kt) — opt-in scoreboards, schedules, team/event details and related sports assets.
- [`WeatherNetworkJobService.kt`](app/src/main/java/com/mtheme/service/WeatherNetworkJobService.kt) — user-selected-city geocoding, forecast and air-quality requests.

The ordinary settings UI, Island, Dock, notification listener and local widget rendering do not use that worker's Internet capability. The Sports service uses ESPN and TheSportsDB endpoints according to the selected catalogue provider. Weather uses Open-Meteo endpoints. Team crest downloads are HTTPS-only, host-allowlisted and size-limited in [`SportsCrests.kt`](app/src/main/java/com/mtheme/sports/SportsCrests.kt).

### Local processing and data handling

- Notification content and media-session metadata are received by Android's notification-listener binding and processed locally for display. Custom Widget notification sources are cached locally only for packages selected by the user's saved widget definitions.
- Bluetooth devices, battery values, calendar events, steps, memory and storage are read from Android's local APIs when the related feature is used and access is granted.
- Photo widget images are selected by the user through Android's Photo Picker and stored as local URI references with granted access.
- Theme settings, widget design definitions and device geometry are saved locally.
- The source contains no analytics or telemetry SDK dependency. No general-purpose app tracking service is configured.

**Network caveat:** Live Sports and Weather are online features. When enabled/configured, the selected competition/team/match identifiers or selected city/coordinates are sent to their named public data providers, which also receive normal network connection metadata. This is not a claim that all MTheme data remains on-device; those two opt-in/configured data features require remote requests.

---

## Android component registry

The manifest is authoritative: [`AndroidManifest.xml`](app/src/main/AndroidManifest.xml). This section maps the primary declared components to their responsibilities.

### Activities

| Component | Purpose |
|---|---|
| [`MainActivity`](app/src/main/java/com/mtheme/ui/settings/MainActivity.kt) | Main MTheme app, Compose navigation, settings, permission flows and backup/restore. |
| [`SportsFixturesActivity`](app/src/main/java/com/mtheme/ui/sports/SportsFixturesActivity.kt) | Full fixture list opened from the Sports widget. |
| [`DeviceDetailsActivity`](app/src/main/java/com/mtheme/ui/settings/DeviceDetailsActivity.kt) | Local detail page for a remembered connected accessory. |
| [`WeatherDetailsActivity`](app/src/main/java/com/mtheme/ui/settings/WeatherDetailsActivity.kt) | Detailed current and forecast weather view. |
| [`SystemDetailsActivity`](app/src/main/java/com/mtheme/ui/settings/SystemDetailsActivity.kt) | Local device battery, memory, storage and system detail view. |
| [`ReplyActivity`](app/src/main/java/com/mtheme/ui/reply/ReplyActivity.kt) | Text-entry UI for supported inline notification replies. |
| [`WeatherConfigActivity`](app/src/main/java/com/mtheme/service/WeatherConfigActivity.kt) | Asks for a city when the Weather widget is first added/configured. |
| [`CustomWidgetConfigureActivity`](app/src/main/java/com/mtheme/service/CustomWidgetConfigureActivity.kt) | Widget-host configuration handoff for a new Custom Widget instance. |
| [`AgendaOpenActivity`](app/src/main/java/com/mtheme/service/AgendaOpenActivity.kt) | Small transparent activity that forwards a tap to the selected Calendar event. |
| `AlarmClockLaunchActivity` | OEM-compatible route to the device's Clock/alarm app; declared in the manifest and implemented in `service/TimeWidgetProvider.kt`. |

### Services

| Component | Purpose |
|---|---|
| [`IslandService`](app/src/main/java/com/mtheme/service/IslandService.kt) | Foreground overlay service for the Dynamic Island. |
| [`IslandNotificationListener`](app/src/main/java/com/mtheme/service/IslandNotificationListener.kt) | Receives notification events and reads available media-session state. |
| [`IslandAccessibilityService`](app/src/main/java/com/mtheme/service/IslandAccessibilityService.kt) | Supported SystemUI notification-window and launcher-state signals. |
| [`DockWallpaperService`](app/src/main/java/com/mtheme/service/DockWallpaperService.kt) | Live wallpaper that renders the Dock surface. |
| [`SportsNetworkService`](app/src/main/java/com/mtheme/service/SportsNetworkService.kt) | Isolated network process for sports data. |
| [`WeatherNetworkJobService`](app/src/main/java/com/mtheme/service/WeatherNetworkJobService.kt) | Scheduled selected-city weather work in the isolated network process. |
| [`SportsWidgetListService`](app/src/main/java/com/mtheme/service/SportsWidgetListService.kt) | Supplies locally cached scrollable match rows to the Sports widget. |
| [`AgendaWidgetListService`](app/src/main/java/com/mtheme/service/AgendaWidgetListService.kt) | Supplies the Agenda widget's calendar event rows. |
| [`AgendaCalendarJobService`](app/src/main/java/com/mtheme/service/AgendaCalendarJobService.kt) | Refreshes Agenda data when the Calendar provider changes. |

### Receivers

| Component | Purpose |
|---|---|
| [`BootReceiver`](app/src/main/java/com/mtheme/service/BootReceiver.kt) | Handles supported boot/package replacement restoration work. |
| [`WeatherDataReceiver`](app/src/main/java/com/mtheme/service/WeatherDataReceiver.kt) | Receives weather results from the network worker and updates local state/widgets. |
| [`SportsWidgetMatchReceiver`](app/src/main/java/com/mtheme/service/SportsWidgetMatchReceiver.kt) | Selects the exact match row tapped in the Sports widget. |
| [`DevicesWidgetRefreshReceiver`](app/src/main/java/com/mtheme/service/DevicesWidgetRefreshReceiver.kt) | Handles supported device-widget refresh events. |
| [`FitnessWidgetRefreshReceiver`](app/src/main/java/com/mtheme/service/FitnessWidgetRefreshReceiver.kt) | Handles activity widget refresh events. |
| [`CustomWidgetActionReceiver`](app/src/main/java/com/mtheme/service/CustomWidgetStudio.kt) | Handles supported custom-widget actions. |

The 15 AppWidget provider receivers registered in the same manifest are the providers listed in [Home-screen widgets](#home-screen-widgets). A `FileProvider` supplies controlled URIs for Photo widget content; it is non-exported and grants URI access explicitly.

---

## Data storage and persistence

MTheme uses local Android storage. The exact owner varies by feature:

- **DataStore:** app-wide Island/Dock settings through [`SettingsRepository.kt`](app/src/main/java/com/mtheme/data/SettingsRepository.kt) and the settings model/defaults in [`IslandSettings.kt`](app/src/main/java/com/mtheme/data/IslandSettings.kt).
- **SharedPreferences:** widget-specific appearance, device/feature preferences, selected language, local cache snapshots, theme editor state and Custom Widget Studio definitions.
- **App cache directory:** downloaded sports crests and other disposable cached assets.
- **Photo Picker URI grants:** references to user-selected Photo widget images.
- **Android system providers:** calendar events, notification events/media sessions, Bluetooth connections, sensors and battery/system values; MTheme reads these through the relevant Android APIs when permitted.

### Important preference/compatibility rule

Preference keys, backup allowlists, widget instance IDs, provider class names, intent actions and cache JSON structures are compatibility contracts. Before renaming/removing one, search all reads/writes and add a migration if existing installations need to preserve the value.

### Backup details

The complete portable backup allowlist and its type validation are in [`SettingsBackupManager.kt`](app/src/main/java/com/mtheme/data/SettingsBackupManager.kt). Do not add runtime caches, device identifiers, notification text, current match data, permission grants or phone-specific geometry to the backup unless there is a specific reviewed reason.

---

## Build, test and CI

### Static validator

Run this from the project root:

```bash
python3 tools/validate_project.py
```

The validator parses Android XML, checks locale keys and formatting placeholders, verifies the fifteen provider registrations and picker-preview publishing paths, checks the `com.mtheme` namespace/application ID, checks SDK and release configuration, verifies Gradle checksum/bootstrap declarations, and checks that the expected tests and CI workflow are present. It does **not** compile Kotlin or build an APK.

### Unit test suite

Five JUnit test files currently cover:

| Test file | Coverage |
|---|---|
| [`FotMobParserTest.kt`](app/src/test/java/com/mtheme/service/FotMobParserTest.kt) | FotMob notification parsing and match-state text/clock normalisation. |
| [`FoldAnimationMathTest.kt`](app/src/test/java/com/mtheme/service/FoldAnimationMathTest.kt) | Hinge-angle math, posture thresholds, model detection, Pixel Fold defaults and fold visual maths. |
| [`LiveActivityOrderingTest.kt`](app/src/test/java/com/mtheme/domain/LiveActivityOrderingTest.kt) | Priority, stable ordering, multi-activity cycling and navigation pinning. |
| [`WeatherCachePolicyTest.kt`](app/src/test/java/com/mtheme/service/WeatherCachePolicyTest.kt) | Clearing stale forecasts on city/coordinate change and retaining a same-location cache during offline failure. |
| [`WidgetRefreshPolicyTest.kt`](app/src/test/java/com/mtheme/service/WidgetRefreshPolicyTest.kt) | Bounded retry policy for a failed widget refresh. |

Run with:

```bash
./gradlew :app:testDebugUnitTest
```

### Continuous integration

The GitHub Actions workflow is [`android-ci.yml`](.github/workflows/android-ci.yml). It checks out the source, configures Java and Android SDK, installs the pinned Gradle distribution, runs the static validator, generates/checks the Wrapper, then executes:

```text
:app:assembleDebug
:app:testDebugUnitTest
:app:assembleRelease
```

It uploads unit-test reports and the generated Wrapper files as CI artifacts. CI network access is for build dependencies and CI actions; it does not change the app's runtime process permission policy.

### Release checklist

1. Run `python3 tools/validate_project.py`.
2. Run `:app:assembleDebug` and `:app:testDebugUnitTest`.
3. Run the minified `:app:assembleRelease` build and inspect R8/resource-shrinking output.
4. Install the release APK on a Pixel-class device and a REDMAGIC/OEM device if both are in scope.
5. Recheck Android special access after package/application ID changes.
6. Exercise every changed screen/control, relevant widget placement, Island notifications/replies, Dock visibility, Sports/Weather, and fold/unfold if applicable.
7. Confirm no unintended permission, network, manifest, provider, preference-key or backup-schema changes.
8. Record APK version/hash and the device/Android/launcher details used for testing.

A successful XML/static validation is not the same as a successful Gradle build. A successful build is not the same as a physical-device test.

---

## Code map

Use this table as a starting point when changing a feature.

| Task | Start here | Also inspect |
|---|---|---|
| Main app navigation | [`MainActivity.kt`](app/src/main/java/com/mtheme/ui/settings/MainActivity.kt) | [`HomeScreen.kt`](app/src/main/java/com/mtheme/ui/settings/HomeScreen.kt), [`SettingsHubScreen.kt`](app/src/main/java/com/mtheme/ui/settings/SettingsHubScreen.kt) |
| App UI look/components | [`SettingsDesign.kt`](app/src/main/java/com/mtheme/ui/settings/SettingsDesign.kt) | individual `ui/settings/*Screen.kt` files |
| App Material You colours | [`SettingsScreen.kt`](app/src/main/java/com/mtheme/ui/settings/SettingsScreen.kt) | [`SettingsDesign.kt`](app/src/main/java/com/mtheme/ui/settings/SettingsDesign.kt), [`MainActivity.kt`](app/src/main/java/com/mtheme/ui/settings/MainActivity.kt) |
| Island settings/data model | [`IslandSettings.kt`](app/src/main/java/com/mtheme/data/IslandSettings.kt) | [`SettingsRepository.kt`](app/src/main/java/com/mtheme/data/SettingsRepository.kt) |
| Island window lifecycle | [`IslandService.kt`](app/src/main/java/com/mtheme/service/IslandService.kt) | [`OverlayLifecycleOwner.kt`](app/src/main/java/com/mtheme/service/OverlayLifecycleOwner.kt), [`ServiceController.kt`](app/src/main/java/com/mtheme/service/ServiceController.kt) |
| Island rendering | [`IslandOverlay.kt`](app/src/main/java/com/mtheme/ui/island/IslandOverlay.kt) | [`AppStyles.kt`](app/src/main/java/com/mtheme/ui/island/AppStyles.kt), [`GlassEffect.kt`](app/src/main/java/com/mtheme/ui/island/GlassEffect.kt) |
| Notification parsing | [`IslandNotificationListener.kt`](app/src/main/java/com/mtheme/service/IslandNotificationListener.kt) | [`IslandStateHolder.kt`](app/src/main/java/com/mtheme/domain/IslandStateHolder.kt), [`FotMobParser.kt`](app/src/main/java/com/mtheme/service/FotMobParser.kt) |
| Activity ordering | [`LiveActivityOrdering.kt`](app/src/main/java/com/mtheme/domain/LiveActivityOrdering.kt) | [`LiveActivityOrderingTest.kt`](app/src/test/java/com/mtheme/domain/LiveActivityOrderingTest.kt) |
| Fold posture/animation | [`FoldAnimationController.kt`](app/src/main/java/com/mtheme/service/FoldAnimationController.kt) | [`FoldAnimationMath.kt`](app/src/main/java/com/mtheme/service/FoldAnimationMath.kt), [`FoldAnimationMathTest.kt`](app/src/test/java/com/mtheme/service/FoldAnimationMathTest.kt) |
| Dock rendering | [`DockWallpaperService.kt`](app/src/main/java/com/mtheme/service/DockWallpaperService.kt) | [`DockPresets.kt`](app/src/main/java/com/mtheme/data/DockPresets.kt), [`DockDiagnostics.kt`](app/src/main/java/com/mtheme/service/DockDiagnostics.kt) |
| Widget registry | [`AndroidManifest.xml`](app/src/main/AndroidManifest.xml) | [`WidgetRefreshManager.kt`](app/src/main/java/com/mtheme/service/WidgetRefreshManager.kt), [`WidgetPreviews.kt`](app/src/main/java/com/mtheme/service/WidgetPreviews.kt) |
| Widget shared appearance | [`WidgetAppearance.kt`](app/src/main/java/com/mtheme/service/WidgetAppearance.kt) | [`ThemeLivePreview.kt`](app/src/main/java/com/mtheme/ui/settings/ThemeLivePreview.kt), individual widget providers |
| Custom Widget Studio | [`CustomWidgetStudioScreen.kt`](app/src/main/java/com/mtheme/ui/settings/CustomWidgetStudioScreen.kt) | [`CustomWidgetStudio.kt`](app/src/main/java/com/mtheme/service/CustomWidgetStudio.kt), [`CustomWidgetLayoutRenderer.kt`](app/src/main/java/com/mtheme/service/CustomWidgetLayoutRenderer.kt) |
| Live Sports configuration | [`LiveSportsScreen.kt`](app/src/main/java/com/mtheme/ui/settings/LiveSportsScreen.kt) | [`SportsCatalog.kt`](app/src/main/java/com/mtheme/sports/SportsCatalog.kt), [`SportsNetworkBridge.kt`](app/src/main/java/com/mtheme/service/SportsNetworkBridge.kt) |
| Sports network/parser | [`SportsNetworkService.kt`](app/src/main/java/com/mtheme/service/SportsNetworkService.kt) | [`SportsMatchEventParser.kt`](app/src/main/java/com/mtheme/service/SportsMatchEventParser.kt), [`MatchEventMerger.kt`](app/src/main/java/com/mtheme/domain/MatchEventMerger.kt) |
| Weather network/cache | [`WeatherNetworkJobService.kt`](app/src/main/java/com/mtheme/service/WeatherNetworkJobService.kt) | [`WeatherCachePolicy.kt`](app/src/main/java/com/mtheme/service/WeatherCachePolicy.kt), [`WeatherDataReceiver.kt`](app/src/main/java/com/mtheme/service/WeatherDataReceiver.kt) |
| Weather detail UI | [`WeatherDetailsActivity.kt`](app/src/main/java/com/mtheme/ui/settings/WeatherDetailsActivity.kt) | [`WeatherDetailsData.kt`](app/src/main/java/com/mtheme/service/WeatherDetailsData.kt) |
| Settings backup/import | [`SettingsBackupManager.kt`](app/src/main/java/com/mtheme/data/SettingsBackupManager.kt) | [`ThemesBackupScreen.kt`](app/src/main/java/com/mtheme/ui/settings/ThemesBackupScreen.kt), [`PACKAGE_MIGRATION.md`](PACKAGE_MIGRATION.md) |
| Language selection | [`LanguagesScreen.kt`](app/src/main/java/com/mtheme/ui/settings/LanguagesScreen.kt) | [`AppLanguage.kt`](app/src/main/java/com/mtheme/ui/settings/AppLanguage.kt), [`locales_config.xml`](app/src/main/res/xml/locales_config.xml) |
| Local logging | [`MThemeLog.kt`](app/src/main/java/com/mtheme/util/MThemeLog.kt) | [`PrivacyMonitor.kt`](app/src/main/java/com/mtheme/service/PrivacyMonitor.kt) |

---

## Troubleshooting

### Dynamic Island is not visible

1. Confirm **Display over other apps** access is granted to MTheme.
2. Confirm MTheme's Island service is enabled and its foreground-service notification is allowed where required.
3. Confirm notification access if the missing item is a notification, call or media activity.
4. Check whether the app is hidden by the configured idle/full-screen/landscape rules.
5. Review the device manufacturer's battery/background controls if Android has stopped the service.

### Notifications or inline replies do not appear

- Notification access must be enabled in Android Settings.
- The source app must publish the notification/action through Android.
- Inline replies require a source notification with a `RemoteInput` action. MTheme cannot create an unsupported reply action.
- Some notification formatting and OEM heads-up ordering are vendor-specific.

### Media controls or Spotify widget are empty

- Start playback in the media app and confirm it exposes an active Android media session.
- Enable notification access for MTheme.
- Some apps do not publish all track fields or transport actions; MTheme displays only what Android exposes.

### Dock does not appear on Home

- Confirm the MTheme Dock wallpaper has been selected as the Home screen wallpaper.
- Confirm the Dock visibility switch and layout values.
- If Usage Access or the accessibility signal is used on the device, verify the related special access remains enabled.
- Test outside launcher edit/widget-picker mode; the Dock intentionally hides in supported editing states.

### Widget is blank or not updating

- Confirm the widget instance still exists in the launcher's widget list.
- Open MTheme and allow its coalesced widget refresh to run.
- Check whether its required access (Calendar, Activity Recognition, Bluetooth, Notification access or selected media app) is available.
- Remove and re-add the widget only if the launcher/provider instance itself is stuck; this is a launcher-owned action.

### Sports or Weather is stale

- Check connectivity and the feature's own enable/configuration state.
- Live Sports must be enabled; Weather needs a selected city.
- The worker uses cache/back-off to limit requests, so it may not request remote data on every widget redraw.
- Provider outages or changed response formats can temporarily prevent refresh. Check `SportsNetworkService` / `WeatherNetworkJobService` logs.

### Agenda or Activity widget has no data

- Agenda needs `READ_CALENDAR` and visible calendar events in the Android Calendar provider.
- Activity widgets need `ACTIVITY_RECOGNITION` and a supported source/sensor on that device.
- A granted permission does not guarantee the hardware or data provider publishes readings.

### Folded/unfolded Island position is wrong

- Set the Pixel device form to Automatic or Fold rather than Slab.
- Check hinge sensor availability and current posture state.
- Verify the saved cover/inner X values and shared width/height/Y settings.
- Remember the physical inner/cover display handoff is controlled by Android/OEM firmware; MTheme applies its overlay geometry after posture detection.

### New `com.mtheme` package installed as a separate app

Follow [`PACKAGE_MIGRATION.md`](PACKAGE_MIGRATION.md). The old package's private data, special-access grants and home-screen widget instances do not transfer automatically.

---

## Platform boundaries and known limitations

These are intentional Android/platform boundaries rather than missing MTheme UI controls:

- **Launcher ownership:** the stock launcher controls home pages, app drawer, app icons, widget placement and its native dock.
- **Dock surface:** MTheme draws into a wallpaper canvas behind launcher content. It cannot embed arbitrary AppWidget views inside the launcher's private Dock area.
- **Inline reply:** MTheme can use only the `RemoteInput` actions the notification's source app provides.
- **Call controls:** phone and call state remain owned by Android Telecom and the dialer app.
- **Fold display handoff:** Android/OEM firmware controls the real physical display and posture transition; MTheme provides its local overlay response and visual treatment.
- **Hinge sensor:** Android defines the hinge sensor as on-change; the hardware may emit coarse samples or no sensor at all. Smoothing and display fallback improve behaviour but cannot make unavailable hardware signals appear.
- **Hotspot state:** some Android/OEM hotspot broadcasts are hidden or differ by firmware. Detection is best-effort.
- **Sports/FotMob data:** scoreboard and event completeness depends on public providers and on the content FotMob chooses to publish in its notifications.
- **Widget rendering:** home-screen widgets use Android `RemoteViews`, which has a smaller set of supported view operations than a full Compose screen.
- **System colours:** the Material You setting affects MTheme's app UI, not all independently themed overlay/widget surfaces.
- **Diagnostic Centre:** no separate full Diagnostic Centre screen is registered in this project snapshot.

---

## Safe-change checklist

Before modifying a feature:

1. Identify the owning UI, service/provider, model and Android manifest component.
2. Trace the data source and the actual `PendingIntent`/tap destination.
3. Search every read and write of any preference key, cache key, broadcast action or JSON field you plan to change.
4. Preserve provider class names and metadata links unless a deliberate migration is included.
5. Keep `INTERNET` restricted to `:sports_network`; do not move network requests into the main app process, Island, Dock or widget renderers.
6. Do not broaden accessibility inspection beyond its documented SystemUI/default-launcher scope without an explicit review.
7. Add or update a focused unit test for pure logic and a repeatable device test for Android lifecycle/UI behaviour.
8. Inspect the final diff. A UI-only change should not silently alter manifest, permission, process, provider, data model or network configuration.
9. Run the static validator, unit tests, debug build and minified release build.
10. Test on the relevant Pixel/REDMAGIC/OEM devices and record the actual Android version/launcher used.

Avoid speculative refactors to the Dock lifecycle, AppWidget rendering, fold detection or process-permission boundary. Change one subsystem at a time and preserve the current behaviour unless a specific regression or requirement justifies changing it.

---

## Project links

- [MTheme Android manifest](app/src/main/AndroidManifest.xml)
- [MTheme main app entry point](app/src/main/java/com/mtheme/ui/settings/MainActivity.kt)
- [MTheme application class](app/src/main/java/com/mtheme/MThemeApplication.kt)
- [MTheme source package](app/src/main/java/com/mtheme/)
- [MTheme Android resources](app/src/main/res/)
- [Unit tests](app/src/test/java/com/mtheme/)
- [Gradle CI workflow](.github/workflows/android-ci.yml)
- [Static project validator](tools/validate_project.py)
- [Package migration notes](PACKAGE_MIGRATION.md)

For external platform contracts, consult the official Android documentation: [App widgets](https://developer.android.com/develop/ui/views/appwidgets), [WallpaperService](https://developer.android.com/reference/android/service/wallpaper/WallpaperService), [NotificationListenerService](https://developer.android.com/reference/android/service/notification/NotificationListenerService), [AccessibilityService](https://developer.android.com/reference/android/accessibilityservice/AccessibilityService), [Media sessions](https://developer.android.com/media/legacy/media-sessions) and [dynamic colour](https://developer.android.com/develop/ui/views/theming/dynamic-colors).
