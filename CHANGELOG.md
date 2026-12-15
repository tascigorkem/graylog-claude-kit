# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/). Versions before 1.0.0 may still change the
command-line interface between minor versions.

## [Unreleased]

## [0.2.2] - 2026-12-15

### Added

- A plugin icon (`.claude-plugin/icon.png`), used for the plugin's listing.

## [0.2.1] - 2026-12-15

### Added

- A "What it runs, sends and stores" section in the plugin's README: what the plugin runs, which
  server it talks to, which files it reads and writes, and how log data reaches Claude.

## [0.2.0] - 2026-11-12

Tested with Graylog 4.2, 6.3 and 7.2.

### Added

- Unit tests (`tests/`, standard-library `unittest`) run by GitHub Actions on Python 3.9 and the
  newest stable Python, on Linux and macOS.
- Ruff lint and format checks (`ruff.toml`) in CI, and the code formatted with Ruff.
- Dependabot keeps the GitHub Actions in the workflow up to date.
- Plain-HTTP Graylog servers: a host given as `http://…` (in `GRAYLOG_HOST` or `-H`) is used over
  HTTP instead of being forced to HTTPS, with a warning when that sends credentials over the
  network. HTTPS stays the default.

### Changed

- `GRAYLOG_CONFIG_DIR` and `GRAYLOG_TRACE_FIELDS` are read when the CLI needs them instead of
  when the script is loaded. No change for command-line use.
- `-F/--fields` no longer has a default list: searches return every field unless `-F LIST` is given.

### Fixed

- On newer Graylog versions (seen on 7.2) the `[logger]` column showed the message source instead
  of the class name: the CLI always sent a short `fields` list, which Graylog 4.x ignored but newer
  versions apply, dropping fields such as `SourceSimpleClassName`, `traceId` and the app's `Time`.

## [0.1.0] - 2026-11-09

First public release.

### Added

- `graylog-search` CLI: a standard-library Python (3.9+) client for Graylog 4.x and newer.
  - Relative time windows with `--since 30m|2h|3d|1w`, or absolute `-f`/`-t` timestamps.
  - Server-side counts over all hits with `--group-by FIELD [--top N]`, through the Views
    search API, with a fallback to counting fetched messages.
  - Cross-service request tracing with `--trace ID`.
  - Token and password authentication, including the session-login fallback, `--create-token`,
    `--list-tokens`, `--whoami`, `--diagnose` and `--version`.
  - Configuration through flags and `GRAYLOG_HOST`, `GRAYLOG_STREAM`, `GRAYLOG_TOKEN`,
    `GRAYLOG_CONFIG_DIR` and `GRAYLOG_TRACE_FIELDS`.
- `graylog` Claude Code skill that teaches Claude how to query Graylog well.
- `graylog-investigator` Claude Code subagent for read-only, multi-query investigations that
  return a short report.
- Packaging as the `graylog-search` plugin in the `graylog-claude-kit` marketplace.

[Unreleased]: https://github.com/tascigorkem/graylog-claude-kit/compare/v0.2.2...HEAD
[0.2.2]: https://github.com/tascigorkem/graylog-claude-kit/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/tascigorkem/graylog-claude-kit/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/tascigorkem/graylog-claude-kit/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/tascigorkem/graylog-claude-kit/releases/tag/v0.1.0
