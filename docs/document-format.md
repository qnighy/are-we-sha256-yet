# Software entry document format

Each software entry is a markdown file within the appropriate category directory under `categories/` (create the directory if it doesn't exist yet, e.g. `categories/bindings/`). The filename is derived from the software name, e.g. `categories/core/jgit.md`.

## Support Status Legend

- A: ✅ Support has been officially declared
- B: 🟢 Appears to be supported
- C: 🟡 Appears to be partially supported or feature-flagged
- D: ❌ Appears to be unsupported
- U: 🔍 Unknown status

## Template

```markdown
# Software Name

## Support Status: [A/B/C/D/U]

Brief summary of the support status.

## Summary issues and articles

External resources that discuss SHA-256 support, each with a brief description of what it contains:

- GitHub issues/PRs, with issue numbers, titles, and URLs
- Official documentation or release notes mentioning SHA-256
- Blog posts, mailing list threads, or forum discussions
- Specific commits or source files on GitHub/GitLab

If no external resources exist, state exactly "No specific SHA-256 issues or documentation found." and nothing else.

## Implementation Details

Technical details of how SHA-256 is (or isn't) supported: limitations, configuration requirements, and source links showing the relevant behavior.

## Notes

Additional context: known issues or workarounds, why a status is uncertain (for U ratings), and a summary of any manual testing findings.

## Manual testing

Hands-on testing of the software with SHA-256 Git repositories. Include the version tested, the scenario, the outcome (success/failure), and exact error messages on failure. Omit this section entirely if no manual testing was performed.
```

## Section placement

"Summary issues and articles" is exclusively for citations to external resources. Manual testing results go in "Manual testing" (and may be summarized in "Notes"); our own analysis and conclusions go in "Notes".

Example — a manual testing result belongs in "Manual testing", not "Summary issues and articles":

```markdown
## Summary issues and articles

No specific SHA-256 issues or documentation found.

## Notes

Based on manual testing, npm CLI properly handles SHA-256 Git repositories.

## Manual testing

npm 11.6.1 was able to install a package from a SHA-256 Git repository without errors.
```
