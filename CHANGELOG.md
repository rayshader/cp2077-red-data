# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

------------------------

## [0.12.0] - 2026-12-15
### Changed
- support patch 2.51 (using PR #241 of RED4ext.SDK).

------------------------

## [0.11.1] - 2026-12-04
### Fixed
- memory leaks

### Changed
- bump `simdjson` to 5.3.0 (was 5.0.5)

------------------------

## [0.11.0] - 2026-10-23
### Changed
- support patch 2.5.
- bump `simdjson` to 5.0.5 (was 4.6.3).

------------------------

## [0.10.1] - 2026-05-07
### Added
- support Enum and Bitfield types with `ToJson` and `FromJson`.

### Changed
- support for redscript v0.5.31.
- bump `simdjson` to 4.6.3 (was 4.2.4).

------------------------

## [0.10.0] - 2025-12-30
### Added
- dependency `stduuid` and use operating system generator.
- struct `UUID` with methods to generate and format to/from a string.

### Changed
- bump `simdjson` to 4.2.4 (was 3.13.0).

------------------------

## [0.9.0] - 2025-09-11
### Changed
- support patch 2.31.

------------------------

## [0.8.1] - 2025-08-05
### Changed
- remove useless `static` qualifier in `RedData.Json` module. Ready for
  upcoming release of redscript v1.

------------------------

## [0.8.0] - 2025-07-18
### Changed
- support patch 2.3.
- bump `simdjson` to 3.13.0 (was 3.11.6).

------------------------

## [0.7.0] - 2025-01-23
### Changed
- support patch 2.21.
- bump `simdjson` to 3.11.6 (was 3.11.2).

------------------------

## [0.6.0] - 2024-12-11
### Changed
- support patch 2.2.
- bump `simdjson` to 3.11.2 (was 3.10.1).

------------------------

## [0.5.0] - 2024-09-13
### Changed
- support patch 2.13.
- bump `simdjson` to 3.10.1 (was 3.9.4).

------------------------

## [0.4.3] - 2024-06-23
### Fixed
- crash when using `FromJson` with an empty type or when type is not found.

### Changed
- bump `simdjson` to 3.9.4 (was 3.9.1).

------------------------

## [0.4.2] - 2024-05-17
### Fixed
- issue when using `FromJson` to get a double from an integer would always
  return `0`.

------------------------

## [0.4.1] - 2024-05-15
### Fixed
- issue when using `ToJson` where array of `ref<T>` was converted to
  `[ [ {}, ...] ]` instead of `[ {}, ... ]`.

------------------------

## [0.4.0] - 2024-04-26
### Added
- optional indent argument when formatting with `ToString()`.

### Changed
- using `ToString()` will now format to minified Json by default.

------------------------

## [0.3.0] - 2024-04-22
### Added
- support for type `Uint64` with `JsonObject` and `JsonArray`.
- methods `FromJson` and `ToJson` to transform data two-way.

------------------------

## [0.2.0] - 2024-04-16
### Added
- declaration of module RedData.Json with all Json related features.

------------------------

## [0.1.0] - 2024-04-09
### Added
- parse/create/format Json data.

<!-- Table of releases -->
[Unreleased]: https://github.com/rayshader/cp2077-red-data/compare/v0.12.0...HEAD
[0.12.0]: https://github.com/rayshader/cp2077-red-data/compare/v0.11.1...v0.12.0
[0.11.1]: https://github.com/rayshader/cp2077-red-data/compare/v0.11.0...v0.11.1
[0.11.0]: https://github.com/rayshader/cp2077-red-data/compare/v0.10.1...v0.11.0
[0.10.1]: https://github.com/rayshader/cp2077-red-data/compare/v0.10.0...v0.10.1
[0.10.0]: https://github.com/rayshader/cp2077-red-data/compare/v0.9.0...v0.10.0
[0.9.0]: https://github.com/rayshader/cp2077-red-data/compare/v0.8.1...v0.9.0
[0.8.1]: https://github.com/rayshader/cp2077-red-data/compare/v0.8.0...v0.8.1
[0.8.0]: https://github.com/rayshader/cp2077-red-data/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/rayshader/cp2077-red-data/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/rayshader/cp2077-red-data/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/rayshader/cp2077-red-data/compare/v0.4.3...v0.5.0
[0.4.3]: https://github.com/rayshader/cp2077-red-data/compare/v0.4.2...v0.4.3
[0.4.2]: https://github.com/rayshader/cp2077-red-data/compare/v0.4.1...v0.4.2
[0.4.1]: https://github.com/rayshader/cp2077-red-data/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/rayshader/cp2077-red-data/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/rayshader/cp2077-red-data/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/rayshader/cp2077-red-data/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/rayshader/cp2077-red-data/releases/tag/v0.1.0
