## pre-commit

- **Name:** pre-commit
- **Description:** A framework for managing and maintaining multi-language pre-commit hooks
- **Version:** 4.x
- **Homepage:** https://pre-commit.com/
- **Repository:** https://github.com/pre-commit/pre-commit
- **Issues:** https://github.com/pre-commit/pre-commit/issues
- **Estimated SHA-256 Support Status:** C: 🟡 Appears to be partially supported or feature-flagged

## Summary issues and articles

No specific SHA-256 issues or documentation found.

## Individual issues

- [Issue #3664: Z40 = '0' * 40 hardcoding breaks `git push --delete` on SHA-256 repos](https://github.com/pre-commit/pre-commit/issues/3664) (open as of 2026-12-05): the pre-push hook compares the ref-update OIDs against a hardcoded 40-character zero OID (`Z40 = '0' * 40` in [pre_commit/commands/hook_impl.py](https://github.com/pre-commit/pre-commit/blob/ba5c4209a6d561b0dff5db24620778d2133d068e/pre_commit/commands/hook_impl.py#L14)), so deletion-only pushes in SHA-256 repositories fall through to `git diff` against a 64-character zero OID and fail (`fatal: Invalid revision range ...`), refusing `git push --delete`. Many community fix PRs (e.g. [#3671](https://github.com/pre-commit/pre-commit/pull/3671), [#3800](https://github.com/pre-commit/pre-commit/pull/3800), [#3801](https://github.com/pre-commit/pre-commit/pull/3801)) were closed without merging.
- [Issue #3434: fails pulling hooks from sha1 repos with `init.defaultobjectformat=sha256`.](https://github.com/pre-commit/pre-commit/issues/3434) (closed 2025-03-24; the maintainer commented "seems self inflicted"): pre-commit clones hook repositories via `git init` + `git remote add` + `git fetch` ([pre_commit/git.py](https://github.com/pre-commit/pre-commit/blob/ba5c4209a6d561b0dff5db24620778d2133d068e/pre_commit/git.py#L192-L193)), so with `init.defaultObjectFormat=sha256` the fetch from a SHA-1 hook repository fails with `fatal: mismatched algorithms: client sha256; server sha1`. A suggested change was declined in a 2026-02-25 comment.

## Notes

No other reports of failures when running hooks in SHA-256 repositories were found. However, the pre-push hook hardcodes the SHA-1 zero OID and breaks branch-deletion pushes (issue #3664, unfixed as of pre-commit 4.7.0). Separately, installing hook repositories hosted as SHA-1 repositories fails when `init.defaultObjectFormat=sha256` is set (issue #3434), which will affect more users once Git 3.0 makes SHA-256 the default for new repositories. No manual testing has been performed.
