## git2-rs

- **Name:** git2-rs
- **Description:** Rust bindings for libgit2
- **Version:** 0.19.0
- **Bindings for:** libgit2
- **Homepage:** https://github.com/rust-lang/git2-rs
- **Repository:** https://github.com/rust-lang/git2-rs
- **Issues:** https://github.com/rust-lang/git2-rs/issues
- **Estimated SHA-256 Support Status:** C: 🟡 Appears to be partially supported or feature-flagged

## Summary issues and articles

- [SHA-256 repository support · libgit2/libgit2 · Discussion #5840](https://github.com/libgit2/libgit2/discussions/5840)

## Individual issues

None at the moment.

## Notes

As git2-rs is a Rust binding for libgit2, its SHA-256 support depends on the underlying libgit2 library. Since libgit2 has experimental SHA-256 support behind the `EXPERIMENTAL_SHA256` build-time feature flag, git2-rs can support SHA-256 repositories when built against a version of libgit2 compiled with this flag enabled.
