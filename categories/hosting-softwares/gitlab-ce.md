## GitLab Community Edition

- **Name:** GitLab Community Edition
- **Description:** Self-hosted Git repository management, code reviews, issue tracking, activity feeds and wikis
- **Version:** 19.x
- **Homepage:** https://about.gitlab.com/install/ce-or-ee/
- **Repository:** https://gitlab.com/gitlab-org/gitlab-foss
- **Issues:** https://gitlab.com/gitlab-org/gitlab/-/issues
- **Estimated SHA-256 Support Status:** C: 🟡 Appears to be partially supported or feature-flagged

## Summary issues and articles

- [GitLab now supports SHA256 repositories](https://about.gitlab.com/blog/gitlab-now-supports-sha256-repositories/) (official blog post, 2024)
- [GitLab Gitaly project now supports the SHA 256 hashing algorithm](https://about.gitlab.com/blog/sha256-support-in-gitaly/) (blog post)
- [#431864 [Feature flag] Rollout of `support_sha256_repositories`](https://gitlab.com/gitlab-org/gitlab/-/issues/431864) (open): the feature flag gating SHA-256 project creation; its [definition](https://gitlab.com/gitlab-org/gitlab/-/blob/master/config/feature_flags/development/support_sha256_repositories.yml) still has `default_enabled: false` as of December 2026
- [Epic &23985 Support SHA-256 repositories in push-to-create](https://gitlab.com/groups/gitlab-org/-/epics/23985)

## Individual issues

- [#463857 Unable to create SHA-256 repository via CLI](https://gitlab.com/gitlab-org/gitlab/-/issues/463857) - push operations fail
- [#441653 Mismatched algorithms error in CI](https://gitlab.com/gitlab-org/gitlab/-/issues/441653) - `fatal: mismatched algorithms: client sha1; server sha256` (closed)
- [#419884 Add ability to push SHA-256 commits](https://gitlab.com/gitlab-org/gitlab/-/issues/419884) (closed)
- [#494439 Forked SHA256 Projects incorrectly set as SHA1](https://gitlab.com/gitlab-org/gitlab/-/issues/494439) (closed 2025-12)
- [#632982 Workhorse: create the repository with the client's object format on push-to-create](https://gitlab.com/gitlab-org/gitlab/-/issues/632982) (closed 2026-11)
- [#632984 Validate, roll out and document SHA-256 push-to-create](https://gitlab.com/gitlab-org/gitlab/-/issues/632984) (open): rollout of the `deferred_repository_creation_for_push` flag
- [#641310 Gitea import creates a SHA1 repository for a SHA256 source](https://gitlab.com/gitlab-org/gitlab/-/issues/641310) (open)
- [#641311 repository_object_format is silently ignored for templates and imports](https://gitlab.com/gitlab-org/gitlab/-/issues/641311) (open)
- [#633217 Personal snippet repositories are always SHA1](https://gitlab.com/gitlab-org/gitlab/-/issues/633217) (open)

## Notes

GitLab Community Edition offers experimental SHA-256 repository support through its web interface, but the feature is not production-ready. Users can create SHA-256 repositories via experimental settings. However, CLI push operations remain problematic (#463857 still open). Some CI/CD issues have been resolved (e.g., #441653 closed), but the overall workflow from command line is incomplete and not recommended for production use.

As of December 2026, the `support_sha256_repositories` feature flag is still disabled by default (#431864). Work on SHA-256 push-to-create is in progress under epic &23985: the Workhorse part has landed (#632982), but the rollout behind the `deferred_repository_creation_for_push` flag and documentation are still pending (#632984). Several SHA-256 bugs were fixed in late 2025 to 2026 (e.g., forks being created as SHA-1, #494439), while others remain open, such as imports and templates ignoring the requested object format (#641310, #641311) and snippet repositories always being SHA-1 (#633217).
