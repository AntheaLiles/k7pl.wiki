# K7PL wiki publication

- Canonical source: wiki/ at commit ede6d3654900 (https://github.com/AntheaLiles/k7pl/commit/ede6d3654900e3050f554a983d0c9eb54395bb57).
- Source of truth: the repository, changed through pull requests.
- Export scope: every file below wiki/ except wiki/archives/** and the temporary _migration-matrix.md.
- Markdown pages use deterministic, collision-checked wiki names; source paths and SHA-256 hashes are recorded in Publication-manifest.json.
- Non-Markdown files are copied under assets/ and hashed in the manifest.
- Links to excluded archive files point back to the immutable source commit.
- Each publication replaces wiki files with generated output; Git history is retained and no force-push is used.

## Export counts

- Markdown source pages: 16
- Non-Markdown resources: 2
- Generated indexes: 1
- Excluded directory: wiki/archives/

The manifest records source paths, output paths, source digests, and published digests. It does not claim that GitHub's renderer validates Markdown semantics or external URLs.
