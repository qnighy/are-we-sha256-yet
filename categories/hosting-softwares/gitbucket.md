## GitBucket

- **Name:** GitBucket
- **Description:** A Git platform powered by Scala with easy installation, high extensibility & GitHub API compatibility
- **Version:** 4.x
- **Homepage:** https://gitbucket.github.io/
- **Repository:** https://github.com/gitbucket/gitbucket
- **Issues:** https://github.com/gitbucket/gitbucket/issues
- **Estimated SHA-256 Support Status:** U: 🔍 Unknown status

## Summary issues and articles

No specific SHA-256 issues or documentation found.

## Individual issues

None at the moment.

## Notes

GitBucket's support for SHA-256 Git repositories has not been documented or verified. GitBucket uses JGit as its underlying Git implementation, as shown in its [build.sbt](https://github.com/gitbucket/gitbucket/blob/master/build.sbt) where it declares dependencies on `org.eclipse.jgit` packages. JGit has known SHA-256 compatibility issues. This dependency relationship warrants investigation. This needs verification.
