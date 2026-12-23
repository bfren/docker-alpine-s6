# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [7.1.3] - 2026-12-23

### Changed

- Base image updated to `bfren/alpine` [4.1.4](https://github.com/bfren/docker-alpine/blob/v4.1.4/CHANGELOG.md),
  which includes `tzdata`, so setting `BF_TZ` no longer needs network access when the container starts.

## [7.1.2] - 2026-12-21

### Changed

- Base image updated to `bfren/alpine` [4.1.2](https://github.com/bfren/docker-alpine/blob/v4.1.2/CHANGELOG.md),
  which moves to Nushell 0.118.0. Your own Nushell scripts may need changes - see that changelog.

## [7.1.1] - 2026-12-16

### Changed

- Alpine 3.25 is updated to [3.25.1](https://alpinelinux.org/posts/alpine-3.25.1-released/), so the `alpine3.25` tags
  move to it and it is published as `alpine3.25.1`.

### Security

- Base image updated to `bfren/alpine` [4.1.1](https://github.com/bfren/docker-alpine/blob/v4.1.1/CHANGELOG.md),
  which fixes a use-after-free in BusyBox `awk` (CVE-2026-38753).

## [7.1.0] - 2026-12-05

### Added

- Alpine 3.25 (3.25.0), tagged `alpine3.25`, `alpine3.25-7.1` and so on.

### Changed

- Base image updated to `bfren/alpine` [4.1.0](https://github.com/bfren/docker-alpine/blob/v4.1.0/CHANGELOG.md),
  which adds Alpine 3.25 and moves to BusyBox 1.38.0.
- `latest`, `7`, `7.1` and `7.1.0` are now built on Alpine 3.25 instead of 3.24. To stay on 3.24, use the
  `alpine3.24` tags.

## [7.0.4] - 2026-12-03

### Changed

- Base image updated to `bfren/alpine` [4.0.5](https://github.com/bfren/docker-alpine/blob/v4.0.5/CHANGELOG.md),
  which adds `bf pkg install --fallback-revision` and `bf pkg installed`. 4.0.4 is skipped: its Alpine 3.21 to 3.24
  images have no BusyBox `envdir`, which this image needs to build.

## [7.0.3] - 2026-11-25

### Changed

- Base image updated to `bfren/alpine` 4.0.3, which rebuilds BusyBox, figlet and Nushell without changing their
  versions - see the [Alpine changelog](https://github.com/bfren/docker-alpine/blob/main/CHANGELOG.md).

### Fixed

- README: the Quickstart is now numbered steps, with what each of S6's empty files does.
- README: the Features list no longer suggests replacing the health check - add your own checks to `/etc/bf/health.d`
  instead.

## [7.0.2] - 2026-11-10

### Changed

- Base image updated to `bfren/alpine` 4.0.2, which updates Nushell to 0.117.0 - your own Nushell scripts may need
  changes - see the [Alpine changelog](https://github.com/bfren/docker-alpine/blob/main/CHANGELOG.md).
- `bf-s6 svc launch` no longer hides `CURRENT_FILE` and `FILE_PWD` from your service, because Nushell 0.117 refuses
  to hide them. It still hides `BF_X`, `LAST_EXIT_CODE`, `NU_VERSION` and `PROCESS_PATH`.

### Fixed

- The container no longer stops at start-up when `BF_TZ` cannot be set (setting it installs tzdata, so it needs
  network access, and the timezone must exist). It logs a warning and keeps the current timezone instead.

## [7.0.1] - 2026-11-06

### Changed

- Base image updated to `bfren/alpine` 4.0.1, which moves to Alpine 3.21.10, 3.22.8, 3.23.8 and 3.24.4 (with
  security fixes) and rebuilds BusyBox, figlet and Nushell - see the
  [Alpine changelog](https://github.com/bfren/docker-alpine/blob/main/CHANGELOG.md).

### Deprecated

- Alpine 3.21 reached the end of its support on 2026-11-01. Its images are still built, but no longer receive Alpine
  security fixes - avoid them for anything new.

## [7.0.0] - 2026-11-05

### Changed

- Base image updated to `bfren/alpine` 4.0.0 - see the
  [Alpine changelog](https://github.com/bfren/docker-alpine/blob/main/CHANGELOG.md).
- Images are built and published by the shared `bfren/docker` build workflow (`build.yml`), replacing the separate
  `dev.yml` and `publish.yml` workflows.

### Removed

- **Breaking:** images for Alpine 3.15, 3.16, 3.17, 3.18 and 3.19 are no longer built. Supported versions are now
  Alpine 3.20 to 3.24.

[7.1.3]: https://github.com/bfren/docker-alpine-s6/compare/v7.1.2...v7.1.3
[7.1.2]: https://github.com/bfren/docker-alpine-s6/compare/v7.1.1...v7.1.2
[7.1.1]: https://github.com/bfren/docker-alpine-s6/compare/v7.1.0...v7.1.1
[7.1.0]: https://github.com/bfren/docker-alpine-s6/compare/v7.0.4...v7.1.0
[7.0.4]: https://github.com/bfren/docker-alpine-s6/compare/v7.0.3...v7.0.4
[7.0.3]: https://github.com/bfren/docker-alpine-s6/compare/v7.0.2...v7.0.3
[7.0.2]: https://github.com/bfren/docker-alpine-s6/compare/v7.0.1...v7.0.2
[7.0.1]: https://github.com/bfren/docker-alpine-s6/compare/v7.0.0...v7.0.1
[7.0.0]: https://github.com/bfren/docker-alpine-s6/compare/v6.7.3...v7.0.0
