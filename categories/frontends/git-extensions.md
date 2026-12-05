## Git Extensions

- **Name:** Git Extensions
- **Description:** Open source Git GUI for Windows
- **Homepage:** https://gitextensions.github.io/
- **Repository:** https://github.com/gitextensions/gitextensions
- **Issues:** https://github.com/gitextensions/gitextensions/issues
- **Estimated SHA-256 Support Status:** D: ❌ Appears to be unsupported

## Summary issues and articles

None found at the moment.

## Individual issues

- [SHA-256 support · Issue #5483 · gitextensions/gitextensions](https://github.com/gitextensions/gitextensions/issues/5483)
- [[WIP] Read repositories with sha256 object format · PR #11707 · gitextensions/gitextensions](https://github.com/gitextensions/gitextensions/pull/11707) (draft, not merged)

## Notes

Git Extensions wraps the Git CLI for its operations. The [GitModule.cs source code](https://github.com/gitextensions/gitextensions/blob/master/src/app/GitCommands/Git/GitModule.cs) shows it executes Git commands through `GitCommandRunner` and `Executable` wrappers that call the git executable. However, Git Extensions parses object IDs itself, and a maintainer [stated](https://github.com/gitextensions/gitextensions/issues/5483#issuecomment-2075836659) that it internally stores object IDs as SHA-1, so SHA-256 repositories do not work. As of [November 2026](https://github.com/gitextensions/gitextensions/issues/5483#issuecomment-6617442270), some `ObjectId` refactoring that can be seen as preparation has been merged in v7, but SHA-256 support remains in the draft PR #11707 with no detailed plan yet.
