## SourceTree

- **Name:** SourceTree
- **Description:** Free Git GUI for Windows and Mac by Atlassian
- **Homepage:** https://www.sourcetreeapp.com/
- **Estimated SHA-256 Support Status:** B: 🟢 Appears to be supported

## Summary issues and articles

None found at the moment.

## Individual issues

None at the moment.

## Notes

SourceTree uses the official Git implementation bundled as an executable with the app ("Embedded Git"). According to [Atlassian's support documentation](https://support.atlassian.com/sourcetree/kb/using-embedded-git-or-system-git-in-sourcetree/), SourceTree ships with the standard open-source Git binary (git.exe on Windows), not a library like libgit2. Users can also configure SourceTree to use system Git instead. While the bundled Git may have SHA-256 support capabilities, there is insufficient information to determine if SourceTree properly handles SHA-256 repositories in its UI and functionality.

## Manual testing

Manual testing showed that SourceTree 3.4.26 for Windows was able to:

- clone a SHA-256 Git repository,
- display commit history with full SHA-256 hashes,
- and commit new changes without errors or issues.
