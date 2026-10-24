# K7PL wiki publication

- Canonical source: docs/ at commit dad97976663e (https://github.com/AntheaLiles/k7pl/commit/dad97976663e40a8d170a4110e24f0634c2b4806).
- Source of truth: the repository, changed through pull requests.
- Export scope: every file below docs/ except docs/archives/**.
- Markdown pages use deterministic, collision-checked wiki names; source paths and SHA-256 hashes are recorded in Publication-manifest.json.
- Non-Markdown files are copied under assets/ and hashed in the manifest.
- Links to excluded archive files point back to the immutable source commit.
- Each publication replaces wiki files with generated output; Git history is retained and no force-push is used.

## Export counts

- Markdown source pages: 269
- Non-Markdown resources: 10
- Generated indexes: 14
- Excluded directory: docs/archives/

The manifest records source paths, output paths, source digests, and published digests. It does not claim that GitHub's renderer validates Markdown semantics or external URLs.
