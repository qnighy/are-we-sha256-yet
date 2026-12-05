## LibGit2Sharp

- **Name:** LibGit2Sharp
- **Description:** .NET bindings for libgit2
- **Version:** 0.32.0
- **Bindings for:** libgit2
- **Homepage:** https://github.com/libgit2/libgit2sharp
- **Repository:** https://github.com/libgit2/libgit2sharp
- **Issues:** https://github.com/libgit2/libgit2sharp/issues
- **Estimated SHA-256 Support Status:** D: ❌ Appears to be unsupported

## Summary issues and articles

- [SHA-256 repository support · libgit2/libgit2 · Discussion #5840](https://github.com/libgit2/libgit2/discussions/5840)
- [sha256 not yet supported · Issue #2153 · libgit2/libgit2sharp](https://github.com/libgit2/libgit2sharp/issues/2153): Opening a SHA-256 repository with LibGit2Sharp 0.31.0 (LibGit2Sharp.NativeBinaries 2.0.323) fails with `LibGit2SharpException: unknown object format 'sha256'` (open, no maintainer response).

## Individual issues

None at the moment.

## Notes

As LibGit2Sharp is a .NET binding for libgit2, its SHA-256 support depends on the underlying libgit2 library. Since libgit2 has experimental SHA-256 support behind the `EXPERIMENTAL_SHA256` build-time feature flag, However, LibGit2Sharp itself hardcodes 20-byte object IDs: the interop structs `git_oid` / `GitOid` define `Size = 20` ([`LibGit2Sharp/Core/GitOid.cs`](https://github.com/libgit2/libgit2sharp/blob/eaa698d078941fd5e3cc82b59b885cd35d8cc0f8/LibGit2Sharp/Core/GitOid.cs#L5-L25)), and `ObjectId` derives its raw and hex sizes from it. The official native binaries are not built with `EXPERIMENTAL_SHA256`, and issue #2153 confirms that SHA-256 repositories cannot be opened.
