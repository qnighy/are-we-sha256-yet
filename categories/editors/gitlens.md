## GitLens

- **Name:** GitLens
- **Description:** VS Code extension for enhanced Git capabilities
- **Version:** 15+
- **Homepage:** https://gitlens.amod.io/
- **Repository:** https://github.com/gitkraken/vscode-gitlens
- **Issues:** https://github.com/gitkraken/vscode-gitlens/issues
- **Estimated SHA-256 Support Status:** U: 🔍 Unknown status

## Summary issues and articles

- [GitLens 19.4.0 changelog](https://github.com/gitkraken/vscode-gitlens/releases/tag/v19.4.0) (2026-10-15): "Fixes diffs against a repository's first commit failing in a SHA-256 repository, including a stash's untracked files and, for a range starting at the first commit, the _Commit Graph_'s scope file list and _Compose_"

## Individual issues

- Commit [444536cbf889baad68f7e1874d1a330b0fbbee25](https://github.com/gitkraken/vscode-gitlens/commit/444536cbf889baad68f7e1874d1a330b0fbbee25): Adds `revision.getEmptyTreeSha(repoPath)` to get the empty tree ID in the repository's own object format.
- Commit [bdc9e7373983e7872d01fe37bea763cb1f27456f](https://github.com/gitkraken/vscode-gitlens/commit/bdc9e7373983e7872d01fe37bea763cb1f27456f): Fixes diffs against a root commit's missing parent in SHA-256 repositories (previously the SHA-1 empty tree was hardcoded).

## Notes

GitLens extends VS Code's built-in Git features and relies on Git CLI for core operations. SHA-256 support likely depends on the Git version.

GitLens 19.4.0 fixed a SHA-256-specific bug (hardcoded SHA-1 empty tree), which shows the maintainers are addressing SHA-256 repositories, but no general statement of SHA-256 support was found.
