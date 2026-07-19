# AGENTS.md

This file is a documentation file describing the contents and purpose of the repository, along with instructions for LLM-based agents to interact with it.

## Repository Summary

This repository collects Git ecosystem statuses on SHA-256 object hashes, which is going to be the new default for repositories created in Git 3.0.

## CRITICAL RULES FOR AI AGENTS

**NEVER**:
- Fabricate commit hashes, URLs, issue numbers, or any citations
- Assume support based on dependencies alone (dependencies' SHA-256 support does NOT imply the dependent software supports it)
- Create citations from patterns or memory without verification
- Rate software as B (supported) or A (officially supported) without explicit, verified evidence
- Use truncated or partial commit hashes
- Put manual testing results, our own summaries, or internal findings in "Summary issues and articles" section

**ALWAYS**:
- Use tools (curl, gh, grep, GitHub API) to verify all evidence before citing
- Mark status as U (Unknown) when evidence is uncertain or absent
- State "No specific evidence found" explicitly when no evidence exists
- Test all URLs and links before including them in documentation
- Verify commit SHAs exist via GitHub API before citing them
- Show your verification process when documenting
- Put manual testing results ONLY in "Manual testing" section, never in "Summary issues and articles"

## Scopes

This repository focuses exclusively on SHA-256 **Git object hashes** (the hash function used for Git objects like commits, trees, blobs, and tags).

**Out of scope:**
- SHA-1 collision detection (although related to SHA-256 issues)
- SSH key algorithms (rsa-sha2-256, rsa-sha2-512, etc.) - these are for authentication, not Git object hashes
- Other cryptographic uses of SHA-256 that are unrelated to Git's object format

## Project Structure

This repository is organized as follows:

- **`AGENTS.md`**: This file, containing documentation and instructions for LLM-based agents
- **`README.md`**: Main project documentation and overview
- **`softwares-todo.md`**: Master list of software to evaluate, organized by category
- **`categories/`**: Directory containing detailed documentation for software by category
  - **`core/`**: Core Git implementations
    - `libgit.md`: Documentation for the official Git implementation
    - `libgit2.md`: Documentation for libgit2 library
  - (Additional category directories will be created as software entries are documented)
- **`.github/`**: GitHub-specific configuration
  - `copilot-instructions.md`: Instructions for GitHub Copilot integration

### Documentation Structure

Each software entry is documented in a markdown file within the appropriate category directory under `categories/`. See [docs/document-format.md](./docs/document-format.md) for the file format.

The `softwares-todo.md` file serves as a master checklist, with completed items marked with strikethrough (~) when they have been properly documented in the `categories/` directory.

## Documentation Update Instructions

When adding or updating software documentation in this repository, follow these steps:

### 1. Research the Software

1. **Search for evidence of SHA-256 support or issues**:
   - Check official documentation, release notes, and changelogs
   - Search the project's issue tracker or bug database for SHA-256 related issues
   - Look for community forums, discussion boards, or support channels where users report problems
   - Search for terms like "SHA-256", "SHA256", "sha256", "object format", "hash function", etc.
   - Pay special attention to open issues reporting bugs or missing features related to SHA-256

2. **Evaluate the evidence**:
   - Official declarations of support are strongest evidence (A or B rating)
   - Open issues with specific bugs indicate partial or no support (C or D rating)
   - Lack of any discussion may indicate unknown status (U rating)
   - Consider the implementation details (e.g., dependencies on libraries with known support status)
   - **Important**: Having SHA-256 support in a dependency does NOT automatically imply the dependent software supports SHA-256, as there is a fair chance that software hardcodes commit hash lengths or makes other SHA-1 assumptions. Each software must be evaluated independently.

### 2. Verify All Evidence

**Before citing any evidence, you MUST verify it exists:**

1. **For commit SHAs**:
   - Verify via GitHub API: `curl https://api.github.com/repos/{owner}/{repo}/commits/{sha}`
   - Never use truncated hashes
   - If verification fails, do NOT cite it

2. **For issues/PRs**:
   - Verify via GitHub API or web interface
   - Provide issue number, title, and URL
   - Confirm the issue content is relevant to SHA-256

3. **For URLs and documentation**:
   - Test that links are accessible
   - Verify the content actually discusses SHA-256 support

4. **When evidence cannot be found or verified**:
   - Set status to U (Unknown)
   - State "No specific SHA-256 issues or documentation found" in Summary section
   - Do NOT fabricate or assume evidence

**Verification Checklist**:
- [ ] All URLs tested and accessible
- [ ] Commit SHAs verified via API calls
- [ ] Issue numbers confirmed to exist and be relevant
- [ ] No evidence fabricated, assumed, or inferred
- [ ] Status reflects actual verified findings

### 3. Update the Software Entry

1. **Create or update the documentation file**:
   - Navigate to the appropriate category directory under `categories/`
   - Create the directory if it doesn't exist (e.g., `categories/bindings/`)
   - Create or update the markdown file for the software (e.g., `categories/core/jgit.md`)

2. **Structure the documentation file** following the format in [docs/document-format.md](./docs/document-format.md).

3. **Mark as completed in softwares-todo.md**:
   - Add strikethrough (~) around the software name to indicate completion
   - Example: `~JGit~ done`

### 4. Reflect the Changes in README.md

1. **Add the software to the appropriate category table**:
   - Find the corresponding category section (e.g., "## Category: Core Git Implementations")
   - Add a new row to the table with the software name, link to documentation, and status
   - Format: `|[Software Name](./categories/category/filename.md)|Status: Emoji Description|`

2. **Create new category sections if needed**:
   - If this is the first software documented in a category, create a new section:
   ```markdown
   ## Category: Category Name

   |Software|Status|
   |---|---|
   |[Software Name](./categories/category/filename.md)|Status: Emoji Description|
   ```

3. **Maintain alphabetical order**:
   - Keep software entries within each category sorted alphabetically
   - Keep category sections in the order defined in this AGENTS.md file

### Example Workflow

For adding JGit documentation:

1. Research JGit for SHA-256 support:
   - Search GitHub issues: https://github.com/eclipse-jgit/jgit/issues
   - Search for "SHA-256" or "SHA256" in issue tracker
   - Check official documentation and release notes
   - Review any reported bugs or feature requests
2. Create `categories/core/jgit.md` with proper documentation including links to relevant issues
3. Update `softwares-todo.md`: change `JGit` to `~JGit~ done`
3. Update `README.md`: add `|[JGit](./categories/core/jgit.md)|D: ❌ Appears to be unsupported|` to the Core Git Implementations table

## Estimated SHA-256 Support Status Legend

- A: ✅ Support has been officially declared
- B: 🟢 Appears to be supported
- C: 🟡 Appears to be partially supported or feature-flagged
- D: ❌ Appears to be unsupported
- U: 🔍 Unknown status

## Classification of Git-related software

Git-related software are classified into categories. The full list of categories and their descriptions is maintained in [docs/categories.md](./docs/categories.md).
