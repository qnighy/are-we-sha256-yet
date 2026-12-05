## isomorphic-git

- **Name:** isomorphic-git
- **Description:** Pure JavaScript implementation of Git
- **Version:** 1.45.1
- **Homepage:** https://isomorphic-git.org/
- **Repository:** https://github.com/isomorphic-git/isomorphic-git
- **Issues:** https://github.com/isomorphic-git/isomorphic-git/issues
- **Estimated SHA-256 Support Status:** D: ❌ Appears to be unsupported

## Summary issues and articles

- [SHA-256 repositories: a plan, and a question on how you'd like it · Issue #2523](https://github.com/isomorphic-git/isomorphic-git/issues/2523): describes the current lack of support and proposes a series of PRs to add it

## Individual issues

- [fix: refuse SHA-256 repositories instead of corrupting them · PR #2527](https://github.com/isomorphic-git/isomorphic-git/pull/2527) (open)

## Notes

isomorphic-git primarily supports SHA-1, the default used by Git repositories. Native SHA-256 support as a primary hash algorithm does not appear to be officially present in isomorphic-git's published releases or documentation.

[Issue #2523](https://github.com/isomorphic-git/isomorphic-git/issues/2523) (2026-11) reports, with a confirming comment against 1.44.18, that isomorphic-git does not check `extensions.objectFormat`: reads on a SHA-256 repository fail with confusing errors (e.g. `NotFoundError` from `resolveRef`), and low-level writes such as `writeBlob`/`writeRef` corrupt the repository with SHA-1 objects and refs. A PR to refuse SHA-256 repositories with a clear error ([#2527](https://github.com/isomorphic-git/isomorphic-git/pull/2527)) is open, as is a proposed series to add actual support.
