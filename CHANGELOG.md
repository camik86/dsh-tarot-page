# Changelog

All notable changes to `dsh-tarot-page`. Dates are ISO 8601 (UTC+08:00).

## [1.1.0] - 2026-12-26

### Added

- Spread guidance: every spread now explains what kind of question it suits, both as a tab tooltip and as a visible hint line (Chinese and English).

### Fixed

- Responsive layout for any window ratio: CSS grid areas, fluid card sizes, and the reading side panel stacks below the board on narrow windows.
- Celtic cross no longer overflows the board column; it stacks earlier on medium-width windows.

### Changed

- Cleaned up stale local-only package naming and old route comments; the published package id remains `dsh-tarot-page`.
- Corrected the card-fetch User-Agent to the public repository and 1.1 version.

## [1.0.0] - 2026-11-07

- Initial public release: 78 public-domain Rider-Waite-Smith cards, four spreads, shuffle/deal animation, reading history, and in-page AI reading and follow-up questions.
