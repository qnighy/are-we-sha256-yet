# AGENTS.md

This file is a documentation file describing the contents and purpose of the repository, along with instructions for LLM-based agents to interact with it.

## Repository Summary

This repository collects Git ecosystem statuses on SHA-256 object hashes, which is going to be the new default for repositories created in Git 3.0.

See [docs/scope.md](./docs/scope.md) for what is in and out of scope.

## Friendly reminder

As common AI courtesy, be reasonable, evidence-based, honest, and faithful.

Common pitfalls:

- SHA-256-readiness of the dependencies does not imply the dependant's SHA-256-readiness.

## Project Structure

This repository is organized as follows:

- AGENTS.md: This file, containing documentation and instructions for LLM-based agents
- README.md: Main project documentation and overview
- docs/: other docs
  - [docs/scope.md](./docs/scope.md): What is in and out of scope
  - [docs/categories.md](./docs/categories.md): The categories that software is classified into
  - [docs/document-format.md](./docs/document-format.md): The format of each software entry, and the support status legend
  - [docs/updating.md](./docs/updating.md): How to research, verify, and document software
  - [docs/softwares-todo.md](./docs/softwares-todo.md): Master checklist of software to document
- categories/: Directory containing detailed documentation for software by category
  - core/: Core Git implementations
    - libgit.md: Documentation for the official Git implementation
    - libgit2.md: Documentation for libgit2 library
    - etc.
  - etc.

Each software entry is documented in a markdown file within the appropriate category directory under `categories/`. When adding or updating an entry, follow [docs/updating.md](./docs/updating.md).
