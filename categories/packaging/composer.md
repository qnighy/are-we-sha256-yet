## Composer

- **Name:** Composer
- **Description:** Dependency manager for PHP
- **Version:** 2.x
- **Homepage:** https://getcomposer.org/
- **Repository:** https://github.com/composer/composer
- **Issues:** https://github.com/composer/composer/issues
- **Estimated SHA-256 Support Status:** U: 🔍 Unknown status

## Summary issues and articles

No specific SHA-256 issues found.

## Individual issues

None at the moment.

## Notes

Composer relies on the system Git installation for Git-based dependencies. It shells out to the `git` command using its `ProcessExecutor` utility ([src/Composer/Util/Git.php](https://github.com/composer/composer/blob/main/src/Composer/Util/Git.php)) rather than using a Git library. While this means it delegates Git operations to the system Git, SHA-256 support also depends on whether Composer itself properly handles 64-character SHA-256 hashes (vs 40-character SHA-1 hashes) in its own code. This needs verification.
