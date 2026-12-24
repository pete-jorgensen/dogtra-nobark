# Changelog

All notable changes to this integration are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html). Each release is also on the
GitHub releases page with the same notes.

## [Unreleased]

### Added

- Weekly Dependabot updates for the GitHub Actions the workflows use.

### Fixed

- The last-connect sensor no longer shows a read that is still in progress as
  `failed` with error `cancelled`. The result is now written only when the attempt ends.

## [0.2.3] - 2026-11-07

First public release.

### Added

- Collar control: the mode select, the correction level, auto-increase range and
  sensitivity numbers, and training buttons (see "What you get" in the README).
- Binary sensors and sensors for the status frame.
- Polling that runs only while the collar is advertising in range, and backs off after a
  failed read.
- A brand icon; HACS and hassfest validation and test workflows.
- Tests for every write path and command builder.

[Unreleased]: https://github.com/pete-jorgensen/dogtra-nobark/compare/v0.2.3...HEAD
[0.2.3]: https://github.com/pete-jorgensen/dogtra-nobark/releases/tag/v0.2.3
