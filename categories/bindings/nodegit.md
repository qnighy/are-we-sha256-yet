## NodeGit

- **Name:** NodeGit
- **Description:** Node.js bindings for libgit2
- **Version:** 0.27.0 (latest prerelease: 0.28.0-alpha.38)
- **Bindings for:** libgit2
- **Homepage:** https://www.nodegit.org/
- **Repository:** https://github.com/nodegit/nodegit
- **Issues:** https://github.com/nodegit/nodegit/issues
- **Estimated SHA-256 Support Status:** D: ❌ Appears to be unsupported

## Summary issues and articles

- [SHA-256 repository support · libgit2/libgit2 · Discussion #5840](https://github.com/libgit2/libgit2/discussions/5840)
- [Note that NodeGit is no longer maintained (commit 4ba82fb96f819fbbdc25a344cc623609c3251fda)](https://github.com/nodegit/nodegit/commit/4ba82fb96f819fbbdc25a344cc623609c3251fda): The README now states "NodeGit is no longer maintained. No further releases, bug fixes, or security updates are planned" (2026-11-11). The repository has since been archived.

## Individual issues

None at the moment.

## Notes

As NodeGit is a Node.js binding for libgit2, its SHA-256 support depends on the underlying libgit2 library. Since libgit2 has experimental SHA-256 support behind the `EXPERIMENTAL_SHA256` build-time feature flag, NodeGit could in principle support SHA-256 repositories when built against a version of libgit2 compiled with this flag enabled, but no SHA-256-specific support exists in NodeGit, and its bundled libgit2 build configuration does not enable `GIT_EXPERIMENTAL_SHA256`.

As of November 2026, NodeGit is no longer maintained and its repository is archived, so SHA-256 support is not expected to be added.
