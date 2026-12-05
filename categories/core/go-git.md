## go-git

- **Name:** go-git
- **Description:** Pure Go implementation of Git
- **Version:** v5.19.4 (stable); v6.0.0-beta.2 (pre-release)
- **Homepage:** https://go-git.github.io/go-git/
- **Repository:** https://github.com/go-git/go-git
- **Issues:** https://github.com/go-git/go-git/issues
- **Estimated SHA-256 Support Status:** C: 🟡 Appears to be partially supported or feature-flagged

## Summary issues and articles

- [Support for SHA256 · Issue #706 · go-git/go-git](https://github.com/go-git/go-git/issues/706)
- [cmd/go: support fetching git repos with sha256 hashes #68359](https://github.com/golang/go/issues/68359)
- [Release v6.0.0-alpha.1 · go-git/go-git](https://github.com/go-git/go-git/releases/tag/v6.0.0-alpha.1): "Open, initialize, and clone SHA-256 repositories"

## Individual issues

- [sha256: Add support for `compatObjectFormat` · Issue #1863](https://github.com/go-git/go-git/issues/1863) (open)

## Notes

There is active development work to implement SHA-256 support in go-git, targeted for v6.0.0. Several PRs have been merged including [PR #1527](https://github.com/go-git/go-git/pull/1527) for concurrent SHA1/SHA256 object representation, [PR #1667](https://github.com/go-git/go-git/pull/1667) for Init/Open operations, and [PR #1678](https://github.com/go-git/go-git/pull/1678) for PlainInit/PlainOpen.

Further PRs added cloning ([PR #1825](https://github.com/go-git/go-git/pull/1825)), submodules ([PR #1979](https://github.com/go-git/go-git/pull/1979)) and push fixes ([PR #2675](https://github.com/go-git/go-git/pull/2675)) for SHA-256 repositories. The v6.0.0-alpha.1 release notes (2026-04-01) list SHA-256 repository support, and [#706](https://github.com/go-git/go-git/issues/706) was closed as implemented on 2026-12-02. However, as of December 2026 SHA-256 support is only available in v6 pre-releases (latest v6.0.0-beta.2); the stable v5 line does not support it. `compatObjectFormat` is not supported yet ([#1863](https://github.com/go-git/go-git/issues/1863)).

This feature is still maturing and may face blockers awaiting full upstream support. Local operations in a SHA-256 initialized repo work, but remote operations and module support may hit limitations, especially with proxy servers and hosting providers that do not fully support SHA-256 format repos.
