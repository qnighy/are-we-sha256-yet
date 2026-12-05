## Magit

- **Name:** Magit
- **Description:** Git interface for Emacs
- **Version:** 4.7.2
- **Homepage:** https://magit.vc/
- **Repository:** https://github.com/magit/magit
- **Issues:** https://github.com/magit/magit/issues
- **Estimated SHA-256 Support Status:** B: 🟢 Appears to be supported

## Summary issues and articles

- [update for extensions.objectFormat=256 · Issue #4516 · magit/magit](https://github.com/magit/magit/issues/4516): request to make Magit compatible with SHA-256 repositories (closed).
- [Updates for compatibility with SHA-256 repositories · Pull Request #4585 · magit/magit](https://github.com/magit/magit/pull/4585): merged 2022-01-29, fixes places in the code base that hardcoded 40-character object names. Fixes #4516.

## Individual issues

None at the moment.

## Notes

Magit primarily interfaces with the Git CLI, so SHA-256 support largely depends on the Git version being used. The [README](https://github.com/magit/magit/blob/main/README.md) describes Magit as "an interface to the version control system Git" and as a "Git porcelain," and the source code shows it uses functions like `magit-call-git` to invoke Git commands.

Magit's own code was audited for hardcoded 40-character object names in [PR #4585](https://github.com/magit/magit/pull/4585) (2022), which closed the SHA-256 compatibility request [#4516](https://github.com/magit/magit/issues/4516). As of commit [9829b14d4c138cdf5f804a9fccdc329994cdd37e](https://github.com/magit/magit/tree/9829b14d4c138cdf5f804a9fccdc329994cdd37e), the remaining object-name patterns in `lisp/` use `\{40,\}` (at least 40 characters), which also match 64-character SHA-256 object names. No open SHA-256 issues were found. The status is based on these code changes rather than an official statement or manual testing.
