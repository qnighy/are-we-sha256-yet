## npm CLI

- **Name:** npm CLI
- **Description:** The default package manager for Node.js
- **Version:** 10.x
- **Homepage:** https://www.npmjs.com/
- **Repository:** https://github.com/npm/cli
- **Issues:** https://github.com/npm/cli/issues
- **Estimated SHA-256 Support Status:** B: 🟢 Appears to be supported

## Summary issues and articles

No specific SHA-256 issues or documentation found.

## Individual issues

None at the moment.

## Notes

Based on manual testing, npm CLI properly handles SHA-256 Git repositories through its underlying Git implementation. The package manager correctly processes 64-character SHA-256 hashes and stores them in package-lock.json.

## Manual testing

Manual testing showed that npm 11.6.1 was able to install a package from a SHA-256 Git repository without errors, and package-lock.json contained the full SHA-256 commit hash.
