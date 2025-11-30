# AGENTS.md
 
This file is a documentation file describing the contents and purpose of the repository, along with instructions for LLM-based agents to interact with it.

## Repository Summary

This repository collects Git ecosystem statuses on SHA-256 object hashes, which is going to be the new default for repositories created in Git 3.0.

## Estimated SHA-256 Support Status Legend

- A: ✅ Support has been officially declared
- B: 🟢 Appears to be supported
- C: 🟡 Appears to be partially supported or feature-flagged
- D: ❌ Appears to be unsupported or unknown

## Classification of Git-related software

This repository is concerned about a broad range of software that potentially handles Git object hashes, especially commit hashes, in any way other than opaque strings.

As the ecosystem is too large to summarize in a single table, Git-related software are classified into categories.

### Category: `core`: Core Git Implementations

This category includes software that actually implement the Git storage formats (`.git`) and/or the Git protocols. It excludes frontends or bindings that delegate the core functionalities. It also excludes VCS overlays such as Game of Trees and Jj.

Example: the official Git implementation, libgit2.

### Category: `bindings`: Git Bindings

This category includes software that allow the dependent software to use Git functionalities, but do not implement the core functionalities themselves. Softwares that directly provide the functionalities to end users fall into other categories.

Example: pygit2, git2-rs.

### Category: `frontends`: Standalone Git Frontends

This category includes software that allow the user to interact with Git repositories. It excludes interfaces that are part of editors or IDEs. It also excludes interfaces (typically Web frontends) that are inherent to specific hosting services, but it may include frontends that are developed by hosting service providers if they can work independently of the hosting services.

Example: the official Git CLI, Git GUI.

### Category: `editors`: Editor Git Interfaces

This category includes Git interfaces that are part of text editors or IDEs, either built-in or as plugins. It excludes standalone frontends.

Example: Magit, Git integration in VSCode.

### Category: `packaging`: Packaging/Dependency Management Softwares

This category includes software that manage dependencies or packages, and are aware of Git repositories to some extent. It includes both source-available and proprietary software. The remote repositories fall into other categories.

Example: npm CLI, Cargo.

### Category: `local-tools`: Git-Aware Local Tools

This category includes software that do not provide direct Git interfaces, but are aware of Git repositories and may interact with them in some way.

Example: lint-staged, Changesets.

### Category: `hosting-softwares`: Git Hosting Softwares

This category includes source-available software that provide Git repository hosting services. It excludes self-hosted proprietary software, which we categorize as Git Hosting Services. Software in this category may provide inherent Web frontends and we track SHA-256 support status of those frontends as well.

Example: Gitea, GitLab Community Edition.

### Category: `hosting-services`: Git Hosting Services

This category includes proprietary Git repository hosting services. It excludes source-available self-hosted software, which we categorize as Git Hosting Softwares.

Example: GitHub, GitLab.com.

### Category: `ci`: CI/CD Services

This category includes services that provide Continuous Integration and Continuous Deployment functionalities, and are aware of Git repositories to some extent. It includes both source-available and proprietary services.

Example: GitHub Actions, Travis CI.

### Category: `package-registries`: Package Registries

This category includes services that provide package registry functionalities, and are aware of Git repositories to some extent. It includes both source-available and proprietary services.

Example: npm Registry, Rubygems.org.

### Category: `git-aware-services`: Git-Aware Services

This category includes services that are aware of Git repositories and may interact with them in some way, but do not primarily provide CI/CD functionalities. It includes both source-available and proprietary services.

Example: Dependabot, Renovate.

### Category: `monitoring-management-softwares`: Other Monitoring/Management Softwares

This category includes software that hold reference to Git commit hashes for monitoring or management purposes, such as error monitoring services and application performance monitoring services. It includes both source-available and proprietary software.

Example: Sentry, Rollbar.

### Category: `vcs`: VCS Overlays

This category includes version control systems suites that are built on top of Git storage and/or protocols. Git itself is of course excluded. There are no categories for ecosystems within each such VCS overlays; they are all described briefly in each VCS overlay's entry.

Example: Jj, Game of Trees.

### Category: `others`: Others

This category includes software that do not fit into the above categories, but involve Git object hashes in some way. We may create new categories as needed.
