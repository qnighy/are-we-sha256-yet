## git2-rs

- **Name:** git2-rs
- **Description:** Rust bindings for libgit2
- **Version:** 0.21.0
- **Bindings for:** libgit2
- **Homepage:** https://github.com/rust-lang/git2-rs
- **Repository:** https://github.com/rust-lang/git2-rs
- **Issues:** https://github.com/rust-lang/git2-rs/issues
- **Estimated SHA-256 Support Status:** C: 🟡 Appears to be partially supported or feature-flagged

## Summary issues and articles

- [SHA-256 repository support · libgit2/libgit2 · Discussion #5840](https://github.com/libgit2/libgit2/discussions/5840)
- [SHA-256 · Issue #1090 · rust-lang/git2-rs](https://github.com/rust-lang/git2-rs/issues/1090): Tracking request for SHA-256 support (closed after #1206 was merged).
- [feat(sys): experimental SHA256 OID support · PR #1201 · rust-lang/git2-rs](https://github.com/rust-lang/git2-rs/pull/1201): Adds the `unstable-sha256` Cargo feature to `libgit2-sys`, which links against libgit2 built with `EXPERIMENTAL_SHA256` (`libgit2-experimental`).
- [feat: unstable SHA256 support · PR #1206 · rust-lang/git2-rs](https://github.com/rust-lang/git2-rs/pull/1206): Adds the `ObjectFormat` API and SHA-256 support in the high-level `git2` crate behind the `unstable-sha256` Cargo feature; released in git2 0.21.0.
- [Stabilize SHA-256 support · Issue #1258 · rust-lang/git2-rs](https://github.com/rust-lang/git2-rs/issues/1258): Tracking issue for moving SHA-256 support out of the unstable feature once libgit2 stabilizes it.
- [feat!: bump to libgit2 2.0.0-rc.1 · PR #1363 · rust-lang/git2-rs](https://github.com/rust-lang/git2-rs/pull/1363): Merged into the main branch (unreleased as of 2026-12-05). According to the [CHANGELOG](https://github.com/rust-lang/git2-rs/blob/main/CHANGELOG.md), "SHA-256 support is no longer experimental" and the `unstable-sha256` feature is removed.

## Individual issues

- [Upstream libgit2 builtin sha256 may have race condition · Issue #1255 · rust-lang/git2-rs](https://github.com/rust-lang/git2-rs/issues/1255): Intermittent SHA-256 hash mismatches in multi-threaded tests with libgit2's builtin SHA-256 implementation (open).
- [git2-rs unable to find libgit2 built with `-DEXPERIMENTAL_SHA256=ON` · Issue #1275 · rust-lang/git2-rs](https://github.com/rust-lang/git2-rs/issues/1275): Build failure when linking against a system libgit2 built with the experimental SHA-256 flag (closed).
- [Safe git2-rs APIs hand libgit2 an `Oid` of another hash type, whose loose backend formats it out of bounds · Issue #1356 · rust-lang/git2-rs](https://github.com/rust-lang/git2-rs/issues/1356): Passing a SHA-256 `Oid` to a SHA-1 repository (or vice versa) via safe APIs causes out-of-bounds memory access (open; fix proposed in [PR #1357](https://github.com/rust-lang/git2-rs/pull/1357)).

## Notes

As git2-rs is a Rust binding for libgit2, its SHA-256 support depends on the underlying libgit2 library. Since libgit2 has experimental SHA-256 support behind the `EXPERIMENTAL_SHA256` build-time feature flag, git2-rs can support SHA-256 repositories when built against a version of libgit2 compiled with this flag enabled.

Since git2 0.21.0, git2-rs exposes this through the `unstable-sha256` Cargo feature (e.g. `RepositoryInitOptions::object_format()`, `Repository::object_format()`, and `*_ext` variants of OID-related APIs taking an `ObjectFormat`). The feature carries no stability guarantees.

On the main branch (not yet released as of 2026-12-05), git2-rs has moved to libgit2 2.0.0-rc.1 and SHA-256 support is no longer behind a feature flag ([PR #1363](https://github.com/rust-lang/git2-rs/pull/1363)). The status may be upgraded once this is released.
