# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.4] - 2026-12-09

### Changed

- Trademark notice for Zapier (no logo: its terms grant no right to use its marks)

## [0.1.3] - 2026-12-04

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.2] - 2026-11-24

### Fixed

- The User-Agent gives the real version (it said 0.1.0 whatever the release).

## [0.1.1] - 2026-11-19

### Added

- The scene actions "Send to a Zap" (event and up to three values) and "Send JSON to a Zap"
  (a JSON object of 8 KB at most), to up to three Zapier Catch Hook URLs; outputs `request_id`
  and `zap_runs`.
- The scene trigger "Event received from Zapier", through the Gladys Plus webhook `inbound`
  (JSON, form or query string; optional shared secret; 60 events per minute at most).
- The button "Send a test event" (`gladys_test`), which also says whether events can come from
  Zapier.
- Caps of Zap runs over 24 hours (20 by default) and over 30 days (500 by default), 10 requests
  per minute at most, counted and saved in `/data` before each request; a growing pause of one
  hook after 3 refusals (4xx) in a row from it (the other hooks go on; the test button may try it,
  saving the configuration lifts it).
- No second try of a send that may have been taken (timeout, cut connection, 5xx); one request
  at a time; a pause after a 429 (Retry-After, 60 s to 6 h) or a 5xx (60 s, doubled, 6 h at
  most); a hook answered 404/410 no longer used by scenes until a new URL or a test succeeds.
- A loop guard: 3 sends within 5 minutes each called less than 15 s after an event received stop
  every send for 30 minutes (a scene waiting longer escapes it; only the caps stop it).

[Unreleased]: https://github.com/LM1LC3N7/gladys-zapier/compare/v0.1.4...HEAD
[0.1.4]: https://github.com/LM1LC3N7/gladys-zapier/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-zapier/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-zapier/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-zapier/releases/tag/v0.1.1
