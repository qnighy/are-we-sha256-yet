## VS Code Git integration

- **Name:** Visual Studio Code Git integration
- **Description:** Built-in Git integration in Visual Studio Code
- **Version:** 1.95+
- **Homepage:** https://code.visualstudio.com/
- **Repository:** https://github.com/microsoft/vscode
- **Issues:** https://github.com/microsoft/vscode/issues
- **Estimated SHA-256 Support Status:** D: ❌ Appears to be unsupported

## Summary issues and articles

- [Git - support for SHA256 repository #227281](https://github.com/microsoft/vscode/issues/227281): Tracking issue; closed on 2026-12-04 with the 1.150.0 milestone after the fixes below were merged.

## Individual issues

- [Git - support for SHA256 repository #227281](https://github.com/microsoft/vscode/issues/227281)
- [Source Control Graph does not connect commits in SHA-256 repositories #350571](https://github.com/microsoft/vscode/issues/350571) (closed 2026-12-04)
- [SHA-256 git graph issue #351910](https://github.com/microsoft/vscode/issues/351910) (closed 2026-12-04)
- [PR #351929: git: keep full SHA-256 object IDs when parsing git output](https://github.com/microsoft/vscode/pull/351929) (merged 2026-12-04): Introduces a single `OBJECT_ID` pattern accepting 64- or 40-character IDs for the log, stash, blame, `for-each-ref` and `ls-remote` parsers; lets `git.commitShortHashLength` go up to 64.
- [PR #351934: agentHost: resolve the empty tree in the repository's object format](https://github.com/microsoft/vscode/pull/351934) (merged 2026-12-04)
- [PR #351935: plugins: accept SHA-256 commit pins](https://github.com/microsoft/vscode/pull/351935) (merged 2026-12-04)
- [PR #351939: diff, log: recognize SHA-256 object IDs in the grammars](https://github.com/microsoft/vscode/pull/351939) (merged 2026-12-04, marked as fixing #227281)
- Earlier community PRs [#317363](https://github.com/microsoft/vscode/pull/317363) and [#327494](https://github.com/microsoft/vscode/pull/327494) were closed without being merged.

## Notes

VS Code's Git integration relies on the Git CLI for most operations, but has hardcoded assumptions about commit hash length being 40 characters (SHA-1).

Known issues with SHA-256 repositories (as of [issue #227281](https://github.com/microsoft/vscode/issues/227281), opened August 2024):
1. Each commit is shown as if it is a separate branch
2. "Copy Commit ID" copies only the last 40 hex characters of the 64-character SHA-256 hash (making it unusable as a prefix)
3. Multiple places in the `vscode.git` extension assume 40-character hashes

On 2026-12-04, the VS Code team merged a series of fixes ([#351929](https://github.com/microsoft/vscode/pull/351929), [#351934](https://github.com/microsoft/vscode/pull/351934), [#351935](https://github.com/microsoft/vscode/pull/351935), [#351939](https://github.com/microsoft/vscode/pull/351939)) and closed [issue #227281](https://github.com/microsoft/vscode/issues/227281) with the 1.150.0 milestone. According to PR #351929, the 40-character parsers had broken the Source Control graph, Copy Commit ID, Open Changes, the branch and tag pickers, stashes, the Timeline and blame. As of 2026-12-05, the latest stable release is [1.149.0](https://github.com/microsoft/vscode/releases/tag/1.149.0), which does not contain these fixes, so the status is kept as unsupported until 1.150.0 ships.
