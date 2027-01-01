# Changelog

This records changes to the projected shared distribution. The tools repository's changelog records changes to the tools as a whole; a tools release need not change shared content or produce a shared release.

## [Unreleased]

## [0.38.1] - 2027-01-01

### Changed

- If you use `superloop-machine-output`, check your lock for `tracing-subscriber` below 0.3.20, `tracing` below 0.1.41, `clap` below 4.4.6, `serde` below 1.0.220, `serde_json` below 1.0.157 or `url` below 2.5.9. For `superloop-execwrap` alone, only `tracing` matters. Set `rev` to the full commit of shared 0.38.1 and run `cargo check` without `--locked`. If Cargo reports a version conflict, run `cargo update` for the package it names, then repeat `cargo check`. The release check now tests these minimums together.
- `tracing-subscriber` 0.3.20 fixes terminal escape handling. Since 0.3.17 it also enables the Unicode support that the diagnostic filter needs.
- `url` 2.5.9 bounds recursion on nested blob URLs. `serde_json` 1.0.157 fixes a stack overflow when parsing untrusted values and requires `serde` 1.0.220. The subscriber requires `tracing` 0.1.41. `clap` 4.4.6 allows `anstream` 0.6.8 or later, which fixes invalid UTF-8 when stripping escape sequences. If your lock still selects an older version, run `cargo update anstream`.
- Projection `superloop-pack/shared-projection/2` keeps the reasons in the root ``Cargo.toml`` beside the requirements they explain.
- A clone contains no lock or seven-day delay setting. Plain `cargo test` selects the newest compatible versions without the release audit.
- The Linux check now selects dependencies separately for Rust 1.90.0. Nightly and stable share one lock. Nightly also builds and tests the lowest direct versions with the newest compatible indirect dependencies. Each resolution checks advisories and skips registry releases younger than seven days. The oldest compiler also checks that a package asking for Rust 1.91 gets a clear refusal.

### Fixed

- `superloop-execwrap` generates raw redirect bytes in the C locale. `superloop-test-support` reaps a writer if fixture setup fails and checks the exact contents, inode and permissions after shortening a read-only executable. No caller changes are needed.

## [0.37.0] - 2026-12-31

### Added

- `superloop-machine-output` adds `encode_json` for callers that need the published line without its line feed.

### Changed

- JSON writers and tracing events in `superloop-machine-output` escape U+007F–U+009F so terminals cannot interpret them. Escaped bytes count towards the observation limit. A record just below it may now be refused. Literal carriage returns and line feeds in raw JSON become spaces. The decoded text is the same. If you compare or hash raw lines, update the expected bytes.

## [0.35.0] - 2026-12-28

### Changed

- `superloop-publication-selection` refuses every path and rule pattern that begins with an ASCII letter and a colon, on Linux too. On Windows, joining `C:x` to an output directory leaves that directory. If you track a name such as `a:b` at the top of your tree, rename it and update its rules; excluding it is not enough. `notes:old` and `dir/a:b` still pass.
- In `superloop-file-publication`, `publish_batch` and `ensure_distinct_outputs` refuse an empty path before anything is written. Until now `publish_batch` failed on it only at the last step, when earlier files could already be replaced, and `ensure_distinct_outputs` accepted it. The error is `WorkingDirectory`.
- The `superloop-file-publication` README explains when the system can refuse replacement and how much room the temporary name needs.

### Fixed

- On Windows, `superloop-file-publication` could not replace a file that another program was reading, or publish to a long path. It now uses `std::fs::rename`, which should work for readers that share deletion, as Rust's `File::open` does, and for long paths. We have not tried this on Windows. On Linux nothing changes. It needs `tempfile` 3.20.0 or later. So does `superloop-test-support`. If your lock file holds an older one, run `cargo update -p tempfile`.
- On Windows, `superloop-file-publication` took `C:out` and the absolute path of the same file for two outputs, and the later one overwrote the earlier one. It should now refuse the pair. We have not tried this on Windows. On Linux `C:out` is an ordinary name.

## [0.34.1] - 2026-12-28

### Added

- The contributing guide points you to the tools repository for issues, fixes and private security reports.

### Fixed

- A Git checkout with `core.autocrlf=true` could change line endings and break byte comparisons. A fresh clone now keeps LF line endings. Use a fresh clone before running the tests.

- On non-Unix targets, Clippy could reject `superloop-file-publication` 0.24.0 when warnings counted as errors. The mode helpers now use `const fn` where possible and explain why they return a result even when they cannot fail. On these targets they still leave permissions alone. Pin your Git dependency to the full commit ID of the shared 0.34.1 release and rerun Clippy.

## [0.24.0] - 2026-12-18

### Added

- Export the `superloop-machine-output` JSON diagnostic layer and resolved filter for caller-owned tracing registries. Compatibility: existing initializers retain their filter precedence and JSON event output; the new signatures expose `tracing-subscriber` 0.3 `Layer`, `LookupSpan` and `EnvFilter`, requiring `tracing-subscriber` 0.3.23 or later, and a move to 0.4 would be breaking.

## [0.22.0] - 2026-12-17

### Added

- Add `superloop-source-identity` for Git source observation and explicit release verification under caller-declared overlay paths, with an independent Git consumer. Compatibility: no prior shared contract exists for this crate.
- Add the `observation` control kind and a bounded complete-line JSON writer to `superloop-machine-output`. Compatibility: the new kind uses envelope schema 2 with caller-owned payload fields; existing kinds retain schema 1 and their bytes. The shared crate does not define a tool's observation vocabulary.

## [0.21.0] - 2026-12-15

### Added

- Select `superloop-file-publication` for staged file and batch publication with an explicit mode, link and replacement contract and an independent Git consumer. Compatibility: no prior shared contract exists for this crate.
- Select `superloop-machine-output` for machine JSON results and control records, with `ExitClass`, `EarlyExit`, `DebugArgs`, `emit_result`, diagnostic redaction and bounded panic publication. An independent Git consumer exercises it. Compatibility: no prior shared contract exists for this crate.
- Select `superloop-publication-selection` for pure path selection with `must_exist` presence, relocation-source collision diagnostics and `MustExistMissing` issues. An independent Git consumer exercises it. Compatibility: no prior shared contract exists for this crate.
- Select `superloop-byte-match` as a Git-consumable library with an independent consumer acceptance test. Its literal byte offsets, ASCII-letter boundary rule and non-overlapping accepted matches are specified in the package contract. Compatibility: no prior shared matcher contract exists.

### Changed

- Exercise the projected workspace and each independent Git consumer on Rust 1.90.0, matching the package manifests' minimum compiler version. Compatibility: shared release acceptance requires that toolchain in addition to nightly and stable.
- Remove unused `tracing` dependencies from `superloop-byte-match` and `superloop-test-support`. Compatibility: neither crate now brings `tracing` into a consumer's dependency closure; `superloop-execwrap` continues to use it for emitted events.

## [0.20.0] - 2026-12-11

### Added

- Prepare the first generated Git source distribution of `superloop-execwrap` and `superloop-test-support`: source-faithful crate trees, a projected Cargo workspace, public contracts, both licences and source provenance. On Linux, the shared release battery verifies the projected workspace on the selected nightly and current stable toolchains and two independent Git consumers on stable; Rust 1.90 and other Unix platforms remain unverified. Compatibility: no earlier shared release or compatibility promise exists; consumption begins with a pinned Git revision after publication, not a package registry.

[Unreleased]: https://github.com/coraxloop/superloop-tools-shared/compare/v0.38.1...HEAD
[0.38.1]: https://github.com/coraxloop/superloop-tools-shared/compare/v0.37.0...v0.38.1
[0.37.0]: https://github.com/coraxloop/superloop-tools-shared/compare/v0.35.0...v0.37.0
[0.35.0]: https://github.com/coraxloop/superloop-tools-shared/compare/v0.34.1...v0.35.0
[0.34.1]: https://github.com/coraxloop/superloop-tools-shared/compare/v0.24.0...v0.34.1
[0.24.0]: https://github.com/coraxloop/superloop-tools-shared/compare/v0.22.0...v0.24.0
[0.22.0]: https://github.com/coraxloop/superloop-tools-shared/compare/v0.21.0...v0.22.0
[0.21.0]: https://github.com/coraxloop/superloop-tools-shared/compare/v0.20.0...v0.21.0
[0.20.0]: https://github.com/coraxloop/superloop-tools-shared/releases/tag/v0.20.0
