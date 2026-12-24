# Project architecture

Living map based on the repository tree and upstream development documentation. Verify paths against the current branch before editing.

## Overview
Metrolist is a Kotlin Multiplatform music client for Android, desktop and iOS. Most UI uses Compose Multiplatform; shared Kotlin contains common application behavior, while native hosts provide platform APIs. The fork should preserve the YouTube Music backend and focus first on presentation.

## Repository map
| Path | Responsibility |
|---|---|
| `androidApp/` | Android host, Android UI/navigation, platform services, playback integration, widgets and resources |
| `shared/` | Shared Kotlin logic, Compose UI, ViewModels, API, database, settings and common resources |
| `desktopApp/` | Desktop/JVM host, desktop UI, navigation, playback state and packaging |
| `iosApp/` | Swift/Xcode host, lifecycle, widgets, intents, assets and native integrations |
| `listenTogetherProto/` | Listen Together protocol definitions |
| `metroproto` | Git submodule for shared protocol definitions |
| `opusDecoder/` | Native Opus decoder integration/submodule |
| `metro-wv2-helper/` | Windows WebView2 helper |
| `scripts/` | Build, generation, setup and maintenance scripts |
| `.github/` | CI workflows and reusable actions |
| `docs/` | Development documentation |
| `assets/` | Source assets and licenses |
| `fastlane/`, `packaging/`, `flatpak/`, `aur/` | Distribution and packaging |

## Gradle modules
- Root Gradle project: plugin/dependency coordination and shared build configuration.
- `shared`: common application logic/UI and platform source sets.
- `androidApp`: Android application module.
- `desktopApp`: desktop/JVM application module.

Read `settings.gradle.kts` and each module's `build.gradle.kts` before changing plugins, dependencies, targets or build behavior.

## Shared module
Common Kotlin code is under `shared/src/commonMain/kotlin/com/metrolist/shared/`. Main responsibilities:
- `ui/`: shared Compose screens, components, layouts and playback UI.
- `viewmodels/`: screen state, loading and user actions.
- `api/`: YouTube Music repository and request/response operations.
- `youtube/`: YouTube Music models, parsing and stream extraction.
- `db/`: Room database, entities, queries and migrations.
- `settings/`: settings access.
- `constants/`: shared constants and preference keys.
- `di/` and platform DI packages: dependency registrations.

Use existing expect/actual and dependency-injection patterns for platform APIs; common code must not directly depend on Android/iOS APIs.

## Android host
Package root: `androidApp/src/main/kotlin/com/metrolist/android/`.
- `ui/Navigation.kt`: navigation wiring.
- `ui/screens/`: Android screens/wrappers.
- `ui/theme/`: theme and dynamic/player color behavior.
- `viewmodels/`: Android wrappers/adapters around shared ViewModels.
- `playback/`: Android playback service/connection and media integration.
- `di/`: dependency injection.
- `src/main/res/`: Android XML/drawable resources.
- `src/test/` and `src/androidTest/`: tests.

A platform screen may wrap a shared ViewModel. Follow imports and DI registrations rather than assuming all platforms use the same class.

## Desktop host
Kotlin: `desktopApp/src/jvmMain/kotlin/com/metrolist/desktop/`. Resources: `desktopApp/src/desktopMain/resources/`.
- `ui/screens/`: desktop screens.
- `ui/components/`, `ui/layouts/`: reusable UI.
- `state/`: navigation, content and playback state.
- `playback/`: desktop playback integration.
- `di/`: desktop dependency injection.

## iOS host
Native Swift/Xcode host: `iosApp/`. Shared Compose entry point: `shared/src/iosMain/kotlin/com/metrolist/shared/MainViewController.kt`.
- `iosApp.swift`: app entry point.
- `Assets.xcassets/`: artwork/icon catalog.
- `MetrolistWidget/`: widgets and playback/control intents.
- `Recognition/`: recognition intents and shortcuts.
- `Casting/`: casting integration.
- `Configuration/`: plist, entitlements and build configuration.
- `iosApp.xcodeproj/`: Xcode project/schemes.

## Typical data and playback flow
1. A platform or shared screen receives interaction.
2. A ViewModel exposes state and coordinates actions.
3. Repositories/services perform API or local-data operations.
4. YouTube Music API operations handle requests/parsing; stream extraction resolves playable media.
5. Room persists local library/history and related state.
6. Shared playback controllers and platform connections integrate with native media APIs.
7. Observable state returns to the UI.

Do not bypass ViewModel/repository boundaries for a visual redesign. Do not create a second playback pipeline to redesign the player screen.

## Persistence
Room is used across platforms with platform-specific SQLite drivers and a shared migration chain. Exports are under `shared/schemas/`. Never edit historical released schema exports; add a new version and migration. Read upstream migration docs/tests before persistence changes.

## Resources and localization
Common Compose resources are under `shared/src/commonMain/composeResources/`, including localized `values*/strings.xml` and drawables. UI strings must be resource-backed. The base values catalog is English; locale-specific directories must contain only their language. Follow upstream `docs/strings.md` and `AGENTS.md`.

## Dependency injection
Bindings are split between shared and platform DI modules. Android bindings are in Android `di/`; desktop bindings in desktop `di/`; shared YouTube DI includes `youtube/di/SharedModule.kt`. Search for an existing binding before adding one.

## Build and verification
Read `docs/development.md`, `docs/checks.md` and `AGENTS.md`. Android debug build documented upstream: `./gradlew :androidApp:assembleStandardDebug`. Desktop tasks are documented in `docs/development.md`. iOS builds require macOS/Xcode.

## Fork strategy
Initial redesign scope: theme tokens, reusable UI components, screen layouts and navigation presentation. Initially avoid changing YouTube Music API contracts, authentication, stream extraction, playback engine, database migrations, signing, package IDs and release pipelines.
