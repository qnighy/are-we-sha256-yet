## SourceTree

- **Name:** SourceTree
- **Description:** Free Git GUI for Windows and Mac by Atlassian
- **Homepage:** https://www.sourcetreeapp.com/
- **Estimated SHA-256 Support Status:** D: ❌ Appears to be unsupported

## Summary issues and articles

None found at the moment.

## Individual issues

None at the moment.

## Notes

SourceTree uses the official Git implementation bundled as an executable with the app ("Embedded Git"). According to [Atlassian's support documentation](https://support.atlassian.com/sourcetree/kb/using-embedded-git-or-system-git-in-sourcetree/), SourceTree ships with the standard open-source Git binary (git.exe on Windows), not a library like libgit2. Users can also configure SourceTree to use system Git instead. While the bundled Git should support SHA-256 repositories since Git version 2.29, SourceTree does not explicitly document support for SHA-256 repositories. Additionally, most remote hosting services do not yet support SHA-256 repositories, limiting practical utility.
