## GitHub

- **Name:** GitHub
- **Description:** Development platform for hosting and reviewing code, managing projects, and building software
- **Version:** Cloud Service
- **Homepage:** https://github.com/
- **Documentation:** https://docs.github.com/
- **Support:** https://support.github.com/
- **Estimated SHA-256 Support Status:** D: ❌ Appears to be unsupported

## Summary issues and articles

- [Add SHA-256 support for git commit hashes](https://github.com/orgs/community/discussions/154056)
- [Support for Git Commits using SHA-256](https://gist.github.com/ChristopherA/65da131fea445f58b9075d4e8c85ed80) (community tracking document)

## Individual issues

None at the moment.

## Notes

GitHub does not support SHA-256 Git repositories. Attempts to push repositories initialized with `git init --object-format=sha256` will fail with an error message. This affects GitHub Actions and all GitHub integrations. The lack of support is a known limitation widely discussed in the community.
