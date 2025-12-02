## Tower

- **Name:** Tower
- **Description:** Git client for Mac and Windows
- **Homepage:** https://www.git-tower.com/
- **Estimated SHA-256 Support Status:** D: ❌ Appears to be unsupported

## Summary issues and articles

None found at the moment.

## Individual issues

None at the moment.

## Notes

Tower ships with its own bundled version of Git and uses this internally by default, rather than using libgit2 or relying solely on system Git. According to the [official Tower help documentation](https://www.git-tower.com/help/videos/learning-git-with-tower/installing-configuring-git), Tower comes with its own embedded Git executable for both macOS and Windows. This means Tower's SHA-256 support should match the bundled Git version's capabilities. However, Tower does not explicitly document support for SHA-256 object format, and pushing/pulling SHA-256 repositories to most remote hosting services will fail due to lack of remote support.
