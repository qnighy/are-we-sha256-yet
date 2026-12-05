## Fork

- **Name:** Fork
- **Description:** Fast and friendly Git client for Mac and Windows
- **Homepage:** https://git-fork.com/
- **Estimated SHA-256 Support Status:** D: ❌ Appears to be unsupported

## Summary issues and articles

None found at the moment.

## Individual issues

- [SHA256 repositories are not supported · Issue #2709 · fork-dev/Tracker](https://github.com/fork-dev/Tracker/issues/2709) (macOS; a [comment](https://github.com/fork-dev/Tracker/issues/2709#issuecomment-6266310943) reports the same failure on Windows)
- [[Feature Request] Add SHA-256 support · Issue #2725 · fork-dev/TrackerWin](https://github.com/fork-dev/TrackerWin/issues/2725)

## Notes

Fork ships with its own bundled version of the official Git executable rather than using a library like libgit2 or JGit. According to [Fork's GitHub issue tracker](https://github.com/fork-dev/TrackerWin/issues/601) and documentation, Fork includes a dedicated Git binary that is automatically updated with Fork itself. All Git operations are executed via this native Git binary invoked as a subprocess. While the bundled Git may have SHA-256 support capabilities, Fork itself fails to open SHA-256 repositories: users report that opening one fails with an `OID length must be 40` error while reading refs (reproduced with Fork 2.72.0 on macOS per [this comment](https://github.com/fork-dev/Tracker/issues/2709#issuecomment-7305271001), and also reported on Windows), even though the Git CLI handles the same repository normally.
