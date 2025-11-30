## GitPython

- **Name:** GitPython
- **Description:** Python library for interacting with Git repositories
- **Version:** 3.1.43
- **Bindings for:** Git CLI (official implementation)
- **Homepage:** https://gitpython.readthedocs.io/
- **Repository:** https://github.com/gitpython-developers/GitPython
- **Issues:** https://github.com/gitpython-developers/GitPython/issues
- **Estimated SHA-256 Support Status:** A: ✅ Support has been officially declared

## Summary issues and articles

- [SHA-256 support · Issue #1734 · gitpython-developers/GitPython](https://github.com/gitpython-developers/GitPython/issues/1734)

## Individual issues

None at the moment.

## Notes

GitPython wraps the Git CLI and should support SHA-256 repositories as long as the underlying Git installation supports them. Since the official Git implementation has supported SHA-256 since version 2.29.0 (released in 2020), GitPython should work with SHA-256 repositories when using a sufficiently recent version of Git.
