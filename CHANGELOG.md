# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.1] - 2026-12-22

Final release. The repository is archived and no longer maintained.

### Changed

- Update the README with the archive notice, Maven-based setup steps, and known security limitations.

### Security

- Update Log4j to 2.25.6 (GHSA-qv9r-c865-cp47).
- Update JavaFX to 21.0.13 (GHSA-47g3-mf24-6559).
- Restrict the classes the chat client and server accept during deserialization.
- Pass the release workflow's tag input through an environment variable to prevent script injection.

## [1.0.0] - 2026-06-23

### Added

- Add GitHub Actions release automation that publishes GitHub Releases from changelog entries.

### Changed

- Replace the deprecated system-scoped MySQL connector dependency with the maintained Maven coordinate.
- Update Maven dependency versions for MySQL Connector/J, Log4j, Apache POI, JUnit, and JavaFX.
- Declare Maven dependencies for JavaFX Media and Apache POI OOXML modules used by the application.

### Security

- Fix Dependabot alerts for vulnerable MySQL Connector/J, Log4j Core, and Apache POI OOXML versions.
