## Argo CD

- **Name:** Argo CD
- **Description:** Declarative, GitOps continuous delivery tool for Kubernetes
- **Version:** 3.x
- **Homepage:** https://argo-cd.readthedocs.io/
- **Repository:** https://github.com/argoproj/argo-cd
- **Issues:** https://github.com/argoproj/argo-cd/issues
- **Estimated SHA-256 Support Status:** D: ❌ Appears to be unsupported

## Summary issues and articles

- [#19462 Git repository using SHA-256 hashing can't be added](https://github.com/argoproj/argo-cd/issues/19462) (open, labeled `bug`, opened 2024-08-09) - adding a SHA-256 repository hosted on Gitea fails the connectivity check with `error testing repository connectivity: pkt-line 1: no space after hash (...)`, i.e. the SHA-1-only protocol parser cannot read the 64-character object IDs in the ref advertisement (Argo CD v2.11/v2.12). A January 2026 comment reports that it is still broken in v3.2.3 because go-git has not finished its SHA-256 support.

## Individual issues

None at the moment.

## Notes

Argo CD's repo server uses [go-git](../core/go-git.md) for some Git operations and the `git` CLI for others. As of commit [`17ca37effd2224241db27b8d3763513ccac7a925`](https://github.com/argoproj/argo-cd/tree/17ca37effd2224241db27b8d3763513ccac7a925) (the development branch after v3.6.4), several parts of it assume SHA-1:

- [`go.mod`](https://github.com/argoproj/argo-cd/blob/17ca37effd2224241db27b8d3763513ccac7a925/go.mod#L47) depends on `github.com/go-git/go-git/v5`, which supports only SHA-1. go-git's SHA-256 support is being developed for v6.
- [`util/git/client.go`](https://github.com/argoproj/argo-cd/blob/17ca37effd2224241db27b8d3763513ccac7a925/util/git/client.go#L576-L600): the local repository is created with go-git's `git.PlainInit`, i.e. as a SHA-1 repository. Listing remote refs (used for the connectivity check and for resolving revisions) also goes through go-git's `remote.List`, which is where the error in #19462 comes from.
- [`util/git/git.go`](https://github.com/argoproj/argo-cd/blob/17ca37effd2224241db27b8d3763513ccac7a925/util/git/git.go#L24-L33): `IsCommitSHA`, which decides whether a target revision is a commit ID or a branch/tag name, uses the regular expression `^[0-9A-Fa-f]{40}$`.

Because of this, Argo CD cannot even register a SHA-256 repository, so its other Git features (sync, ApplicationSet Git generators, source hydration) have not been looked at separately.
