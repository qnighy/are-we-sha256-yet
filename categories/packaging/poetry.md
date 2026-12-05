## Poetry

- **Name:** Poetry
- **Description:** Python dependency management and packaging made easy
- **Version:** 2.x
- **Homepage:** https://python-poetry.org/
- **Repository:** https://github.com/python-poetry/poetry
- **Issues:** https://github.com/python-poetry/poetry/issues
- **Estimated SHA-256 Support Status:** U: 🔍 Unknown status

## Summary issues and articles

No specific SHA-256 issues found.

## Individual issues

None at the moment.

## Notes

By default, Poetry fetches Git-based dependencies with [Dulwich](../core/dulwich.md), a pure-Python Git implementation ([src/poetry/vcs/git/backend.py](https://github.com/python-poetry/poetry/blob/f9a330f39e87999b1d404610c4fce628a4059659/src/poetry/vcs/git/backend.py)). The system `git` command ([src/poetry/vcs/git/system.py](https://github.com/python-poetry/poetry/blob/f9a330f39e87999b1d404610c4fce628a4059659/src/poetry/vcs/git/system.py)) is only used when the `system-git-client` setting is enabled, or as a fallback when Dulwich gets an HTTP authentication error.

Poetry's own code assumes SHA-1-length commit hashes in places: [`is_revision_sha`](https://github.com/python-poetry/poetry/blob/f9a330f39e87999b1d404610c4fce628a4059659/src/poetry/vcs/git/backend.py#L80-L81) only accepts 5 to 40 hex characters, so a full 64-character SHA-256 revision is not recognized as a commit hash, and an existing cached checkout whose HEAD is a SHA-256 commit [is treated as invalid and removed](https://github.com/python-poetry/poetry/blob/f9a330f39e87999b1d404610c4fce628a4059659/src/poetry/vcs/git/backend.py#L555-L557). What effect this has on installing from a SHA-256 repository has not been tested. Dulwich's own SHA-256 support does not imply that Poetry supports SHA-256 repositories.
