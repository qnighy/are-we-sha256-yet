## Dulwich

- **Name:** Dulwich
- **Description:** Pure Python implementation of Git
- **Version:** 0.24.0
- **Homepage:** https://dulwich.io/
- **Repository:** https://github.com/jelmer/dulwich
- **Issues:** https://github.com/jelmer/dulwich/issues
- **Estimated SHA-256 Support Status:** C: 🟡 Appears to be partially supported or feature-flagged

## Summary issues and articles

- [implemented sha256 support · Issue #1115](https://github.com/jelmer/dulwich/issues/1115)
- [Add comprehensive SHA256 support for Git repositories · PR #1604](https://github.com/jelmer/dulwich/pull/1604)

## Individual issues

None at the moment.

## Notes

Dulwich has laid the groundwork for supporting SHA-256 in its data formats and repository handling. It is able to read and write version 3 index files that can use variable hash sizes, including SHA-256. The index and object handling formats now identify the hash algorithm used (with SHA-1 as 1 and SHA-256 as 2).

Active development for comprehensive SHA-256 support adds a hash algorithm abstraction layer and enables full interoperability between Dulwich and Git for SHA-256 repositories. However, full end-to-end SHA-256 support (such as creating repositories using only SHA-256, or fully mirroring upstream SHA-256 Git repos) is still provisional and awaits further compatibility development across the wider Git toolchain.
