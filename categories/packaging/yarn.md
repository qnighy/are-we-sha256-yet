## Yarn

- **Name:** Yarn
- **Description:** Fast, reliable, and secure dependency management for JavaScript
- **Version:** 4.x (Berry), 1.x (Classic)
- **Homepage:** https://yarnpkg.com/
- **Repository:** https://github.com/yarnpkg/berry
- **Issues:** https://github.com/yarnpkg/berry/issues
- **Estimated SHA-256 Support Status:** D: ❌ Appears to be unsupported

## Summary issues and articles

No specific SHA-256 issues or documentation found.

## Individual issues

None at the moment.

## Notes

Based on manual testing, Yarn does not currently support SHA-256 Git repositories. Both modern (Berry/4.x) and classic (1.x) versions fail when attempting to install dependencies from SHA-256 repositories. Yarn appears to have hardcoded assumptions about SHA-1 hash lengths or does not properly handle the longer SHA-256 hashes.

## Manual testing

Manual testing showed that Yarn 4.12.0 failed to install a package from a SHA-256 Git repository with an error `Unknown head ("HEAD")`.

Manual testing showed that Yarn 1.22.22 failed to install a package from a SHA-256 Git repository with an error ` Couldn't find match for "e581cfb5376420a577cc3a4bee199960442abbc3ec1b706a0d5d1c497e96a2f0" in "refs/heads/main" for "ssh://git@gitlab.com/qnighy/npm-sha256-repo-test.git".`
