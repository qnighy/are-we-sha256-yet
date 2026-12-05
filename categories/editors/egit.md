## Eclipse EGit

- **Name:** Eclipse EGit
- **Description:** Git integration for Eclipse IDE
- **Version:** 7.1+
- **Homepage:** https://www.eclipse.org/egit/
- **Repository:** https://git.eclipse.org/c/egit/egit.git/
- **Issues:** https://bugs.eclipse.org/bugs/
- **Estimated SHA-256 Support Status:** D: ❌ Appears to be unsupported

## Summary issues and articles

None found at the moment.

## Individual issues

- [Cannot use SHA256 git repository #212](https://github.com/eclipse-egit/egit/issues/212) (opened 2026-09-23, open): Reported with EGit 7.6.0 (in the standalone "Minimal EGit" app), which cannot interact with a SHA-256 repository; the log shows `java.io.IOException: Cannot read file ...\.git\packed-refs` thrown from JGit's `RefDirectory`. References JGit issue [JGit unable to read sha256 IDs #73](https://github.com/eclipse-jgit/jgit/issues/73).

## Notes

EGit is built on top of JGit, which currently has limited SHA-256 support. The [Eclipse project page](https://projects.eclipse.org/projects/technology.egit) states: "The EGit project is implementing Eclipse tooling for the JGit Java implementation of Git." SHA-256 support in EGit depends on JGit implementation.

As of late 2026, JGit has started preparatory refactoring towards multiple hash formats (e.g. [change 1260944 "ObjectFormat: enum to support different hashes"](https://eclipse.gerrithub.io/c/eclipse-jgit/jgit/+/1260944), merged 2026-11-20), but no JGit release supporting SHA-256 repositories was found, and EGit itself has no SHA-256 work beyond the open bug report above.
