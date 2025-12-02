## Poetry

- **Name:** Poetry
- **Description:** Python dependency management and packaging made easy
- **Version:** 1.x
- **Homepage:** https://python-poetry.org/
- **Repository:** https://github.com/python-poetry/poetry
- **Issues:** https://github.com/python-poetry/poetry/issues
- **Estimated SHA-256 Support Status:** U: 🔍 Unknown status

## Summary issues and articles

No specific SHA-256 issues found.

## Individual issues

None at the moment.

## Notes

Poetry relies on the system Git installation for Git-based dependencies. It shells out to the `git` command using `subprocess.run` ([src/poetry/vcs/git/system.py](https://github.com/python-poetry/poetry/blob/master/src/poetry/vcs/git/system.py)) rather than using a Git library. While this means it delegates Git operations to the system Git, SHA-256 support also depends on whether Poetry itself properly handles 64-character SHA-256 hashes (vs 40-character SHA-1 hashes) in its own code. This needs verification.
