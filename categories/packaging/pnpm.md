## pnpm

- **Name:** pnpm
- **Description:** Fast, disk space efficient package manager for JavaScript
- **Version:** 9.x
- **Homepage:** https://pnpm.io/
- **Repository:** https://github.com/pnpm/pnpm
- **Issues:** https://github.com/pnpm/pnpm/issues
- **Estimated SHA-256 Support Status:** B: 🟢 Appears to be supported

## Summary issues and articles

No specific SHA-256 issues or documentation found.

## Individual issues

None at the moment.

## Notes

Based on manual testing, pnpm properly handles SHA-256 Git repositories through its underlying Git implementation. The package manager correctly processes 64-character SHA-256 hashes and stores them in pnpm-lock.yaml.

## Manual testing

Manual testing showed that pnpm 10.16.1 was able to install a package from a SHA-256 Git repository without errors, and pnpm-lock.yaml contained the full SHA-256 commit hash.
