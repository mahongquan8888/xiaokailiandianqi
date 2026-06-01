# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build Commands

- Run all local unit tests: `./gradlew testFDroidDebugUnitTest`
- Build F-Droid release APK: `./gradlew assembleFDroidRelease`
- Build PlayStore release AAB: `./gradlew bundlePlayStoreRelease`
- Build obfuscated F-Droid (randomized app ID): `./gradlew -PrandomizeAppId="true" assembleFDroidRelease`
- PlayStore release with Crashlytics symbols: `./gradlew assemblePlayStoreRelease bundlePlayStoreRelease smartautoclicker:uploadCrashlyticsSymbolFilePlayStoreRelease`
- Dump service state via adb: `adb shell "dumpsys activity service com.buzbuz.smartautoclicker"`

CI requires JDK 21 (Zulu distribution) and the Android NDK (for the native OpenCV image detector).

## Project Architecture

Klick'r (formerly Smart AutoClicker) is an Android automation app with two distinct modes:

**Smart mode** uses image detection (OpenCV via JNI) to find conditions on screen, then executes actions.
**Dumb mode** is simple point-based clicking with optional randomization.

### Module Organization

```
build-logic/           Custom Gradle plugins (convention, obfuscation, source-download)
  convention/          Shared AGP config: android app/lib, Hilt, Room, flavors, protobuf, signing, etc.
  obfuscation/         Randomizes app ID + class names for F-Droid nightly obfuscated release

core/
  common/              Shared code across smart and dumb modes
    actions/           AndroidActionExecutor — executes gestures, notifications, text input
    android/           Android-specific utilities
    base/              Foundational types (Identifier, Dumpable, Completable), DI dispatchers, extensions, migrations
    bitmaps/           BitmapRepository — caches condition bitmaps for detection
    display/           DisplayConfigManager, DisplayRecorder (MediaProjection)
    overlays/          Overlay UI manager
    permissions/       Permission handling
    quality/           Quality metrics monitoring
    settings/          SettingsRepository (DataStore-based)
    ui/                Shared UI components

  dumb/                "Regular Mode" — simple click automation
    engine/            DumbEngine (coroutine-based action loop), DumbActionExecutor
    domain/            DumbScenario, DumbAction models + repository

  smart/
    database/          Room database (entities for scenarios, events, conditions, actions)
    debugging/         Live debugging and report generation for scenario runs
    detection/         ImageDetector interface + NativeDetector (OpenCV JNI wrapper)
    domain/            Core domain: Scenario, Event (ImageEvent/TriggerEvent), Action (Click, Swipe, Intent, etc.), Condition
    processing/        The detection pipeline:
      DetectorEngine           Bridges MediaProjection → native detector → ScenarioProcessor
      ScenarioProcessor        Main loop: checks TriggerEvents then ImageEvents per frame
      ConditionsVerifier       Evaluates conditions against screen bitmap via ImageDetector
      ActionExecutor           Executes event actions when conditions are met
      ScalingManager           Handles detection resolution scaling per quality setting

feature/
  backup/              Import/export scenarios as zip
  dumb-config/         UI for configuring dumb scenarios
  notifications/       Foreground service notification
  quick-settings-tile/ Quick Settings tile to start/stop scenarios
  revenue/             PlayStore-only: ads (AdMob), in-app billing, user messaging
  review/              In-app review prompt logic
  smart-config/        UI for configuring smart scenarios (events, conditions, actions)
  smart-debugging/     UI for viewing live debugging and scenario reports
  tutorial/            Interactive tutorial scenarios

smartautoclicker/      Main app module — Application, AccessibilityService, Activities, ViewModels
```

### Key Architectural Patterns

**Product flavors:** `fDroid` (FOSS) and `playStore` (includes ads, billing, Crashlytics). Build-logic convention plugin `FlavourConventionPlugin` applies these to every module. Use `project.isBuildForVariant(KlickrFlavour.PLAY_STORE, KlickrBuildType.RELEASE)` to conditionally apply PlayStore-only dependencies.

**Dependency injection:** Dagger Hilt. Each module has a `di/Hilt.kt` binding module. `SmartAutoClickerService` (an `AccessibilityService`) is `@AndroidEntryPoint` — it's the DI root for all runtime services since the service hosts the actual automation engine.

**Processing lifecycle:**
1. User starts a scenario → `SmartAutoClickerService.onServiceConnected()` creates `LocalService`
2. `LocalService.startSmartScenario()` → requests MediaProjection permission → `SmartProcessingRepositoryImpl.startScreenRecord()` → `startDetection()`
3. `DetectorEngine` creates a `NativeDetector`, sets up scaling, instantiates `ScenarioProcessor`
4. Main loop: `processScreenImages()` acquires screen bitmaps → `ScenarioProcessor.process()` checks events → executes actions
5. Stops via `stopDetection()` (returns to recording) or `stopScreenRecord()` (full cleanup)

**Event model:** `Scenario` → `Event` (ImageEvent or TriggerEvent) → `Condition` list → `Action` list. Events have a `conditionOperator` (AND/OR) for combining conditions. `ImageEvent` conditions are detected on screen; `TriggerEvent` conditions are met by counter values, timers, or broadcast receivers.

**Dumb mode:** `DumbEngine` runs a coroutine that sequentially executes `DumbAction` items with optional repeats, randomization, and timeout. Much simpler than smart mode — no image detection.

**Obfuscation system:** `build-logic/obfuscation/` contains a custom Gradle plugin that generates randomized app IDs, package names, and class names for the F-Droid release. Used to bypass apps that block Klick'r by package name. Nightly CI (`nightly-obfuscation.yml`) builds this and attaches to the `obfuscation-start` release tag.

### Domain Model Hierarchy

```
Scenario
  └── Event (sealed: ImageEvent | TriggerEvent)
        ├── conditions: List<Condition> (sealed: ImageCondition | TriggerCondition)
        │     └── each has a DetectionType and area/threshold (image) or counter/timer/broadcast (trigger)
        └── actions: List<Action> (sealed: Click, Swipe, Intent, Pause, Notification,
              SystemAction, SetText, ChangeCounter, ToggleEvent)
```

All domain objects implement `Identifiable`, `Completable` (validation), and most implement `Prioritizable`.
