## NodeGit

- **Name:** NodeGit
- **Description:** Node.js bindings for libgit2
- **Version:** 0.28.0
- **Bindings for:** libgit2
- **Homepage:** https://www.nodegit.org/
- **Repository:** https://github.com/nodegit/nodegit
- **Issues:** https://github.com/nodegit/nodegit/issues
- **Estimated SHA-256 Support Status:** C: 🟡 Appears to be partially supported or feature-flagged

## Summary issues and articles

- [SHA-256 repository support · libgit2/libgit2 · Discussion #5840](https://github.com/libgit2/libgit2/discussions/5840)

## Individual issues

None at the moment.

## Notes

As NodeGit is a Node.js binding for libgit2, its SHA-256 support depends on the underlying libgit2 library. Since libgit2 has experimental SHA-256 support behind the `EXPERIMENTAL_SHA256` build-time feature flag, NodeGit can support SHA-256 repositories when built against a version of libgit2 compiled with this flag enabled.
