## uv

- **Name:** uv
- **Description:** An extremely fast Python package and project manager, written in Rust
- **Version:** 0.13.13
- **Homepage:** https://docs.astral.sh/uv/
- **Repository:** https://github.com/astral-sh/uv
- **Issues:** https://github.com/astral-sh/uv/issues
- **Estimated SHA-256 Support Status:** D: ❌ Appears to be unsupported

## Summary issues and articles

- [#16007 uv add fails with git repositories using `objectformat = sha256`](https://github.com/astral-sh/uv/issues/16007) (open, labeled `bug`, opened 2025-09-23) - `uv add` with a Git dependency hosted in a SHA-256 repository on GitLab.com fails with `fatal: mismatched algorithms: client sha1; server sha256` (uv 0.8.19). The reporter explains that uv runs `git init` followed by `git fetch` rather than `git clone`, so the local repository is always created as SHA-1. A September 2026 comment points out that the object ID length is also hard-coded to 40 characters, so there is no workaround.

## Individual issues

None at the moment.

## Notes

uv shells out to the system `git` command for Git dependencies (it no longer uses libgit2), but its own code assumes SHA-1 in two places, as of commit [`03d0f8f8fec327067e9295136b3308018d76faee`](https://github.com/astral-sh/uv/tree/03d0f8f8fec327067e9295136b3308018d76faee) (version 0.13.13):

- [`crates/uv-git/src/git.rs`](https://github.com/astral-sh/uv/blob/03d0f8f8fec327067e9295136b3308018d76faee/crates/uv-git/src/git.rs#L125-L142): the database repository is created with a plain `git init` (no `--object-format`) and then filled with `git fetch`. Fetching from a SHA-256 remote into this SHA-1 repository fails, as reported in #16007.
- [`crates/uv-git-types/src/oid.rs`](https://github.com/astral-sh/uv/blob/03d0f8f8fec327067e9295136b3308018d76faee/crates/uv-git-types/src/oid.rs#L6-L16): `GitOid` stores exactly 40 hex characters (`bytes: [u8; 40]`) and rejects any other length with "Object ID must be exactly 40 hex characters". The doc comment says: "If Git's SHA-256 support becomes more widespread in the future (in particular if GitHub ever adds support), we might need to make this an enum." Commit IDs read back from `git rev-parse` are parsed into `GitOid`, and so are the commit IDs stored in `uv.lock`, so a 64-character ID fails even if the fetch were fixed.

Fixing the fetch alone would therefore not be enough.
