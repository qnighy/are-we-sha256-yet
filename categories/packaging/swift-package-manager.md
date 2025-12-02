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

Swift Package Manager shells out to the system Git CLI for Git operations. The [GitRepository.swift source code](https://github.com/apple/swift-package-manager/blob/main/Sources/SourceControl/GitRepository.swift) shows it uses `GitShellHelper` to execute git commands via `AsyncProcess` rather than using a Git library. While this means it delegates Git operations to the system Git, SHA-256 support also depends on whether Swift Package Manager itself properly handles 64-character SHA-256 hashes (vs 40-character SHA-1 hashes) in its own code. This needs verification.
