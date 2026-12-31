# Architecture

## Source of truth
- `data/selected-target.json`: one selected career.
- `data/roadmap.json`: selected career tree with stable IDs and content paths.
- `content/`: original Markdown topic pages, reusable where appropriate.
- `generation/manifest.json`: inventory and validation checkpoint.
- `site/`: static HTML, CSS, JS assets.

## Recommended pipeline
1. Agent builds selected target inventory, with authoritative source evidence.
2. Agent writes validated Markdown in batches.
3. A deterministic local build converts Markdown to sanitized HTML or prebuilt JSON content and generates the roadmap/search index.
4. Static site serves only generated content; no runtime model or API required.

Use a trusted Markdown parser and sanitizer when implementing the build. Avoid unsafe `innerHTML` with untrusted raw Markdown. Pin dependency versions and keep generated output separate from source. A local file opened with `file://` may not load fetched assets; use a local static server for development or generate self-contained pages.

## Scalability
Lazy-load selected topic pages. Keep inventory metadata separate from full prose. Generate stable URLs/anchors. Share canonical concepts across branches only when relevant to selected career.
