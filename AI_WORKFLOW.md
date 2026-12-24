# AI workflow — Beta Metrolist Multi X

This is a personal fork of Metrolist. The upstream `AGENTS.md` and `docs/development.md` remain authoritative. Read them before every change; this file adds fork-specific guidance.

## Product intent
Create an original, balanced Apple Music + Spotify-inspired interface while retaining Metrolist's existing YouTube Music integration, playback pipeline, data layer, persistence and platform support. This is a UI-first fork, not a new streaming backend.

## Required workflow
1. Read `AGENTS.md`, this file and the relevant architecture/UI/design docs.
2. Locate the target using `docs/UI_FILE_MAP.md`; verify the path and inspect direct callers/imports.
3. Classify the task: presentation, state/behavior, API/data, persistence or platform-specific.
4. For a visual-only change, stay in UI/theme files. Do not alter API, playback, database, authentication or ViewModels.
5. For shared behavior, inspect the shared implementation and platform wrappers.
6. Make the smallest coherent change; preserve localization, accessibility, platform behavior and existing settings.
7. Run the narrowest relevant check documented upstream. Never claim a test/build passed unless it ran.
8. Review the complete diff and report changed files, checks and anything unverified.

## Design direction
Balance Apple Music's editorial clarity, artwork presentation and spacing with Spotify's efficient navigation, library access and playback affordances. Create original layouts, assets and identity; do not copy proprietary assets, logos or exact screen compositions.

## Change boundaries
- Colors only: inspect active theme tokens and dynamic/artwork color overrides; do not touch business logic.
- Typography only: inspect typography and Compose resources; preserve accessibility and localization.
- One screen: inspect screen, components, navigation entry and ViewModel.
- Playback UI: separate layout from playback state and native media-session integration.
- Backend/API: preserve YouTube Music requests, parsing, authentication and stream extraction unless explicitly requested.
- Database: follow Room migration/schema rules; never rewrite released schemas.
- Cross-platform: identify common code versus Android, desktop and iOS host code first.

## Documentation maintenance
When a significant module or UI entry point moves, update the architecture or file map in the same change. Verify every path. Mark uncertain mappings rather than inventing them.

## Upstream and identity
Keep fork changes isolated and preserve attribution, license notices and third-party notices. Check upstream before large syncs. The final app name is undecided; do not rename package IDs, application IDs, bundle IDs, signing or release identifiers without explicit approval.
