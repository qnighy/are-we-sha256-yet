## Bundler

- **Name:** Bundler
- **Description:** Dependency manager for Ruby projects
- **Version:** 2.x
- **Homepage:** https://bundler.io/
- **Repository:** https://github.com/rubygems/rubygems
- **Issues:** https://github.com/rubygems/rubygems/issues
- **Estimated SHA-256 Support Status:** B: 🟢 Appears to be supported

## Summary issues and articles

No specific SHA-256 issues found.

## Individual issues

None at the moment.

## Notes

Bundler relies on the system Git installation for Git-based gem dependencies. It shells out to the `git` command using `Open3.capture3` ([bundler/lib/bundler/source/git/git_proxy.rb](https://github.com/rubygems/rubygems/blob/master/bundler/lib/bundler/source/git/git_proxy.rb)) rather than using a Git library. While this means it delegates Git operations to the system Git, SHA-256 support also depends on whether Bundler itself properly handles 64-character SHA-256 hashes (vs 40-character SHA-1 hashes) in its own code. This needs verification.

## Manual testing

Manual testing showed that Bundler 2.6.2 was able to install a package from a SHA-256 Git repository without errors, and Gemfile.lock contained the full SHA-256 commit hash.
