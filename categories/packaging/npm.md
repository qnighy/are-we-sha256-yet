## npm CLI

- **Name:** npm CLI
- **Description:** The default package manager for Node.js
- **Version:** 12.x
- **Homepage:** https://www.npmjs.com/
- **Repository:** https://github.com/npm/cli
- **Issues:** https://github.com/npm/cli/issues
- **Estimated SHA-256 Support Status:** B: 🟢 Appears to be supported

## Summary issues and articles

- [chore: explicit sha-1 and sha-256 git committish tests · PR #233 · npm/git](https://github.com/npm/git/pull/233) - Merged February 2026. Adds tests with SHA-256 commit hashes to `@npmcli/git`, the npm team's Git helper library used by npm CLI.
- [chore: explicit sha-1 and sha-256 git committish tests · PR #324 · npm/hosted-git-info](https://github.com/npm/hosted-git-info/pull/324) - Merged February 2026. Adds tests showing that `hosted-git-info` parses 64-character SHA-256 committishes.
- [chore: explicit sha1 / sha256 git committish tests · PR #220 · npm/npm-package-arg](https://github.com/npm/npm-package-arg/pull/220) - Merged February 2026. Adds SHA-1 and SHA-256 committish test cases to `npm-package-arg`.

## Individual issues

None at the moment.

## Notes

Based on manual testing, npm CLI properly handles SHA-256 Git repositories through its underlying Git implementation. The package manager correctly processes 64-character SHA-256 hashes and stores them in package-lock.json.

In February 2026, the npm team added explicit SHA-256 committish tests to several of npm CLI's Git-related libraries (`@npmcli/git`, `hosted-git-info`, `npm-package-arg`). These are test-only changes, but they suggest that the maintainers intend to keep SHA-256 commit hashes working.

## Manual testing

Manual testing showed that npm 11.6.1 was able to install a package from a SHA-256 Git repository without errors, and package-lock.json contained the full SHA-256 commit hash.
