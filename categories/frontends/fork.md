## Fork

- **Name:** Fork
- **Description:** Fast and friendly Git client for Mac and Windows
- **Homepage:** https://git-fork.com/
- **Estimated SHA-256 Support Status:** D: ❌ Appears to be unsupported

## Summary issues and articles

None found at the moment.

## Individual issues

None at the moment.

## Notes

Fork ships with its own bundled version of the official Git executable rather than using a library like libgit2 or JGit. According to [Fork's GitHub issue tracker](https://github.com/fork-dev/TrackerWin/issues/601) and documentation, Fork includes a dedicated Git binary that is automatically updated with Fork itself. All Git operations are executed via this native Git binary invoked as a subprocess. This means Fork's SHA-256 support should match the bundled Git version's capabilities. However, Fork does not explicitly mention SHA-256 repository support in its official release notes or documentation, and utility with SHA-256 is limited by the broader ecosystem's support, particularly remote hosting services.
