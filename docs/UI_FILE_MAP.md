# UI file map

Fast lookup index for UI changes. Paths were observed in the repository tree; verify the current branch and inspect imports/callers before editing.

## Android
Base: `androidApp/src/main/kotlin/com/metrolist/android/`

| Request | Start here |
|---|---|
| Navigation | `ui/Navigation.kt` |
| Home | `ui/screens/HomeScreen.kt` |
| Browse | `ui/screens/BrowseScreen.kt` |
| Search | `ui/screens/SearchScreen.kt` |
| Library | `ui/screens/LibraryScreen.kt` |
| Album | `ui/screens/AlbumScreen.kt` |
| Playlist | `ui/screens/PlaylistScreen.kt` |
| Downloads | `ui/screens/DownloadsScreen.kt` |
| History | `ui/screens/HistoryScreen.kt` |
| Settings | `ui/screens/SettingsScreen.kt` and `ui/screens/settings/` |
| Login | `ui/screens/LoginScreen.kt` |
| Player components | `ui/player/` and shared playback UI |
| Reusable components | `ui/component/`, `ui/components/` |
| Theme | `ui/theme/Theme.kt` |
| Dynamic colors | `ui/theme/SystemDynamicColorScheme.kt` |
| Artwork/player color extraction | `ui/theme/PlayerColorExtractor.kt` |
| Android ViewModel wrappers | `viewmodels/` |
| ViewModel DI | `di/ViewModelsModule.kt` |

## Shared code
Base: `shared/src/commonMain/kotlin/com/metrolist/shared/`

| Request | Start here |
|---|---|
| Shared Compose UI | `ui/` |
| Shared playback UI | `ui/playback/` |
| Shared screen state | `viewmodels/` |
| YouTube Music repository | `api/YouTubeRepository.kt` |
| API operations/parsing | `api/` and `youtube/` |
| Database/entities | `db/` |
| Preference keys | `constants/PreferenceKeys.kt` |
| Settings facade | `settings/Settings.kt` |
| Shared YouTube DI | `youtube/di/SharedModule.kt` |
| Compose strings/drawables | `shared/src/commonMain/composeResources/` |

## Desktop
Base: `desktopApp/src/jvmMain/kotlin/com/metrolist/desktop/`

| Request | Start here |
|---|---|
| Navigation | `state/app/DesktopNavigation.kt` |
| Home | `ui/screens/HomeScreen.kt` |
| Browse | `ui/screens/BrowseScreen.kt` |
| Library | `ui/screens/LibraryScreen.kt` |
| Album | `ui/screens/AlbumScreen.kt` |
| Playlist | `ui/screens/PlaylistScreen.kt` |
| History | `ui/screens/HistoryScreen.kt` |
| Components | `ui/components/` |
| Layouts | `ui/layouts/` |
| Playback | `state/playback/` and `playback/` |

Desktop resources are in `desktopApp/src/desktopMain/resources/`, not the JVM Kotlin source tree.

## iOS
| Request | Start here |
|---|---|
| Swift app entry | `iosApp/iosApp.swift` |
| Shared Compose view controller | `shared/src/iosMain/kotlin/com/metrolist/shared/MainViewController.kt` |
| App icons/assets | `iosApp/Assets.xcassets/` |
| Widgets | `iosApp/MetrolistWidget/` |
| Recognition intents | `iosApp/Recognition/` |
| Casting | `iosApp/Casting/` |
| Entitlements/plist | `iosApp/Configuration/` |

## Theme/design changes
| Request | Inspect first | Do not touch for visual-only work |
|---|---|---|
| Android colors | Android `ui/theme/Theme.kt`, dynamic/player color files | API, database, playback |
| Shared colors/components | Shared `ui/` theme/design-system files | Platform service logic |
| Desktop appearance | Desktop `ui/components/`, `ui/layouts/`, screens | Shared data layer |
| Typography | Theme typography and Compose resources | String content unless requested |
| Spacing/corners | Screen and reusable component definitions | ViewModels/repositories |
| Artwork/cards | Screen and shared artwork components | Stream extraction |
| Bottom navigation | Platform navigation/shared navigation components | API and persistence |

## Search recipes
```bash
rg -n "fun .*Screen|@Composable|NavigationBar|Scaffold" androidApp shared desktopApp
rg -n "ColorScheme|MaterialTheme|Typography|Color\(" androidApp shared desktopApp
rg -n "composable\(|NavHost|route|Destination" androidApp shared desktopApp
rg -n "PreferenceKeys|Settings\.shared|DataStore" shared androidApp desktopApp
```

This map is a starting point, not permission to assume implementation. Confirm imports, callers, source sets and platform variants before editing.
