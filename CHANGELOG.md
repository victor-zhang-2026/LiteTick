# Changelog

All notable user-facing changes to LiteTick are documented in this file.

The format follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/), and version numbers follow [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.2.4] - 2026-12-01

### Fixed
- On macOS, long tasks wrap in place while editing. Clicking the text places the caret at that point, and the row grows or shrinks as you type.

## [1.2.3] - 2026-10-29

### Fixed
- Preserve display-relative floating-ball positions across clamshell and display changes.
- Anchor floating-ball dragging to the initial pointer position for reliable external-monitor movement.

## [1.2.2] - 2026-10-28

### Fixed

- Made the entire macOS deletion-confirmation buttons clickable, including the space around Cancel and Delete in both Simplified Chinese and English. Applies to single-item, all-completed, and search-result deletion.

## [1.2.1] - 2026-10-11

### Fixed

- Restored the established light and dark macOS panel surfaces on macOS 27 and kept deletion confirmations inside the panel's rounded corners.
- Kept the unfinished-count badge visible through repeated panel openings and closings.

## [1.2.0] - 2026-10-11

### Added

- Show the number of unfinished tasks on the macOS floating trigger, with room for two digits and a `99+` display above 99.

### Fixed

- Vertically centered macOS task completion controls with single-line task text while preserving top alignment for wrapped tasks.

### Documentation

- Clarified that `Command-Q` is a macOS quit shortcut.

## [1.1.0] - 2026-09-14

### Added

- Initial local-only Windows counterpart with a multi-display floating trigger, bilingual Light/Dark checklist, task capture and editing, completion and restoration, one pinned item, drag reordering, Completed search and deletion, local backup recovery, and self-contained single-file x64 packaging.

### Changed

- Scoped official Windows maintenance and releases to Windows 10 and later; the earlier Windows 7 compatibility build remains historical source and is excluded from builds, QA, and distribution.
- Aligned Windows branding, bilingual controls, Light/Dark styling, confirmation dialogs, floating-trigger behavior, and checklist presentation with the established macOS product experience.

## [1.0.1] - 2026-09-04

### Fixed

- Allowed the floating trigger to move to any connected display, remain fully visible when released, and restore its saved secondary-display position on the next launch.

## [1.0.0] - 2026-08-27

### Added

- Native macOS floating checklist with local-only persistence, bilingual Simplified Chinese and English UI, Light and Dark appearances, task completion, searchable Completed view, inline editing, item pinning, and handle-based reordering.
- Automatic preservation of the last valid local task file and fallback recovery when the primary JSON cannot be decoded.
- Strict application version metadata, monotonically increasing build identities, bundle verification, and a release-readiness gate.
- Validation-first legacy data compatibility that preserves original task data.
- Production application icon and a minimal bilingual About window with live version, build, channel, privacy, license, and repository information.

### Changed

- Refined the panel into a compact, borderless desktop utility with stable Hover geometry, consistent linear header icons, fast bilingual help tags, and platform-neutral right-side Close placement.
- Standardized the list around square completion controls, straight contiguous rows, subtle separators, and restrained green state surfaces.
- Finalized the public product brand as “妥了 LiteTick”.

### Security

- Kept the application account-free, network-free, analytics-free, and fully offline; task data remains plaintext on the local Mac as documented in the privacy statement.
