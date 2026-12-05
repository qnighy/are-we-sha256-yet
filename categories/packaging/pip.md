## pip

- **Name:** pip
- **Description:** The Python package installer
- **Version:** 26.x
- **Homepage:** https://pip.pypa.io/
- **Repository:** https://github.com/pypa/pip
- **Issues:** https://github.com/pypa/pip/issues
- **Estimated SHA-256 Support Status:** U: 🔍 Unknown status

## Summary issues and articles

No specific SHA-256 issues found.

## Individual issues

None at the moment.

## Notes

pip relies on the system Git installation for Git-based dependencies. It shells out to the `git` command using its `call_subprocess` utility ([src/pip/_internal/vcs/git.py](https://github.com/pypa/pip/blob/main/src/pip/_internal/vcs/git.py)) rather than using a Git library. While this means it delegates Git operations to the system Git, SHA-256 support also depends on whether pip itself properly handles 64-character SHA-256 hashes (vs 40-character SHA-1 hashes) in its own code. This needs verification.
