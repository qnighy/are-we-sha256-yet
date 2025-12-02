## Swift Package Manager

- **Name:** Swift Package Manager
- **Description:** The official package manager for Swift
- **Version:** 6.x
- **Homepage:** https://www.swift.org/package-manager/
- **Repository:** https://github.com/apple/swift-package-manager
- **Issues:** https://github.com/apple/swift-package-manager/issues
- **Estimated SHA-256 Support Status:** U: 🔍 Unknown status

## Summary issues and articles

No specific SHA-256 issues found.

## Individual issues

None at the moment.

## Notes

Swift Package Manager relies on libgit2 for Git operations. While libgit2 has experimental SHA-256 support (behind the EXPERIMENTAL_SHA256 flag), this does not automatically mean Swift Package Manager supports SHA-256 repositories. The support depends on both the libgit2 version/build configuration used and whether Swift Package Manager itself properly handles 64-character SHA-256 hashes (vs 40-character SHA-1 hashes) in its own code. This needs verification.
