# Changelog

All notable changes to this project will be documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- An optional `serde` feature, off by default, adding `Serialize` and `Deserialize` for `CronSchedule`. A schedule is serialized as its canonical expression, a single string, identically in every format including binary ones that are not self-describing, so a value written as JSON and read back from a compact binary format carries the same schedule. Deserialization runs the full parser and reports its reason, so an invalid expression can never produce a schedule. Because serialization delegates to `Display`, equal schedules produce identical bytes by construction. The serialized representation is the canonical string and carries its stability promise, documented in `docs/SEMVER_POLICY.md`: it changes only to correct a wrong rendering, and only in a major release. The round trip is asymmetric on purpose, since `parse` accepts more spellings than `Display` produces, so `0 0 * * MON-FRI` reads back and then serializes as `0 0 * * 1-5`. The default dependency graph is unchanged when the feature is off, enforced by a `Features` status check. (#17)
- A `SemVer` status check comparing the public API with the latest release published on crates.io, and `cargo xtask semver-check` to reproduce it. The release type it applies is declared in `Cargo.toml` under `[package.metadata.isochron] next-release`, so an intentional breaking change requires a reviewed diff rather than passing unnoticed. `cargo xtask release-prep` refuses to release below the declared level and resets the declaration once the release is prepared. (#46)

### Changed

- MSRV raised to 1.94 (previously 1.89) to align the fleet baseline, required by sqlx 0.9.
- `CronSchedule` equality and hashing now compare the instants a schedule imposes instead of the spelling of the expression that produced it. A five-field expression equals its six-field form with seconds pinned to zero, and a day restriction that accepts every day equals a bare `*`, so `0 0 * * *`, `0 0 0 * * *`, `0 0 */1 * *`, `0 0 1-31 * *` and `0 0 13 * 0-6` are now a single key in a `HashSet` or `HashMap` rather than five. Schedules that differ in the instants they produce, including a real seconds field and a genuine day-of-month or day-of-week restriction, stay distinct. The comparison is structural on the effective day filter and does not decide general equivalence: two schedules that never fire, such as `0 0 30 2 *` and `0 0 31 2 *`, remain distinct. (#41)
- `describe()` reads the same effective day filter, so a day restriction that restricts nothing is no longer enumerated: `0 0 */1 * *`, `0 0 1-31 * *` and `0 0 13 * 0-6` now read `at 00:00 every day` instead of listing every day of the month or every weekday. Equal schedules therefore always render the same text. Matching is unaffected. (#41)
- **Migration for `0.2.0`.** `Display for CronSchedule` now renders a canonical form derived from the schedule instead of the expression as written, so any code comparing, storing or snapshotting that string will see different output. Names and aliases become numbers (`0 9 * * MON-FRI` renders `0 9 * * 1-5`, Sunday always `0`), macros render expanded (`@daily` renders `0 0 * * *`), steps and unordered or duplicated lists render as maximal ascending ranges (`*/15 * * * *` renders `0,15,30,45 * * * *`), surplus whitespace disappears, the seconds field is omitted when the seconds are zero (`0 0 0 * * *` renders `0 0 * * *`), and a day restriction that restricts nothing disappears (`0 0 13 * 0-6` renders `0 0 * * *`). In exchange, equal schedules now always render identically, `parse` of the rendered form returns the same schedule, and the format is stable enough to use as a cache key: it will only change to correct a wrong rendering, and only in a major release. Callers who need the text the user typed should keep their own copy, since the schedule no longer retains it. (#15)

## [0.1.2] - 2026-09-16

### Added

- A stability rule for the wording of `describe()`: unchanged within a minor release line, documented in the rustdoc and in `docs/SEMVER_POLICY.md`. (#43)
- `[package.metadata.docs.rs]` in `Cargo.toml`, so docs.rs builds the published documentation with all features enabled on a single target. (#34)

### Changed

- Raise the MSRV from Rust 1.88 to 1.89 for the August 2026 fleet baseline and prefer MSRV-compatible dependency versions during Cargo updates.
- Release tooling moved from a shell script and cargo-release to a dependency-free `cargo xtask` (`release-prep`, `release-notes`).
- `docs/GOVERNANCE.md` now describes the repository as it is configured: no approving review is required while the project has a single maintainer, pull requests land as merge commits because the release verification relies on the first-parent line, and the required status checks are named exactly as branch protection names them. (#34)

### Fixed

- `CronSchedule::is_match` now returns `false` for instants with a non-zero nanosecond, consistent with `next_after` and `prev_before` which only yield whole-second occurrences. (#40)
- Day-of-week out-of-range errors now report the accepted upper bound `7` (the Sunday alias) instead of `6`. (#44)
- A day-of-week step starting from the Sunday alias, such as `7/2`, is now rejected with an explicit reason instead of a misleading range error. (#63)
- The README quick start now shows the actual `next_after` and `describe` results and runs as a doctest, so it can no longer drift. (#43)
- Release preparation no longer aborts on the current changelog format: graduation turns `[Unreleased]` into a dated version heading, reopens an empty `[Unreleased]` section, updates the compare links, and fails with an explicit message before creating a branch when the section is missing, malformed or empty. The preparation branch is now `chore/release-vX.Y.Z`. (#29)
- Release notes are now extracted from the matching changelog section by exact heading comparison, and a missing section fails the release instead of publishing placeholder notes. (#42)

### Security

- A release tag is now verified before anything can reach crates.io: the tag must read `vX.Y.Z`, match the packaged version, carry a non-empty changelog section, point at the commit being built, and sit on the first-parent line of `origin/main`. Publication moved to a protected environment that requires a maintainer approval and mints a short lived crates.io token through trusted publishing, so no long lived registry token is used. The manual dispatch of the release workflow can no longer publish. (#39)
- The shared workflows that run the action pin check and the automated review are now called at a full commit SHA instead of a mutable branch, and the pin check no longer exempts those shared workflows from its own rule, so every action and reusable workflow this repository runs is verified as pinned. (#19)

## [0.1.1] - 2026-06-18

### Changed

- Stricter field parsing: a leading `+` sign (`+5`) or zero-padded numbers (`007`, `00`) are now rejected as non-canonical, in both values and `/N` step tokens, matching standard Vixie cron. The single digit `0` stays valid.
- The `Upcoming` iterator type is now `#[must_use]`, so binding it without consuming the iterator is linted.

## [0.1.0] - 2026-06-15

### Added

- Parse Vixie-standard cron expressions (five or six fields, macros).
- Compute next and previous occurrences in strict UTC with a bounded horizon.
- Planning helpers: `upcoming` iterator and `time_until_next`.
- English `describe` of a schedule.
- Value equality and hashing ignore source spelling: equivalent schedules (for example `0` and `7`, or `MON` and `1`) now compare equal.
- `describe` collapses full fields instead of enumerating them and renders six-field expressions with clearer phrasing.

[Unreleased]: https://github.com/nubster-opensources/isochron/compare/v0.1.2...HEAD
[0.1.2]: https://github.com/nubster-opensources/isochron/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/nubster-opensources/isochron/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/nubster-opensources/isochron/releases/tag/v0.1.0
