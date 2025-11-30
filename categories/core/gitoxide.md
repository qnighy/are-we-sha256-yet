## gitoxide

- **Name:** gitoxide
- **Description:** Pure Rust implementation of Git
- **Version:** Latest (as of November 2025)
- **Homepage:** https://github.com/GitoxideLabs/gitoxide
- **Repository:** https://github.com/GitoxideLabs/gitoxide
- **Issues:** https://github.com/GitoxideLabs/gitoxide/issues
- **Estimated SHA-256 Support Status:** D: ❌ Appears to be unsupported or unknown

## Summary issues and articles

- [Sha 256 support · Issue #281 · GitoxideLabs/gitoxide](https://github.com/GitoxideLabs/gitoxide/issues/281)

## Individual issues

None at the moment.

## Notes

gitoxide does not currently support SHA-256 object hashes. Only SHA-1 is supported. Some foundation work has been completed, including removal of hash-type specific methods in favor of parametric usage of `git_hash::Kind` (commit [7dd2313](https://github.com/GitoxideLabs/gitoxide/commit/7dd2313d980fe7c058319ae66d313b3097e3ae5f)), but further work—including object parameterization, handling of different hash lengths, and packfile v3 support—is required to make SHA-256 a practical reality within gitoxide.
