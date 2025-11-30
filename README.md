# Are We SHA-256 Yet?

This repository collects the support status of SHA-256 object hashes in the Git ecosystem, which is set to become the default for repositories created in Git 3.0.

# What is Git's SHA-256 Support?

Git uses a model that links information in a DAG (Directed Acyclic Graph) structure using **hash functions** to efficiently and distributedly manage large data structures. In particular, hashes related to commit objects are called **commit hashes** and form the core of Git operations.

Since Git's inception, SHA-1 has been used as this hash function. However, due to the declining collision resistance of SHA-1, efforts have been underway to enable changing the repository's hash function to SHA-256. In the upcoming **Git 3.0**, newly created repositories are [**expected to use SHA-256**](https://git-scm.com/docs/BreakingChanges) as the hash function. (Information as of November 2025)

However, in reality, many existing ecosystems are likely dependent on the hash function being SHA-1. Therefore, this repository attempts to summarize the ecosystem's support status.

# Softwares by Category

## Category: Core Git Implementations

|Software|Status|
|---|---|
|[Dulwich](./categories/core/dulwich.md)|C: 🟡 Appears to be partially supported or feature-flagged|
|[git9](./categories/core/git9.md)|D: ❌ Appears to be unsupported or unknown|
|[gitoxide](./categories/core/gitoxide.md)|D: ❌ Appears to be unsupported or unknown|
|[go-git](./categories/core/go-git.md)|C: 🟡 Appears to be partially supported or feature-flagged|
|[isomorphic-git](./categories/core/isomorphic-git.md)|D: ❌ Appears to be unsupported or unknown|
|[JGit](./categories/core/jgit.md)|D: ❌ Appears to be unsupported or unknown|
|[libgit](./categories/core/libgit.md)|B: 🟢 Appears to be supported|
|[libgit2](./categories/core/libgit2.md)|C: 🟡 Appears to be partially supported or feature-flagged|

## Category: Git Bindings

|Software|Status|
|---|---|
|[git2-rs](./categories/bindings/git2-rs.md)|C: 🟡 Appears to be partially supported or feature-flagged|
|[git2go](./categories/bindings/git2go.md)|C: 🟡 Appears to be partially supported or feature-flagged|
|[GitPython](./categories/bindings/gitpython.md)|B: 🟢 Appears to be supported|
|[LibGit2Sharp](./categories/bindings/libgit2sharp.md)|C: 🟡 Appears to be partially supported or feature-flagged|
|[NodeGit](./categories/bindings/nodegit.md)|C: 🟡 Appears to be partially supported or feature-flagged|
|[ObjectiveGit](./categories/bindings/objectivegit.md)|C: 🟡 Appears to be partially supported or feature-flagged|
|[pygit2](./categories/bindings/pygit2.md)|C: 🟡 Appears to be partially supported or feature-flagged|
|[Rugged](./categories/bindings/rugged.md)|C: 🟡 Appears to be partially supported or feature-flagged|

# FAQ

## Why is this repository hosted on GitLab?

Because **GitHub does not support SHA-256 repositories yet**! This repository itself uses SHA-256 object hashes to dogfood the technology we're tracking. By hosting on GitLab (which supports SHA-256 repos), we can demonstrate that SHA-256 repositories work in practice and identify compatibility issues firsthand.
