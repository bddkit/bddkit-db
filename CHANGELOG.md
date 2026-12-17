# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.0](https://github.com/bddkit/bddkit-db/compare/v0.1.1...v0.2.0) - 2026-12-17

### Added

- mark the negative assertion steps

### Fixed

- *(deps)* update crates with RustSec advisories or yanked versions
- *(extract)* [**breaking**] fail when several rows match

### Other

- name failure classes, config keys and what an insert fills
- test against bddkit v0.6.1
- check dependencies with cargo deny

## [0.1.1](https://github.com/bddkit/bddkit-db/compare/v0.1.0...v0.1.1) - 2026-11-26

### Other

- test against bddkit 0.6.0, config paths relative to the config folder
- add docker-compose.yml for the Postgres, MySQL and MariaDB the examples use ([#19](https://github.com/bddkit/bddkit-db/pull/19))
- describe the plugin as of bddkit 0.5.0
- test against the released bddkit 0.5.0 instead of the rc.3 candidate ([#15](https://github.com/bddkit/bddkit-db/pull/15))
