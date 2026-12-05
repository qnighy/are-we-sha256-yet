## Gogs

- **Name:** Gogs
- **Description:** A painless self-hosted Git service
- **Version:** 0.14.x
- **Homepage:** https://gogs.io/
- **Repository:** https://github.com/gogs/gogs
- **Issues:** https://github.com/gogs/gogs/issues
- **Estimated SHA-256 Support Status:** D: ❌ Appears to be unsupported

## Summary issues and articles

- [gogs/git-module#138 [feature request] Add sha256 object format support](https://github.com/gogs/git-module/issues/138) (open)
- [#8496 git, database: support SHA-256 repositories](https://github.com/gogs/gogs/pull/8496) (merged 2026-11-13 into `main` after v0.14.4; listed under "0.15.0+dev" in the [CHANGELOG](https://github.com/gogs/gogs/blob/main/CHANGELOG.md))

## Individual issues

None at the moment.

## Notes

The latest release, v0.14.4 (2026-11-12), does not support SHA-256 repositories: SHA-256 support was only added afterwards by #8496, whose description lists the SHA-1 assumptions it removes (e.g., tree listings assuming 40-character IDs, a SHA-1-only all-zeros ID in push hooks, routes and Markdown links accepting only 40-character IDs, and database columns that had to be widened to `VARCHAR(64)`). #8496 adds an object format choice when creating a repository (web form and `object_format` in the API) and is expected to ship in the next release (0.15.0). The status should be revisited once that release is out.
