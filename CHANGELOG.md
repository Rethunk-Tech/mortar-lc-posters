# Changelog

## [Unreleased]

### Fixed

- A 1-pixel-wide or tall picture still shows instead of shrinking to nothing.
- Pictures with the same filename in different packs keep a stable order, so everyone gets the same one.
- A corrupt or foreign save entry is skipped with a log warning instead of stopping the ship from loading.
- Destroyed materials are dropped from the poster list before each reload and shuffle.
- Dependabot's NuGet update checks no longer fail trying to reach Thunderstore. Dependabot also looks for NuGet updates in the right folder.

## [0.1.0] - 2026-10-30

- First release. Pictures from packs' `mortar/posters`, `mortar/tips` and `mortar/paintings` folders (LethalPosters and LethalPaintings folders still read) on the ship's posters, tips board and paintings,
  the same for everyone. A pack missing a folder still loads, each painting shows its own picture, and saved paintings
  keep theirs when packs change. Settings for when the posters change and for mixing in the game's own.
