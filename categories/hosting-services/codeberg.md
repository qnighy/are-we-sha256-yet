## Codeberg

- **Name:** Codeberg
- **Description:** A non-profit, community-driven platform for collaborative software development
- **Version:** Cloud Service (Gitea-based)
- **Homepage:** https://codeberg.org/
- **Documentation:** https://docs.codeberg.org/
- **Support:** https://codeberg.org/Codeberg/Community/issues
- **Estimated SHA-256 Support Status:** C: 🟡 Appears to be partially supported or feature-flagged

## Summary issues and articles

- [Codeberg/Community#2310 Explicitly state that jujutsu is not compatible with sha256 repos](https://codeberg.org/Codeberg/Community/issues/2310) (closed): quotes the repository creation UI's object format option ("Object format of the repository. Cannot be changed later. SHA1 is the most compatible.")
- [Codeberg/Community#2483 Switch repo hash algorithms](https://codeberg.org/Codeberg/Community/issues/2483) (open): the object format of an existing repository cannot be changed (upstream: [forgejo/forgejo#2609](https://codeberg.org/forgejo/forgejo/issues/2609))

## Individual issues

- [Codeberg/Community#2262 viewing a single commit from a pull request in a sha256 repo yields a 404](https://codeberg.org/Codeberg/Community/issues/2262) (closed): fixed upstream by [forgejo/forgejo#10309](https://codeberg.org/forgejo/forgejo/pulls/10309) (Forgejo v14.0.0)
- [Codeberg/Community#2813 Pages seem to not work for SHA256](https://codeberg.org/Codeberg/Community/issues/2813) (closed in favor of [git-pages/git-pages#172 Webhook deploys do not work with SHA-256 repositories](https://codeberg.org/git-pages/git-pages/issues/172), open)

## Notes

Codeberg's support for SHA-256 Git repositories has not been documented or verified. Codeberg runs on Forgejo (a Gitea fork), as evidenced by the [Codeberg documentation](https://docs.codeberg.org/) and version strings visible on the site. Its SHA-256 support depends on Forgejo/Gitea's capabilities. However, additional service-level considerations may apply.

As of December 2026, Codeberg (running Forgejo 17.0, per `https://codeberg.org/api/v1/version`) lets users choose SHA-256 when creating a repository, and SHA-256 repositories are hosted and browsable (e.g., the API reports `object_format_name: sha256` for the test repository [dkg0/test-sha256](https://codeberg.org/dkg0/test-sha256) used in #2262). Some service-level gaps remain: Codeberg Pages deployments via webhook do not work for SHA-256 repositories (git-pages#172), and existing repositories cannot be converted between object formats (#2483).
