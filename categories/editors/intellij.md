## IntelliJ IDEA Git

- **Name:** IntelliJ IDEA Git integration
- **Description:** Built-in Git integration in IntelliJ IDEA and related JetBrains IDEs
- **Version:** 2024.3+
- **Homepage:** https://www.jetbrains.com/idea/
- **Repository:** N/A (proprietary)
- **Issues:** https://youtrack.jetbrains.com/issues/IDEA
- **Estimated SHA-256 Support Status:** C: 🟡 Appears to be partially supported or feature-flagged

## Summary issues and articles

No official announcement found. SHA-256 fixes in the Git plugin (`git4idea`) of [intellij-community](https://github.com/JetBrains/intellij-community) are tracked under the internal issue IJPL-245165 (not publicly accessible):

- Commit [e5a9f7ac6dd4df73f2e52c689f7445f999a2978b](https://github.com/JetBrains/intellij-community/commit/e5a9f7ac6dd4df73f2e52c689f7445f999a2978b): "[git] Add a way to get repository full hash length (IJPL-245165)"
- Commit [5a6cc0ad10c1a27b5c8e310189e0b3920b81d05b](https://github.com/JetBrains/intellij-community/commit/5a6cc0ad10c1a27b5c8e310189e0b3920b81d05b): "[git] Fix SHA256 handling in index-info format (IJPL-245165)"
- Commit [299bdfec251fd5f07e053a7418ea222479f625e2](https://github.com/JetBrains/intellij-community/commit/299bdfec251fd5f07e053a7418ea222479f625e2): "[git]: Remove fixed length null hash checks (IJPL-245165)"
- Commit [df9d62238cd332356e80798a7ceed5eff13ad172](https://github.com/JetBrains/intellij-community/commit/df9d62238cd332356e80798a7ceed5eff13ad172): "[git] Accept 64 length hashes in full hash checks (IJPL-245165)"
- Commit [9199b491cf9553fbdebacb5978db5d8599c2a97d](https://github.com/JetBrains/intellij-community/commit/9199b491cf9553fbdebacb5978db5d8599c2a97d): "[git] Remove legacy revision number parsing (IJPL-245165)" ("By removing it we fix SHA-256 handling")

## Individual issues

- [IJPL-249434: Creating a patch with a binary file uses SHA1 in SHA256 repo](https://youtrack.jetbrains.com/issue/IJPL-249434) (fixed; affected 2026.3): Fixed in commit [f7aa976c66ff46b6d04897ca19b7f2683551fa26](https://github.com/JetBrains/intellij-community/commit/f7aa976c66ff46b6d04897ca19b7f2683551fa26) on 2026-12-01.
- [IJPL-253313: CLion does not fully handle SHA256 Git repositories](https://youtrack.jetbrains.com/issue/IJPL-253313) (duplicate, affected 2026.2): Clicking a `fixup!` link in the Git log fails in a SHA-256 repository. JetBrains support replied that it is a duplicate of the internal issue IJPL-245714 "Go to hash doesn't work for SHA-256 repo", planned to be fixed in 2026.3.
- [IJPL-245709: Push doesn't work if local repo is SHA-256 and remote is not](https://youtrack.jetbrains.com/issue/IJPL-245709) (open): The push fails with Git's own `fatal: the receiving end does not support this repository's hash algorithm` error.

## Notes

IntelliJ IDEA uses JGit for some Git operations, which currently has limited SHA-256 support. May also fall back to Git CLI for certain operations.

Since mid-2026, JetBrains has been fixing SHA-256 handling in the Git integration (the IJPL-245165 commits above, made in July 2026, are contained in the `263` branch, i.e. 2026.3). Reported SHA-256 bugs exist for 2026.2 and 2026.3 (see Individual issues), and the binary patch fix (IJPL-249434) was only committed on 2026-12-01, so support appears to be partial and still in progress. No official declaration of SHA-256 support was found.
