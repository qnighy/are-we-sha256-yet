## Cargo

- **Name:** Cargo
- **Description:** The Rust package manager
- **Version:** 1.x
- **Homepage:** https://doc.rust-lang.org/cargo/
- **Repository:** https://github.com/rust-lang/cargo
- **Issues:** https://github.com/rust-lang/cargo/issues
- **Estimated SHA-256 Support Status:** D: ❌ Appears to be unsupported

## Summary issues and articles

- [Cargo install --git fails with repo using sha256 object format · Issue #14942 · rust-lang/cargo](https://github.com/rust-lang/cargo/issues/14942) - Open issue from December 2024 showing that Cargo fails when trying to install from SHA-256 repositories. The issue demonstrates failures with both libgit2 backend and gitoxide backend (`-Zgitoxide`). Marked as "S-blocked-external" indicating it's blocked on external dependencies.

## Individual issues

None at the moment.

## Notes

Cargo currently does not support SHA-256 repositories. By default, it uses libgit2 for Git operations, which has only experimental SHA-256 support. Even with the experimental gitoxide backend (enabled with `-Zgitoxide`), Cargo still fails when attempting to work with SHA-256 repositories. The issue is marked as blocked on external dependencies, likely waiting for full SHA-256 support in both libgit2 and gitoxide.
