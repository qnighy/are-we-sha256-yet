## pygit2

- **Name:** pygit2
- **Description:** Python bindings for libgit2
- **Version:** 1.21.0
- **Bindings for:** libgit2
- **Homepage:** https://www.pygit2.org/
- **Repository:** https://github.com/libgit2/pygit2
- **Issues:** https://github.com/libgit2/pygit2/issues
- **Estimated SHA-256 Support Status:** C: 🟡 Appears to be partially supported or feature-flagged

## Summary issues and articles

- [Support for sha256 object identifiers? · Issue #1411 · libgit2/pygit2](https://github.com/libgit2/pygit2/issues/1411): Feature request for SHA-256 support (open, no maintainer response as of 2026-12-05).

## Individual issues

None at the moment.

## Notes

As pygit2 is a binding for libgit2, its SHA-256 support depends on the underlying libgit2 library. Since libgit2 has experimental SHA-256 support behind the `EXPERIMENTAL_SHA256` build-time feature flag, pygit2 can support SHA-256 repositories when built against a version of libgit2 compiled with this flag enabled.

The release notes for pygit2 1.20.0 to 1.21.0 do not mention SHA-256, and the official wheels bundle a regular libgit2 1.9.x build (1.21.0 uses libgit2 1.9.7).
