## Sublime Merge

- **Name:** Sublime Merge
- **Description:** Git client from the makers of Sublime Text
- **Homepage:** https://www.sublimemerge.com/
- **Estimated SHA-256 Support Status:** A: ✅ Support has been officially declared

## Summary issues and articles

None found at the moment.

## Individual issues

- [Sublime Merge - SHA-256 Repos - Index Build Failure](https://github.com/sublimehq/sublime_merge/issues/2075)
- [Invalid/No signature due to SHA-256 hashing · Issue #2225](https://github.com/sublimehq/sublime_merge/issues/2225) (GPG signatures on commits in a SHA-256 repository shown as missing/invalid in stable build 2136; acknowledged by Sublime HQ, to be fixed in the next build)

## Notes

Sublime Merge added support for SHA-256 repositories in dev build 2115 (November 2025); the first stable build with it is build 2121 (December 2025), per the [stable changelog](https://www.sublimemerge.com/download). Prior builds had index build failures when attempting to open SHA-256 repositories. As of build 2136, commit signature verification does not work correctly in SHA-256 repositories (issue #2225).
