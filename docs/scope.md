# Scope

This repository focuses exclusively on SHA-256 **Git object hashes** (the hash function used for Git objects like commits, trees, blobs, and tags).

**Out of scope:**
- SHA-1 collision detection (although related to SHA-256 issues)
- SSH key algorithms (rsa-sha2-256, rsa-sha2-512, etc.) - these are for authentication, not Git object hashes
- Other cryptographic uses of SHA-256 that are unrelated to Git's object format
