# Changelog

All notable changes to Commit Invaders are documented here. Entries follow the general structure of [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and use [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.0.0] — 2026-12-13 (release candidate)

Initial 64K Edition, prepared for public release.

### Added

- Standalone retro horizontal shooter inspired by the GitHub contribution graph, with procedurally generated 53 × 7 maps.
- Progressive difficulty, colour changes every five levels and new mechanics introduced across the first ten levels.
- Three-layer shield, extra lives, triple shot, slow motion and screen bomb power-ups.
- Indestructible planets, five-hit mines with area explosions, alien ships and enemy projectiles.
- Automatic demo mode, keyboard and pointer controls, pause and sound toggles.
- Local top-three high scores and three-character name entry, including periods, hyphens and spaces.
- Optional auto-fire and Perfect Bonus for clearing a map without surviving blocks wrapping around.
- Synthesised chiptune sound effects, embedded Press Start 2P font and embedded custom favicon.
- Debugging and scripted testing interface through `window.__g`.
- English and Portuguese repository documentation.

### Changed

- Reduced the original 128K target to a 64 KiB standalone HTML budget.
- Optimised embedded favicon and source size; prepared commented and uncommented editions.
- Standardised the game interface in English and updated the 64K Edition branding.

### Fixed

- Removed reliance on an external favicon path by embedding the icon.
- Guarded pause and sound toggles against repeated keydown events when keys are held.

### Release notes

- No framework, external runtime dependency, backend or real GitHub contribution data required.
- The 64 KiB budget applies to the standalone game, excluding repository documentation and promotional artwork.
- High scores are local; no online leaderboard is included.
