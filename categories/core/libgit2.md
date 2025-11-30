## libgit2

- **Name:** libgit2
- **Description:** .The most popular, de facto standard Git library.
- **Version:** 1.9.1
- **Homepage:** https://libgit2.org/
- **Repository:** https://github.com/libgit2/libgit2
- **Issues:** https://github.com/libgit2/libgit2/issues
- **Estimated SHA-256 Support Status:** C: 🟡 Appears to be partially supported or feature-flagged

## Summary issues and articles

- [Advanced Options in libgit2/README.md at v1.9.1 · libgit2/libgit2](https://github.com/libgit2/libgit2/blob/v1.9.1/README.md#advanced-options)
- [SHA-256 repository support · libgit2/libgit2 · Discussion #5840](https://github.com/libgit2/libgit2/discussions/5840)

## Individual issues

None at the moment.

## Notes

Currently, libgit2 has experimental support for SHA-256 repositories behind a build-time feature flag (`EXPERIMENTAL_SHA256`). This feature is not enabled by default, and users need to explicitly enable it when building libgit2.

libgit2 backs a broad range of Git-related software through bindings, such as pygit2 and NodeGit. See the `bindings` category for more details.
