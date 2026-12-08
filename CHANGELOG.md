# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

## [Unreleased]

## [0.1.4] - 2026-12-08

### Changed

- Trademark notice for ERCOT (README, docs, third-party notices); no logo, the ERCOT terms of use forbid it

## [0.1.3] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.2] - 2026-11-24

### Fixed

- The User-Agent gives the real version (it said 0.1.0 whatever the release).

## [0.1.1] - 2026-11-14

### Added

- ERCOT real-time Settlement Point Prices (report NP6-905-CD) of the Houston, North, South and West load
  zones, from the official ERCOT Public API (API Explorer account and subscription key).
- One Gladys energy calendar per zone (`spot-ercot-rt-lz-<zone>`, 15 minutes, USD per kWh) and one
  "ERCOT real-time price" contract template per zone (price + adder + monthly charges + tax, fallback price
  chosen by the user).
- One device per zone with the last real-time price published ($/MWh).
- `countries: ["US"]` in the manifest (Texas only; ERCOT blocks requests from outside the USA), Gladys
  5.3.0 or later.
- One cycle every 15 minutes at most, kept across restarts; pauses on errors and `Retry-After`; a refused
  login or subscription key is never tried again by itself.

[Unreleased]: https://github.com/LM1LC3N7/gladys-ercot/compare/v0.1.4...HEAD
[0.1.4]: https://github.com/LM1LC3N7/gladys-ercot/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-ercot/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-ercot/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-ercot/releases/tag/v0.1.1
