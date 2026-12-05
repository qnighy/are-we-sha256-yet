## Cargo

- **Name:** Cargo
- **Description:** The Rust package manager
- **Version:** 1.x
- **Homepage:** https://doc.rust-lang.org/cargo/
- **Repository:** https://github.com/rust-lang/cargo
- **Issues:** https://github.com/rust-lang/cargo/issues
- **Estimated SHA-256 Support Status:** D: ❌ Appears to be unsupported

## Summary issues and articles

- [Cargo install --git fails with repo using sha256 object format · Issue #14942 · rust-lang/cargo](https://github.com/rust-lang/cargo/issues/14942) - Open issue from December 2024 showing that Cargo fails when trying to install from SHA-256 repositories. The issue demonstrates failures with both libgit2 backend and gitoxide backend (`-Zgitoxide`). Marked as "S-blocked-external" indicating it's blocked on external dependencies. The issue has since been retitled "Support SHA256 Git repositories" and carries a per-backend status tracker. Comments report further affected features beyond `cargo install --git`: `.gitignore`-based file exclusion in `cargo publish` (Cargo reports "no (git) VCS found") and the commit hash recorded in `.cargo_vcs_info.json`.
- [feat(git): SHA256 repository support · PR #16939 · rust-lang/cargo](https://github.com/rust-lang/cargo/pull/16939) - Open draft PR (April 2026) wiring libgit2's experimental SHA-256 support into Cargo, gated behind the unstable `-Zgit=sha256` flag. It is blocked on libgit2/git2-rs releases and on the fact that it would require Cargo to always vendor libgit2.
- [Migrate to CLI git checkout · Issue #17758 · rust-lang/cargo](https://github.com/rust-lang/cargo/issues/17758) - Open issue (November 2026) proposing to do checkouts with the Git CLI instead of libgit2, citing SHA-256 repository support (which needs checkout support in addition to fetch) as one motivation.

## Individual issues

None at the moment.

## Notes

Cargo currently does not support SHA-256 repositories. By default, it uses libgit2 for Git operations, which has only experimental SHA-256 support. Even with the experimental gitoxide backend (enabled with `-Zgitoxide`), Cargo still fails when attempting to work with SHA-256 repositories. The issue is marked as blocked on external dependencies, likely waiting for full SHA-256 support in both libgit2 and gitoxide.

As of December 2026, SHA-256 support has not landed in Cargo. The libgit2 integration exists only as the draft PR #16939 behind `-Zgit=sha256`; gitoxide integration is still work in progress; and although Cargo can fetch with the Git CLI, local checkouts still go through libgit2, so the CLI path does not help yet (see #17758).
