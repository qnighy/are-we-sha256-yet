## VS Code Git integration

- **Name:** Visual Studio Code Git integration
- **Description:** Built-in Git integration in Visual Studio Code
- **Version:** 1.95+
- **Homepage:** https://code.visualstudio.com/
- **Repository:** https://github.com/microsoft/vscode
- **Issues:** https://github.com/microsoft/vscode/issues
- **Estimated SHA-256 Support Status:** D: ❌ Appears to be unsupported

## Summary issues and articles

None found at the moment.

## Individual issues

- [Git - support for SHA256 repository #227281](https://github.com/microsoft/vscode/issues/227281)

## Notes

VS Code's Git integration relies on the Git CLI for most operations, but has hardcoded assumptions about commit hash length being 40 characters (SHA-1).

Known issues with SHA-256 repositories (as of [issue #227281](https://github.com/microsoft/vscode/issues/227281), opened August 2024):
1. Each commit is shown as if it is a separate branch
2. "Copy Commit ID" copies only the last 40 hex characters of the 64-character SHA-256 hash (making it unusable as a prefix)
3. Multiple places in the `vscode.git` extension assume 40-character hashes

The issue has been assigned and is in the "On Deck" milestone, indicating it's under consideration for upcoming releases. A VS Code team member acknowledged that multiple places need to be updated to handle SHA-256 commit hashes.
