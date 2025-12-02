## GitPython

- **Name:** GitPython
- **Description:** Python library for interacting with Git repositories
- **Version:** 3.1.43
- **Bindings for:** Git CLI (official implementation)
- **Homepage:** https://gitpython.readthedocs.io/
- **Repository:** https://github.com/gitpython-developers/GitPython
- **Issues:** https://github.com/gitpython-developers/GitPython/issues
- **Estimated SHA-256 Support Status:** B: 🟢 Appears to be supported

## Summary issues and articles

- [SHA-256 support · Issue #1734 · gitpython-developers/GitPython](https://github.com/gitpython-developers/GitPython/issues/1734)

## Individual issues

None at the moment.

## Notes

GitPython wraps the Git CLI and inherits its SHA-256 support status. The [README](https://github.com/gitpython-developers/GitPython/blob/main/README.md) states: "It provides abstractions of git objects for easy access of repository data often backed by calling the `git` command-line program." Since the official Git implementation appears to be supported (Status B), GitPython should work with SHA-256 repositories when using a sufficiently recent version of Git.
