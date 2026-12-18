# Changelog

All notable changes to the simulator are recorded here. Changes to the message contract itself are
in [contract/CHANGELOG.md](contract/CHANGELOG.md).
The format follows [Keep a Changelog](https://keepachangelog.com/), and the version numbers follow
[semantic versioning](https://semver.org/). The simulator has its own version; each release says
which contract version it implements (see [Releases](README.md#releases)).

## [Unreleased]

## [1.1.2] - 2026-12-18

Implements contract 1.1.0. Same behaviour as 1.1.1.

### Security

- Image rebuilt with the latest Alpine fixes: `busybox` 1.37.0-r35 (CVE-2026-124747, HIGH), found by
  the platform's Trivy scan.

## [1.1.1] - 2026-12-17

Implements contract 1.1.0. Same behaviour as 1.1.0.

### Security

- Image rebuilt with the latest Alpine fixes: `busybox` 1.37.0-r34 (CVE-2026-38754) and
  `sqlite-libs` 3.54.1-r1 (CVE-2026-119586), both HIGH, found by the platform's Trivy scan.

## [1.1.0] - 2026-12-09

Implements contract 1.1.0.

### Added

- Implements contract 1.1.0: the `repair` command clears the vehicle's fault, random or scripted,
  and reports `FAULT_CLEARED`. Until now a random fault stayed for the rest of the run, so a
  platform that closed its maintenance ticket saw the same fault again in the next reading.

## [1.0.2] - 2026-12-08

Implements contract 1.0.0. Same behaviour as 1.0.1.

### Security

- Image rebuilt with the latest Alpine fixes: `sqlite-libs` 3.54.1 (CVE-2026-119373,
  CVE-2026-119374, CVE-2026-119379, all HIGH), found by the platform's Trivy scan.

## [1.0.1] - 2026-11-29

Implements contract 1.0.0.

### Security

- The image installs the latest Alpine security fixes when it is built (`apk upgrade`), which fixes
  CVE-2026-109908 (HIGH) in `libfontenc`, found by the platform's Trivy scan.
- Release images are built from the latest base image without the layer cache, so they always carry
  the fixes published up to the release.

## [1.0.0] - 2026-11-18

Implements contract 1.0.0.

### Added

- Telemetry published over MQTT (retained, QoS 1) on `fleet/{fleetId}/vehicles/{vehicleId}/telemetry`.
- Scenario file (YAML) with hubs, vehicles and simulation parameters, validated at start-up.
- Simulation engine with a configurable emission interval and a seed for reproducible runs.
- Battery model: drain while riding, charge while parked at a hub.
- Trips between hubs, started automatically or by an `unlock` command.
- `lock`, `unlock` and `ping` commands, answered once each on the `responses` topic.
- Fault events (`FAULT_RAISED`, `FAULT_CLEARED`), random or scripted in the scenario.
- High-rate mode for load tests (`load-test.yml`, 1000 readings/s) with the effective rate in the log.
- Contract tests: every emitted message is validated against `contract/schemas`.
- Docker Compose example with an MQTT broker, and a commented scenario template, in `examples/`.
- Versioned Docker images and GitHub releases created from `v*` tags.
- Issue templates for bug reports, contract change requests and questions.