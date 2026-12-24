# Design system direction

## Product direction
Create an original, balanced blend of:
- Apple Music: editorial hierarchy, generous artwork, restrained typography and polished detail.
- Spotify: efficient navigation, clear library organization and familiar playback affordances.

Do not copy logos, proprietary assets, exact screen compositions or brand identity.

## Principles
1. Music and artwork are the visual focus.
2. Navigation stays predictable and quick.
3. Use consistent spacing, shape, typography and color tokens.
4. Keep playback controls reachable and distinct.
5. Preserve accessibility, dynamic type, contrast and platform conventions.
6. Prefer reusable tokens/components over duplicated styling.
7. A visual redesign must not change playback behavior or backend state.

## Token groups
Before adding tokens, inspect existing shared/platform theme definitions and reuse the Compose theme architecture where possible.
- Color: background, surface, elevated surface, primary/secondary accent, primary/secondary text, divider, success, warning and error.
- Typography: display, headline, title, body, label and caption.
- Shape: card, sheet, dialog, control and artwork.
- Spacing: compact, standard, roomy, section and screen inset.
- Motion: short interaction, standard transition and emphasized transition.

Exact palette and numeric values are intentionally undecided. Do not invent a permanent palette until a visual direction is approved.

## Implementation locations
- Android theme: `androidApp/src/main/kotlin/com/metrolist/android/ui/theme/Theme.kt`.
- Android dynamic colors: `.../ui/theme/SystemDynamicColorScheme.kt`.
- Artwork-derived player colors: `.../ui/theme/PlayerColorExtractor.kt`.
- Shared Compose UI/theme: inspect `shared/src/commonMain/kotlin/com/metrolist/shared/ui/`.
- Desktop UI: inspect `desktopApp/src/jvmMain/kotlin/com/metrolist/desktop/ui/`.

Put reusable tokens/components in shared code when supported by the current architecture. Keep native system colors and platform behavior in platform hosts.

## Visual-only request rules
For colors: locate the active theme path and trace dynamic/artwork color overrides; change the smallest set of tokens; do not change layout, navigation, state, ViewModels, API, playback or database; check light/dark mode and contrast.

For one screen: keep data/state contracts unchanged; style existing components before replacing them; check loading, empty, error and content states; preserve accessibility and localized resources.

## Brand identity
Final app name, logo, icon and exact palette are not selected. Do not change package IDs or bundle IDs without explicit approval.


## First implementation slice

The first MetroX home refresh is implemented in shared Compose UI. The Home screen selects an artwork-backed album or track from an existing API recommendation shelf, presents it as a responsive editorial feature, and removes that same item from its original shelf to avoid repeating it. Desktop only promotes API-backed shelves; it does not introduce library or locally sourced home content.

The shared featured card uses the active Material color scheme, so user-selected and platform-derived palettes remain respected. The default seed is now a pink accent for a fresh MetroX install. Artwork thumbnails use slightly softer rounded corners, and section headings use foreground text rather than coloring every heading with the accent. Android, desktop and iOS consume the common components; their navigation and playback hosts remain platform-owned.


### Home feature selection

- The shared Home renderer promotes a single artwork-backed album or track into the editorial feature.
- Selection order is new releases, album charts, then trending. Mobile may fall back to keep listening or another non-Speed-Dial recommendation; desktop never uses that fallback.
- The selected item is removed from its source shelf so the page does not immediately repeat it.
- Album actions use the host's album playback callback when available; song actions use the existing item action.
- The feature title and artist metadata come from the selected YouTube Music item. Labels are localized through the shared Compose resource catalog.
- The current theme palette supplies all foreground, accent and surface colors. The pink value is a seed, not a hard-coded surface palette.
