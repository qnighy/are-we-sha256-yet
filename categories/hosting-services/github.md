## GitHub

- **Name:** GitHub
- **Description:** Development platform for hosting and reviewing code, managing projects, and building software
- **Version:** Cloud Service
- **Homepage:** https://github.com/
- **Documentation:** https://docs.github.com/
- **Support:** https://support.github.com/
- **Estimated SHA-256 Support Status:** C: 🟡 Appears to be partially supported or feature-flagged

## Summary issues and articles

- [SHA-256 Git repositories are now in public preview](https://blog.github.com/changelog/2026-12-03-sha-256-git-repositories-are-now-in-public-preview/) (GitHub Changelog, 2026-12-03) - official announcement. SHA-256 repositories are in public preview on github.com and GitHub Enterprise Cloud with data residency. The hash algorithm (SHA-1 or SHA-256) can be chosen when creating a repository in the web interface or with the API; it cannot be changed afterwards, and existing repositories stay on SHA-1. Git 2.30 or later is required.
- [#214481 SHA-256 Git repositories are now in public preview 🚀](https://github.com/orgs/community/discussions/214481) - official feedback discussion for the public preview.
- REST API docs: [Get the hash algorithm for a repository](https://docs.github.com/rest/repos/repos#get-the-hash-algorithm-for-a-repository) (`GET /repos/{owner}/{repo}/hash-algorithm`), and the `hash_algorithm` parameter (`sha1` or `sha256`) of the [repository creation endpoints](https://docs.github.com/rest/repos/repos#create-an-organization-repository), noted as "in preview and subject to change".
- actions/checkout: [#2414 fix: expand merge commit SHA regex and add SHA-256 test cases](https://github.com/actions/checkout/pull/2414) and [#2439 Fix checkout init for SHA-256 repositories](https://github.com/actions/checkout/pull/2439) (makes checkout run `git init` with the remote's object format), both released in v6.0.3.
- [Add SHA-256 support for git commit hashes](https://github.com/orgs/community/discussions/154056)
- [#12490 SHA-256 Support](https://github.com/orgs/community/discussions/12490) (community discussion, opened 2022)
  - [A comment from December 2026](https://github.com/orgs/community/discussions/12490#discussioncomment-20116946) points to the public preview announcement and the new #214481 discussion.
  - [A comment from September 2026](https://github.com/orgs/community/discussions/12490#discussioncomment-18539601) notes that GitHub does not yet allow creating SHA-256 repositories directly, but that one can be obtained by forking an existing SHA-256 repository (e.g. [bk2204/talk-rust-in-git](https://github.com/bk2204/talk-rust-in-git), forked as [nikitabobko/talk-rust-in-git](https://github.com/nikitabobko/talk-rust-in-git)) and then leaving the fork network and renaming it.
- [Support for Git Commits using SHA-256](https://gist.github.com/ChristopherA/65da131fea445f58b9075d4e8c85ed80) (community tracking document)
- [bk2204/talk-rust-in-git](https://github.com/bk2204/talk-rust-in-git) - slides for brian m. carlson's talk "Rust in Git: Status, Internals, and Features", apparently given at Git Merge per the speaker notes. The repository itself is a SHA-256 repository hosted on GitHub, and the speaker notes of [presentation.adoc](https://github.com/bk2204/talk-rust-in-git/blob/dev/presentation.adoc) state: "SHA-256 now in private preview" and "SHA-256 repository creation not yet publicly available, but it's coming".

## Individual issues

- [kubernetes-sigs/prow#1106 clonerefs: cannot clone SHA-256 repositories](https://github.com/kubernetes-sigs/prow/issues/1106) (open) - not a GitHub issue per se, but affects Prow-based CI on GitHub-hosted SHA-256 repositories.

## Notes

As of 2026-12-03, SHA-256 repositories are in **public preview** on github.com and GitHub Enterprise Cloud with data residency (before that, from around September 2026, it was a private preview). Anyone can now choose SHA-256 when creating a new repository. The status stays at C rather than B/A because the feature is still labeled as a preview "subject to change", existing repositories cannot be converted, and GitHub Enterprise Server is not mentioned in the announcement.

GitHub Actions appears to work with SHA-256 repositories: actions/checkout initializes the local repository with the correct object format since v6.0.3, and the community-reported test repository [thc1006/stacked-prs-sha256-test](https://github.com/thc1006/stacked-prs-sha256-test) (SHA-256) has successful CI runs using actions/checkout v7.0.1. Third-party tooling that assumes 40-character object IDs or runs plain `git init` + `git fetch` (e.g. Prow, see above) may still break.

Support in other GitHub features and integrations (e.g. Pages, Codespaces, Dependabot, code scanning, GitHub Desktop) is not documented in the announcement and remains unknown.

## Manual testing

Tested on 2026-12-05: `GET /repos/{owner}/{repo}/hash-algorithm` returned `{"hash_algorithm":"sha256"}` for [bk2204/talk-rust-in-git](https://github.com/bk2204/talk-rust-in-git) and [thc1006/stacked-prs-sha256-test](https://github.com/thc1006/stacked-prs-sha256-test), and `{"hash_algorithm":"sha1"}` for [git/git](https://github.com/git/git). Creating a new SHA-256 repository was not tested here.

Tested on 2026-10-03 with Git 2.53.0 against [bk2204/talk-rust-in-git](https://github.com/bk2204/talk-rust-in-git):

- `git clone` over HTTPS succeeded; `git rev-parse --show-object-format` printed `sha256`, and `git ls-remote` listed 64-hex-digit object IDs (e.g. `1ab09c89ff09cf55dcea97a2626530ddedfe91a60c8490d469dd9500c04be304`).
- The REST API (`GET /repos/bk2204/talk-rust-in-git/commits/{sha}`) accepted and returned the full SHA-256 commit ID.
- The fork [nikitabobko/talk-rust-in-git](https://github.com/nikitabobko/talk-rust-in-git) exists (`fork: true`, parent `bk2204/talk-rust-in-git`) and `git ls-remote` lists the same SHA-256 object IDs.
- Web UI pages for the tree, file blob, commit list, and an individual commit loaded successfully (HTTP 200).
