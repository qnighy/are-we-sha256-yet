## gitoxide

- **Name:** gitoxide
- **Description:** Pure Rust implementation of Git
- **Version:** gix 0.91.0 (gitoxide 0.62.0)
- **Homepage:** https://github.com/GitoxideLabs/gitoxide
- **Repository:** https://github.com/GitoxideLabs/gitoxide
- **Issues:** https://github.com/GitoxideLabs/gitoxide/issues
- **Estimated SHA-256 Support Status:** C: 🟡 Appears to be partially supported or feature-flagged

## Summary issues and articles

- [Sha 256 support · Issue #281 · GitoxideLabs/gitoxide](https://github.com/GitoxideLabs/gitoxide/issues/281) (closed 2026-07-22 and moved to the discussion below)
- [Sha 256 support · Discussion #2780 · GitoxideLabs/gitoxide](https://github.com/GitoxideLabs/gitoxide/discussions/2780): SHA-256 transition plan and checklist
- [allow sha256 only builds · PR #2651](https://github.com/GitoxideLabs/gitoxide/pull/2651)
- [gix: negotiate and adopt sha256 object format · PR #2642](https://github.com/GitoxideLabs/gitoxide/pull/2642)
- [Honor init.defaultObjectFormat and GIT_DEFAULT_HASH when initializing · PR #3087](https://github.com/GitoxideLabs/gitoxide/pull/3087)

## Individual issues

None at the moment.

## Notes

The `gix` crate now has a `sha256` Cargo feature ("Enable support for the SHA-256 hash throughout the `gix` stack"), which is not enabled by default (the default features enable only `sha1`). During 2026, SHA-256 support landed for many parts of the stack: SHA-256-only builds ([PR #2651](https://github.com/GitoxideLabs/gitoxide/pull/2651)), negotiating and adopting the remote's object format on clone/fetch ([PR #2642](https://github.com/GitoxideLabs/gitoxide/pull/2642)), and honoring `init.defaultObjectFormat` / `GIT_DEFAULT_HASH` on init ([PR #3087](https://github.com/GitoxideLabs/gitoxide/pull/3087), released in gix 0.91.0). The tracking checklist in [Discussion #2780](https://github.com/GitoxideLabs/gitoxide/discussions/2780) still has open items (e.g. remaining hardcoded SHA-1 call sites), so support is feature-flagged and incomplete.

Earlier foundation work has been completed, including removal of hash-type specific methods in favor of parametric usage of `git_hash::Kind` (commit [7dd2313](https://github.com/GitoxideLabs/gitoxide/commit/7dd2313d980fe7c058319ae66d313b3097e3ae5f)).
