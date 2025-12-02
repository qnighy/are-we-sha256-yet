## GitLab Community Edition

- **Name:** GitLab Community Edition
- **Description:** Self-hosted Git repository management, code reviews, issue tracking, activity feeds and wikis
- **Version:** 17.x
- **Homepage:** https://about.gitlab.com/install/ce-or-ee/
- **Repository:** https://gitlab.com/gitlab-org/gitlab-foss
- **Issues:** https://gitlab.com/gitlab-org/gitlab/-/issues
- **Estimated SHA-256 Support Status:** C: 🟡 Appears to be partially supported or feature-flagged

## Summary issues and articles

- [GitLab now supports SHA256 repositories](https://about.gitlab.com/blog/gitlab-now-supports-sha256-repositories/) (official blog post, 2024)
- [GitLab Gitaly project now supports the SHA 256 hashing algorithm](https://about.gitlab.com/blog/sha256-support-in-gitaly/) (blog post)

## Individual issues

- [#463857 Unable to create SHA-256 repository via CLI](https://gitlab.com/gitlab-org/gitlab/-/issues/463857) - push operations fail
- [#441653 Mismatched algorithms error in CI](https://gitlab.com/gitlab-org/gitlab/-/issues/441653) - `fatal: mismatched algorithms: client sha1; server sha256` (closed)
- [#419884 Add ability to push SHA-256 commits](https://gitlab.com/gitlab-org/gitlab/-/issues/419884) (closed)

## Notes

GitLab Community Edition offers experimental SHA-256 repository support through its web interface, but the feature is not production-ready. Users can create SHA-256 repositories via experimental settings. However, CLI push operations remain problematic (#463857 still open). Some CI/CD issues have been resolved (e.g., #441653 closed), but the overall workflow from command line is incomplete and not recommended for production use.
