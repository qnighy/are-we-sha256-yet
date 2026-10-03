## GitHub

- **Name:** GitHub
- **Description:** Development platform for hosting and reviewing code, managing projects, and building software
- **Version:** Cloud Service
- **Homepage:** https://github.com/
- **Documentation:** https://docs.github.com/
- **Support:** https://support.github.com/
- **Estimated SHA-256 Support Status:** C: 🟡 Appears to be partially supported or feature-flagged

## Summary issues and articles

- [Add SHA-256 support for git commit hashes](https://github.com/orgs/community/discussions/154056)
- [#12490 SHA-256 Support](https://github.com/orgs/community/discussions/12490) (community discussion, opened 2022)
  - [A comment from September 2026](https://github.com/orgs/community/discussions/12490#discussioncomment-18539601) notes that GitHub does not yet allow creating SHA-256 repositories directly, but that one can be obtained by forking an existing SHA-256 repository (e.g. [bk2204/talk-rust-in-git](https://github.com/bk2204/talk-rust-in-git), forked as [nikitabobko/talk-rust-in-git](https://github.com/nikitabobko/talk-rust-in-git)) and then leaving the fork network and renaming it.
- [Support for Git Commits using SHA-256](https://gist.github.com/ChristopherA/65da131fea445f58b9075d4e8c85ed80) (community tracking document)
- [bk2204/talk-rust-in-git](https://github.com/bk2204/talk-rust-in-git) - slides for brian m. carlson's talk "Rust in Git: Status, Internals, and Features", apparently given at Git Merge per the speaker notes. The repository itself is a SHA-256 repository hosted on GitHub, and the speaker notes of [presentation.adoc](https://github.com/bk2204/talk-rust-in-git/blob/dev/presentation.adoc) state: "SHA-256 now in private preview" and "SHA-256 repository creation not yet publicly available, but it's coming".

## Individual issues

None at the moment.

## Notes

SHA-256 repository support on GitHub is in private preview (as of September 2026). SHA-256 repositories exist on GitHub (e.g. [bk2204/talk-rust-in-git](https://github.com/bk2204/talk-rust-in-git)), but creating one is not yet publicly available. As a workaround, users have reportedly obtained their own SHA-256 repository by forking an existing one (see the #12490 comment above); this was not verified here beyond confirming that the fork exists and uses SHA-256. Outside the preview, pushing a repository initialized with `git init --object-format=sha256` is presumably still rejected (not re-tested here). Support in GitHub Actions and other GitHub integrations is unknown.

## Manual testing

Tested on 2026-10-03 with Git 2.53.0 against [bk2204/talk-rust-in-git](https://github.com/bk2204/talk-rust-in-git):

- `git clone` over HTTPS succeeded; `git rev-parse --show-object-format` printed `sha256`, and `git ls-remote` listed 64-hex-digit object IDs (e.g. `1ab09c89ff09cf55dcea97a2626530ddedfe91a60c8490d469dd9500c04be304`).
- The REST API (`GET /repos/bk2204/talk-rust-in-git/commits/{sha}`) accepted and returned the full SHA-256 commit ID.
- The fork [nikitabobko/talk-rust-in-git](https://github.com/nikitabobko/talk-rust-in-git) exists (`fork: true`, parent `bk2204/talk-rust-in-git`) and `git ls-remote` lists the same SHA-256 object IDs.
- Web UI pages for the tree, file blob, commit list, and an individual commit loaded successfully (HTTP 200).
