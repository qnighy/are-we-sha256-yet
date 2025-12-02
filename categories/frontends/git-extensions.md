## Git Extensions

- **Name:** Git Extensions
- **Description:** Open source Git GUI for Windows
- **Homepage:** https://gitextensions.github.io/
- **Repository:** https://github.com/gitextensions/gitextensions
- **Issues:** https://github.com/gitextensions/gitextensions/issues
- **Estimated SHA-256 Support Status:** U: 🔍 Unknown status

## Summary issues and articles

None found at the moment.

## Individual issues

- [SHA-256 support · Issue #5483 · gitextensions/gitextensions](https://github.com/gitextensions/gitextensions/issues/5483)

## Notes

Git Extensions wraps the Git CLI for its operations. The [GitModule.cs source code](https://github.com/gitextensions/gitextensions/blob/master/src/app/GitCommands/Git/GitModule.cs) shows it executes Git commands through `GitCommandRunner` and `Executable` wrappers that call the git executable. SHA-256 support would depend on the underlying Git installation.
