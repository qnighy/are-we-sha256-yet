## JGit

- **Name:** JGit
- **Description:** Pure Java implementation of Git
- **Version:** Latest (as of November 2025)
- **Homepage:** https://eclipse.dev/jgit/
- **Repository:** https://github.com/eclipse-jgit/jgit
- **Issues:** https://github.com/eclipse-jgit/jgit/issues
- **Estimated SHA-256 Support Status:** D: ❌ Appears to be unsupported or unknown

## Summary issues and articles

- [JGit unable to read sha256 IDs · Issue #73 · eclipse-jgit/jgit](https://github.com/eclipse-jgit/jgit/issues/73)
- [Does Gerrit support SHA-256 git repositories? - Google Groups](https://groups.google.com/g/repo-discuss/c/RIZ5lW_2deU)

## Individual issues

None at the moment.

## Notes

JGit does not currently support repositories using SHA-256 for object IDs. The internal object model is still based on SHA-1, and attempting to work with SHA-256 repositories results in errors such as InvalidObjectIdException. While there is some limited abstraction that could potentially support SHA-256 in the future, full repository support for SHA-256 object IDs is not yet implemented.
