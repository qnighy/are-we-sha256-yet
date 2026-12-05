## Gitea

- **Name:** Gitea
- **Description:** A painless self-hosted Git service
- **Version:** 28.x
- **Homepage:** https://gitea.io/
- **Repository:** https://github.com/go-gitea/gitea
- **Issues:** https://github.com/go-gitea/gitea/issues
- **Estimated SHA-256 Support Status:** C: 🟡 Appears to be partially supported or feature-flagged

## Summary issues and articles

- [#33717 "Push and create" doesn't work with SHA-256 git repository](https://github.com/go-gitea/gitea/issues/33717)
- [#35242 Fix UI routing for 64-character commit hashes in pull requests](https://github.com/go-gitea/gitea/issues/35242) (closed, fixed in 1.24.5)
- [#38877 enhance(repo): add default object format setting](https://github.com/go-gitea/gitea/pull/38877) (merged, released in v28.0.0): adds `[repository] DEFAULT_OBJECT_FORMAT` to make `sha1` or `sha256` the default for new repositories (requested in [#38854](https://github.com/go-gitea/gitea/issues/38854))
- [#39339 Gitea migration clears valid SHA-256 pull-request commit IDs](https://github.com/go-gitea/gitea/issues/39339) (closed, fixed by [#39343](https://github.com/go-gitea/gitea/pull/39343) in v28.0.0)
- [#39487 refactor!: remove go-git backend](https://github.com/go-gitea/gitea/pull/39487) (merged, milestone 29.0.0): removes the go-git backend, which "lacks SHA-256 support"; gogit builds were already dropped from stable releases in v28.0.0 ([#39324](https://github.com/go-gitea/gitea/pull/39324))
- [#39570 enhance: improve sha256 repo support](https://github.com/go-gitea/gitea/pull/39570) (open PR): adds the `hash-algorithm` API used by `actions/checkout`, fixes bundle downloads of SHA-256 repositories, and makes push-to-create follow `DEFAULT_OBJECT_FORMAT` (addresses #33717)

## Individual issues

None at the moment.

## Notes

Gitea has partial support for SHA-256 Git repositories. The core functionality works and most UI issues have been fixed (e.g., #35242 fixed in 1.24.5). However, there remains at least one known bug: push mirroring doesn't preserve SHA-256 object format when using ENABLE_PUSH_CREATE_USER or ENABLE_PUSH_CREATE_ORG options (#33717). Users can create and use SHA-256 repositories, but may encounter issues with push mirroring.

Since v28.0.0, administrators can make SHA-256 the default for new repositories with `[repository] DEFAULT_OBJECT_FORMAT` (#38877). The go-git ("gogit") build variant, which lacks SHA-256 support (e.g., [#38503](https://github.com/go-gitea/gitea/issues/38503) was caused by it), is no longer shipped in stable releases since v28.0.0 and is removed for 29.0.0 (#39324, #39487). As of December 2026, #39570 (open) aims to fix remaining gaps such as push-to-create (#33717), bundle downloads, and the `hash-algorithm` API endpoint used by `actions/checkout`.
