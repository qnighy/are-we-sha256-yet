## Git (CLI)

- **Name:** Git (CLI including git-gui and gitk)
- **Description:** Official Git command-line interface and GUI tools
- **Version:** 2.42.0+
- **Homepage:** https://git-scm.com/
- **Repository:** https://github.com/git/git
- **Issues:** https://github.com/git/git/issues
- **Estimated SHA-256 Support Status:** A: ✅ Support has been officially declared

## Summary issues and articles

- [Git - hash-function-transition Documentation](https://git-scm.com/docs/hash-function-transition)
- [Git - BreakingChanges Documentation](https://git-scm.com/docs/BreakingChanges)

## Individual issues

- [gitk: Merge branch 'ti/support-sha256' (j6t/gitk@cf9d3c1ccd216ab0c1ae179e56463ede2e27a4a8)](https://github.com/j6t/gitk/commit/cf9d3c1ccd216ab0c1ae179e56463ede2e27a4a8): "gitk: Add support of SHA256 repositories"
- [git-gui: Add support of SHA256 repo (j6t/git-gui@dab92fe42fad87a2f7067589a32ee08e70d5354b)](https://github.com/j6t/git-gui/commit/dab92fe42fad87a2f7067589a32ee08e70d5354b)

## Notes

The official Git CLI supports SHA-256 repositories since version 2.29.0. Basic SHA-256 repository support for gitk and git-gui (replacing hardcoded 40-character hash lengths) was added upstream in July 2025 and is included in Git 2.51.0 and later.
