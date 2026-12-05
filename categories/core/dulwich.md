## Dulwich

- **Name:** Dulwich
- **Description:** Pure Python implementation of Git
- **Version:** 1.2.22
- **Homepage:** https://dulwich.io/
- **Repository:** https://github.com/jelmer/dulwich
- **Issues:** https://github.com/jelmer/dulwich/issues
- **Estimated SHA-256 Support Status:** A: ✅ Support has been officially declared

## Summary issues and articles

- [implemented sha256 support · Issue #1115](https://github.com/jelmer/dulwich/issues/1115)
- [Add comprehensive SHA256 support for Git repositories · PR #1604](https://github.com/jelmer/dulwich/pull/1604)
- [Dulwich NEWS](https://github.com/jelmer/dulwich/blob/main/NEWS): the 0.25.0 (2025-12-17) entry announces "Add support for SHA256 repositories" (loose objects, packs, commit graphs, clone/fetch/push, `dulwich init --objectformat`); later releases contain SHA-256 fixes.

## Individual issues

- [`repo[ref]` raises an `AssertionError` when ref has length 32 · Issue #2040](https://github.com/jelmer/dulwich/issues/2040) (fixed in 0.25.1)
- [Dulwich high-level SHA-256 porcelain publishes incompatible repository state · Issue #2416](https://github.com/jelmer/dulwich/issues/2416) (`add`/`commit` on a SHA-256 repository wrote SHA-1 identities; fixed in 1.2.16)

## Notes

Dulwich 0.25.0 (released 2025-12-17) announced support for SHA-256 repositories in its release notes, closing [#1115](https://github.com/jelmer/dulwich/issues/1115) via [PR #1604](https://github.com/jelmer/dulwich/pull/1604). This covers reading and writing loose objects, pack files (v1 and v2 indexes), trees, pack bitmap indexes, commit graphs, and network protocol operations (clone, fetch, push), with object-format capability negotiation. `dulwich init --objectformat` can create SHA-256 repositories.

Subsequent releases kept fixing SHA-256 bugs, e.g. cloning over protocol v2 (1.1.0), parsing trees in SHA-256 packs (1.2.3), serving SHA-256 packs over dumb HTTP (1.2.7), porcelain `add`/`commit` writing SHA-1 identities into SHA-256 repositories ([#2416](https://github.com/jelmer/dulwich/issues/2416), 1.2.16), and `gpgsig-sha256` commit signatures (1.2.20). This suggests that support is declared but still maturing.
