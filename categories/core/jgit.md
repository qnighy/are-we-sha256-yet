## JGit

- **Name:** JGit
- **Description:** Pure Java implementation of Git
- **Version:** 8.0.0.202612020050-r
- **Homepage:** https://eclipse.dev/jgit/
- **Repository:** https://github.com/eclipse-jgit/jgit
- **Issues:** https://github.com/eclipse-jgit/jgit/issues
- **Estimated SHA-256 Support Status:** D: ❌ Appears to be unsupported

## Summary issues and articles

- [JGit unable to read sha256 IDs · Issue #73 · eclipse-jgit/jgit](https://github.com/eclipse-jgit/jgit/issues/73)
- [Does Gerrit support SHA-256 git repositories? - Google Groups](https://groups.google.com/g/repo-discuss/c/RIZ5lW_2deU)

## Individual issues

- [ObjectFormat: enum to support different hashes · Change 1260944](https://eclipse.gerrithub.io/c/eclipse-jgit/jgit/+/1260944) (merged; commit [bae5784c7610cc69fbae055a3566ca23d9ed79da](https://github.com/eclipse-jgit/jgit/commit/bae5784c7610cc69fbae055a3566ca23d9ed79da))
- [feat: support for sha256 object format has been added · Change 1252947](https://eclipse.gerrithub.io/c/eclipse-jgit/jgit/+/1252947) (open)
- [MidxMetadataReader: Support SHA256 midx · Change 1262096](https://eclipse.gerrithub.io/c/eclipse-jgit/jgit/+/1262096) (open)

## Notes

JGit does not currently support repositories using SHA-256 for object IDs. The internal object model is still based on SHA-1, and attempting to work with SHA-256 repositories results in errors such as InvalidObjectIdException. While there is some limited abstraction that could potentially support SHA-256 in the future, full repository support for SHA-256 object IDs is not yet implemented.

As of December 2026, groundwork has started: an `ObjectFormat` abstraction for hash-specific constants and methods was merged in November 2026 (included in JGit 8.0.0), and further changes toward SHA-256 (e.g. multi-pack-index support) are under review on GerritHub. [Issue #73](https://github.com/eclipse-jgit/jgit/issues/73) remains open, with users reporting that the lack of support affects downstream tools such as EGit, OpenGrok and Apache NetBeans.
