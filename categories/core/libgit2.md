## libgit2

- **Name:** libgit2
- **Description:** .The most popular, de facto standard Git library.
- **Version:** 1.9.7 (stable); v2.0.0-rc.1 (pre-release)
- **Homepage:** https://libgit2.org/
- **Repository:** https://github.com/libgit2/libgit2
- **Issues:** https://github.com/libgit2/libgit2/issues
- **Estimated SHA-256 Support Status:** C: 🟡 Appears to be partially supported or feature-flagged

## Summary issues and articles

- [Advanced Options in libgit2/README.md at v1.9.1 · libgit2/libgit2](https://github.com/libgit2/libgit2/blob/v1.9.1/README.md#advanced-options)
- [SHA-256 repository support · libgit2/libgit2 · Discussion #5840](https://github.com/libgit2/libgit2/discussions/5840)
- [sha256: it's what's for breakfast · PR #7261](https://github.com/libgit2/libgit2/pull/7261): makes SHA-256 support on by default on the main branch (commit [605f34a019dbb6f0e4a1760df44a5ebe82abcdc0](https://github.com/libgit2/libgit2/commit/605f34a019dbb6f0e4a1760df44a5ebe82abcdc0))

## Individual issues

None at the moment.

## Notes

Currently, libgit2 has experimental support for SHA-256 repositories behind a build-time feature flag (`EXPERIMENTAL_SHA256`). This feature is not enabled by default, and users need to explicitly enable it when building libgit2. Enabling it is an API/ABI-incompatible change, which is why it remains gated as "experimental".

SHA-256 support is planned to move to "supported" status in libgit2 v2.0. In August 2026, [PR #7261](https://github.com/libgit2/libgit2/pull/7261) made SHA-256 support on by default on the main branch, and the `EXPERIMENTAL_SHA256` option is gone in v2.0.0-rc.1 (2026-10-14; its README still calls SHA-256 support "experimental"). However, as of December 2026 v2.0 is only a release candidate, and the latest stable release (v1.9.7, August 2026) keeps SHA-256 experimental and off-by-default. This continues to be a key ecosystem blocker until v2.0 is released and adopted by bindings.

libgit2 backs a broad range of Git-related software through bindings, such as pygit2 and NodeGit. See the `bindings` category for more details.
