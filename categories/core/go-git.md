## go-git

- **Name:** go-git
- **Description:** Pure Go implementation of Git
- **Version:** Latest (as of November 2025)
- **Homepage:** https://go-git.github.io/go-git/
- **Repository:** https://github.com/go-git/go-git
- **Issues:** https://github.com/go-git/go-git/issues
- **Estimated SHA-256 Support Status:** C: 🟡 Appears to be partially supported or feature-flagged

## Summary issues and articles

- [Support for SHA256 · Issue #706 · go-git/go-git](https://github.com/go-git/go-git/issues/706)
- [cmd/go: support fetching git repos with sha256 hashes #68359](https://github.com/golang/go/issues/68359)

## Individual issues

None at the moment.

## Notes

There is active development work to implement SHA-256 support in go-git, targeted for v6.0.0. Several PRs have been merged including [PR #1527](https://github.com/go-git/go-git/pull/1527) for concurrent SHA1/SHA256 object representation, [PR #1667](https://github.com/go-git/go-git/pull/1667) for Init/Open operations, and [PR #1678](https://github.com/go-git/go-git/pull/1678) for PlainInit/PlainOpen.

However, this feature is still maturing and may face blockers awaiting full upstream support. Local operations in a SHA-256 initialized repo work, but remote operations and module support may hit limitations, especially with proxy servers and hosting providers that do not fully support SHA-256 format repos.
