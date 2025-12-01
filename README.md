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
|[libgit](./categories/core/libgit.md)|A: ✅ Support has been officially declared|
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

## Category: Standalone Git Frontends

|Software|Status|
|---|---|
|[Fork](./categories/frontends/fork.md)|D: ❌ Appears to be unsupported or unknown|
|[Git (CLI)](./categories/frontends/git.md)|A: ✅ Support has been officially declared|
|[Git Cola](./categories/frontends/git-cola.md)|D: ❌ Appears to be unsupported or unknown|
|[Git Extensions](./categories/frontends/git-extensions.md)|D: ❌ Appears to be unsupported or unknown|
|[GitAhead](./categories/frontends/gitahead.md)|C: 🟡 Appears to be partially supported or feature-flagged|
|[GitKraken](./categories/frontends/gitkraken.md)|D: ❌ Appears to be unsupported or unknown|
|[LazyGit](./categories/frontends/lazygit.md)|D: ❌ Appears to be unsupported or unknown|
|[SmartGit](./categories/frontends/smartgit.md)|D: ❌ Appears to be unsupported or unknown|
|[SourceTree](./categories/frontends/sourcetree.md)|D: ❌ Appears to be unsupported or unknown|
|[Sublime Merge](./categories/frontends/sublime-merge.md)|A: ✅ Support has been officially declared|
|[TortoiseGit](./categories/frontends/tortoisegit.md)|D: ❌ Appears to be unsupported or unknown|
|[Tower](./categories/frontends/tower.md)|D: ❌ Appears to be unsupported or unknown|
|[Ungit](./categories/frontends/ungit.md)|D: ❌ Appears to be unsupported or unknown|

# FAQ

## How can we switch to SHA-256 repositories?

As of Git 2.52.0, you can create a SHA-256 repository using `git init --object-format=sha256`. You can configure the default using [`init.defaultObjectFormat`](https://git-scm.com/docs/git-init?utm_source=chatgpt.com#Documentation/git-init.txt-initdefaultObjectFormat).

For existing repositories, see [Migrating Git repos to SHA-256](Migrating Git repos to SHA-256 — Exa's Corner). It creates an entirely new repository, which is not compatible at the moment with the original SHA-1 repository at all.

## Should I switch to SHA-256 repositories?

I won't give a definitive recommendation here. However:

- There is currently no working compatibility layer between SHA-1 and SHA-256 repositories, although [extensions.compatObjectFormat](https://git-scm.com/docs/git-config#Documentation/git-config.txt-compatObjectFormat) suggests that such a layer is under development.
- Many Git-related tools and services may not yet support SHA-256 repositories, which could lead to workflow disruptions.
- Git also [implements SHA-1 collision detection mechanisms](https://github.com/git/git/commit/e6b07da2780f349c29809bd75d3eca6ad3c35d19).
- Nevertheless, Git 3.0 is expected to default to SHA-256 for new repositories.

## Why does SHA-256 affect so many Git-related softwares?

Mostly because SHA-256 hashes are longer than SHA-1 hashes, I suppose. Of course it's not the only reason: the core software must implement all the necessary changes to the format and the protocols, and additionally provide configuration points for repository initialization.

## Why is this repository hosted on GitLab?

Because **GitHub does not support SHA-256 repositories yet**! This repository itself uses SHA-256 object hashes to dogfood the technology we're tracking. By hosting on GitLab (which supports SHA-256 repos), we can demonstrate that SHA-256 repositories work in practice and identify compatibility issues firsthand.
