## GitPython

- **Name:** GitPython
- **Description:** Python library for interacting with Git repositories
- **Version:** 3.2.1
- **Bindings for:** Git CLI (official implementation)
- **Homepage:** https://gitpython.readthedocs.io/
- **Repository:** https://github.com/gitpython-developers/GitPython
- **Issues:** https://github.com/gitpython-developers/GitPython/issues
- **Estimated SHA-256 Support Status:** C: 🟡 Appears to be partially supported or feature-flagged

## Summary issues and articles

- [--object-format=sha256 support · Issue #1475 · gitpython-developers/GitPython](https://github.com/gitpython-developers/GitPython/issues/1475): Opening a SHA-256 repository fails with `gitdb.exc.BadName: Ref 'HEAD' did not resolve to an object` because GitPython's own rev-parsing assumes SHA-1. The maintainer noted that supporting SHA-256 properly would not be easy. Closed as not planned on 2026-07-20.
- [Git3 Compat + gix speedup for GitPython · PR #2274 · gitpython-developers/GitPython](https://github.com/gitpython-developers/GitPython/pull/2274): Merged into the main branch on 2026-10-24 (unreleased as of 2026-12-05; announced to become GitPython 3.3). Delegates object storage, references, and revision parsing to Git commands, and states "The default backend supports SHA-1 and SHA-256 objects with either files or reftable reference storage". Requires Git 2.52 or newer.
- [Changelog on main (Unreleased: Git CLI migration)](https://github.com/gitpython-developers/GitPython/blob/main/doc/source/changes.rst): "The default backend supports SHA-1 and SHA-256 repositories with either files or reftable reference storage. Repository object IDs must no longer be assumed to contain 20 binary bytes or 40 hexadecimal characters."

## Individual issues

None at the moment.

## Notes

Although GitPython calls the `git` command-line program for many operations, released versions (up to 3.2.1) also implement parts of object and revision handling in Python with SHA-1 assumptions, e.g. `Object.__init__` asserts a 20-byte binary SHA ([`git/objects/base.py` at 3.2.1](https://github.com/gitpython-developers/GitPython/blob/c179357b38a8962f1c8e33153ac58b5ac0e6e96a/git/objects/base.py#L119-L122)). Issue #1475 reports that such versions fail on SHA-256 repositories.

SHA-256 support has been merged into the main branch via PR #2274, but has not been released yet as of 2026-12-05. The status may be upgraded once a release including it is published.
