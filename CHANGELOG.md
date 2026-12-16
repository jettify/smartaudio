# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.4.1](https://github.com/jettify/smartaudio/compare/v0.4.0...v0.4.1) - 2026-12-16

### Other

- Address strict lints.
- Update dependencies and release pipline.

## [0.4.0](https://github.com/jettify/smartaudio/compare/v0.3.0...v0.4.0) - 2026-10-24

### Added

- [**breaking**] Zero copy parser with spill buffer. ([#36](https://github.com/jettify/smartaudio/issues/36))
- Harden implementation, by avoiding use of indexes that may panic.

### Fixed

- [**breaking**] Zero copy API cleanup. ([#37](https://github.com/jettify/smartaudio/issues/37))
- Encoder now rejects payloads over 255 bytes ([#34](https://github.com/jettify/smartaudio/issues/34))
- Parser rejects command and payload size mismatches. ([#33](https://github.com/jettify/smartaudio/issues/33))
- Fix overlapping headers. ([#32](https://github.com/jettify/smartaudio/issues/32))
- Expose power, channel and freq fields. ([#31](https://github.com/jettify/smartaudio/issues/31))
- Fixed variable power levels in smartaudio v2.1 ([#30](https://github.com/jettify/smartaudio/issues/30))
- Fix stuck parser after crc issue. ([#29](https://github.com/jettify/smartaudio/issues/29))

### Other

- Explain where smartaudio protocol is used.
- Rearange modules, more reddable naming ([#35](https://github.com/jettify/smartaudio/issues/35))
- Update categories in cargo.toml.
- Tweak readme.
- Strict cargo lints. ([#28](https://github.com/jettify/smartaudio/issues/28))
- Cleanup cargo packaging.

## [0.3.0](https://github.com/jettify/smartaudio/compare/v0.2.1...v0.3.0) - 2026-02-05

### Fixed

- [**breaking**] Fix typos in public APIs. ([#26](https://github.com/jettify/smartaudio/issues/26))

### Other

- Document commands and resonses strcts. ([#25](https://github.com/jettify/smartaudio/issues/25))
- Address idiomatic rust lints. ([#23](https://github.com/jettify/smartaudio/issues/23))

## [0.2.1](https://github.com/jettify/smartaudio/compare/v0.2.0...v0.2.1) - 2025-11-07

### Added

- implement iterator over input stream. ([#18](https://github.com/jettify/smartaudio/issues/18))
- Implement push_byte methods to get high level frames. ([#16](https://github.com/jettify/smartaudio/issues/16))
- Move constants to separate module. ([#14](https://github.com/jettify/smartaudio/issues/14))
- Implement command frames construction. ([#13](https://github.com/jettify/smartaudio/issues/13))
- Improve defmt support. ([#11](https://github.com/jettify/smartaudio/issues/11))

### Other

- Update readme and make more idiomatic assert in the test. ([#22](https://github.com/jettify/smartaudio/issues/22))
- chore! Rename frames module to responses module, for consistency with spec. ([#21](https://github.com/jettify/smartaudio/issues/21))
- Add missing iterator example. ([#20](https://github.com/jettify/smartaudio/issues/20))
- Add example how to use iterator. ([#19](https://github.com/jettify/smartaudio/issues/19))
- Add high level frame parsing example. ([#17](https://github.com/jettify/smartaudio/issues/17))
- Cleanup justfile and updated dependencies. ([#15](https://github.com/jettify/smartaudio/issues/15))

## [0.2.0](https://github.com/jettify/smartaudio/compare/v0.1.1...v0.2.0) - 2025-10-29

### Added

- Add structes for parsed frames. ([#8](https://github.com/jettify/smartaudio/issues/8))

### Other

- setup code coverage on CI. ([#10](https://github.com/jettify/smartaudio/issues/10))
- Switch to Apache 2.0 ([#9](https://github.com/jettify/smartaudio/issues/9))
- Souce code clean up from unusec consts. ([#7](https://github.com/jettify/smartaudio/issues/7))
- Update readme and maintainer justfile.

## [0.1.1](https://github.com/jettify/smartaudio/compare/v0.1.0...v0.1.1) - 2025-10-22

### Other

- Add release configuration.
