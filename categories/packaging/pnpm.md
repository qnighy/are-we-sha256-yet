## pnpm

- **Name:** pnpm
- **Description:** Fast, disk space efficient package manager for JavaScript
- **Version:** 12.x
- **Homepage:** https://pnpm.io/
- **Repository:** https://github.com/pnpm/pnpm
- **Issues:** https://github.com/pnpm/pnpm/issues
- **Estimated SHA-256 Support Status:** D: ❌ Appears to be unsupported

## Summary issues and articles

- [fix(git-fetcher): reject non-SHA commit values before invoking git · PR #11967 · pnpm/pnpm](https://github.com/pnpm/pnpm/pull/11967) - Merged May 2026 as a security fix against option injection through a malicious lockfile. It validates the lockfile's git `resolution.commit` against `/^[0-9a-f]{40}$/i` and otherwise fails with `ERR_PNPM_INVALID_GIT_COMMIT` ("Expected a 40-character hexadecimal SHA."). The same check was ported to the Rust implementation. It shipped in [pnpm v10.34.0](https://github.com/pnpm/pnpm/releases/tag/v10.34.0) and [v11.4.0](https://github.com/pnpm/pnpm/releases/tag/v11.4.0).

## Individual issues

None at the moment.

## Notes

Based on manual testing, pnpm 10.16.1 properly handled SHA-256 Git repositories. It correctly processed 64-character SHA-256 hashes and stored them in pnpm-lock.yaml.

Later releases appear to have broken this. Since pnpm v10.34.0 and v11.4.0 (PR #11967), the git fetcher rejects any locked commit that is not exactly 40 hexadecimal characters, which would reject every SHA-256 commit hash. The current Rust-based pnpm 12 has the same restriction in [`pnpm/crates/git-fetcher/src/fetcher.rs`](https://github.com/pnpm/pnpm/blob/main/pnpm/crates/git-fetcher/src/fetcher.rs) (`is_valid_commit_hash`). It also assumes 40-character hashes elsewhere: [`resolve_ref.rs`](https://github.com/pnpm/pnpm/blob/main/pnpm/crates/resolving-git-resolver/src/resolve_ref.rs) treats only 7-40-character hex strings as committishes, and [`git_hosted.rs`](https://github.com/pnpm/pnpm/blob/main/pnpm/crates/lockfile/src/resolution/git_hosted.rs) recognizes only 40-character commit hashes in git-hosted tarball URLs. This assessment comes from source inspection; the newer versions have not been manually tested.

## Manual testing

Manual testing showed that pnpm 10.16.1 was able to install a package from a SHA-256 Git repository without errors, and pnpm-lock.yaml contained the full SHA-256 commit hash.
