## LazyGit

- **Name:** LazyGit
- **Description:** Simple terminal UI for git commands
- **Homepage:** https://github.com/jesseduffield/lazygit
- **Repository:** https://github.com/jesseduffield/lazygit
- **Issues:** https://github.com/jesseduffield/lazygit/issues
- **Estimated SHA-256 Support Status:** C: 🟡 Appears to be partially supported or feature-flagged

## Summary issues and articles

None found at the moment.

## Individual issues

- [No files shown in Commit pane for the initial commit in SHA-256 repos · Issue #5385 · jesseduffield/lazygit](https://github.com/jesseduffield/lazygit/issues/5385) (open)
- Proposed fixes (none merged as of December 2026):
  - [fix: resolve empty tree OID for SHA-256 repos · PR #5409](https://github.com/jesseduffield/lazygit/pull/5409) (closed without merging)
  - [fix: use correct empty tree hash for SHA-256 repos · PR #5434](https://github.com/jesseduffield/lazygit/pull/5434) (open)
  - [Fix empty tree hash for SHA-256 repos · PR #5505](https://github.com/jesseduffield/lazygit/pull/5505) (open)

## Notes

According to issue #5385 (lazygit 0.60.0, Git 2.53.0), lazygit generally works with SHA-256 repositories, but diffing the root commit fails because lazygit uses the hardcoded SHA-1 empty tree hash (`4b825dc642cb6eb9a060e54bf8d69288fbee4904`) as the root commit's parent, so the Commit pane shows no files for the initial commit.
