## Gitea

- **Name:** Gitea
- **Description:** A painless self-hosted Git service
- **Version:** 1.22.x
- **Homepage:** https://gitea.io/
- **Repository:** https://github.com/go-gitea/gitea
- **Issues:** https://github.com/go-gitea/gitea/issues
- **Estimated SHA-256 Support Status:** C: 🟡 Appears to be partially supported or feature-flagged

## Summary issues and articles

- [#33717 "Push and create" doesn't work with SHA-256 git repository](https://github.com/go-gitea/gitea/issues/33717)
- [#35242 Fix UI routing for 64-character commit hashes in pull requests](https://github.com/go-gitea/gitea/issues/35242) (closed, fixed in 1.24.5)

## Individual issues

None at the moment.

## Notes

Gitea has partial support for SHA-256 Git repositories. The core functionality works and most UI issues have been fixed (e.g., #35242 fixed in 1.24.5). However, there remains at least one known bug: push mirroring doesn't preserve SHA-256 object format when using ENABLE_PUSH_CREATE_USER or ENABLE_PUSH_CREATE_ORG options (#33717). Users can create and use SHA-256 repositories, but may encounter issues with push mirroring.
