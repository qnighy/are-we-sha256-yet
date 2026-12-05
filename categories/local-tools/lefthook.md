## lefthook

- **Name:** lefthook
- **Description:** Fast and powerful Git hooks manager
- **Version:** 2.x
- **Homepage:** https://github.com/evilmartians/lefthook
- **Repository:** https://github.com/evilmartians/lefthook
- **Issues:** https://github.com/evilmartians/lefthook/issues
- **Estimated SHA-256 Support Status:** B: 🟢 Appears to be supported

## Summary issues and articles

- [PR #1368: fix: use pre-push stdin for push file detection](https://github.com/evilmartians/lefthook/pull/1368) (merged 2026-04-03, released in 2.1.5): removes the hardcoded SHA-1 empty-tree hash (`4b825dc642cb6eb9a060e54bf8d69288fbee4904`) used as the `{push_files}` fallback and adds an integration regression test that performs the initial push of a `--object-format=sha256` repository ([tests/integration/pre_push_sha256_initial.txt](https://github.com/evilmartians/lefthook/blob/2370eaf915ea46669e7f3b4a49aa2e1222d42c9e/tests/integration/pre_push_sha256_initial.txt)).
- [PR #1632: Support full commit SHA in remote configuration](https://github.com/evilmartians/lefthook/pull/1632) (open as of 2026-12-05): proposes accepting full commit IDs in `remotes[].ref`, recognizing both 40-character SHA-1 and 64-character SHA-256 IDs.

## Individual issues

- [Issue #1367: `pre-push` fails on the initial push in a Git repository using `sha256` object format.](https://github.com/evilmartians/lefthook/issues/1367) (closed by PR #1368): `{push_files}` resolution ran `git diff --name-only HEAD 4b825dc642cb6eb9a060e54bf8d69288fbee4904`, which fails with `fatal: ambiguous argument` in SHA-256 repositories and blocked the push. Affects lefthook up to 2.1.4.

## Notes

lefthook shells out to the system `git` and mostly deals with file paths rather than object IDs. The only known SHA-1 assumption, a hardcoded SHA-1 empty-tree hash in the `{push_files}` fallback, was fixed in 2.1.5 (issue #1367 / PR #1368), and the test suite now includes an integration test running against a SHA-256 repository. No other hardcoded SHA-1 hashes or 40-character hash assumptions were found in the source as of 2.3.1. The status is based on this fix and test coverage; broader manual testing has not been performed.
