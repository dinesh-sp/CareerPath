# Roadmap Standards

## Inventory first
Create a complete selected-career hierarchy: career -> domain -> technology -> topic -> subtopic (arbitrary nesting). Stable unique IDs, display titles, parent IDs, content paths, technology versions, status (stable/legacy/experimental) and authoritative source references are required.

## Relevance
An FDE target may include frontend, backend, databases, enterprise integration, customer discovery, solution architecture, cloud, AI and deployment where relevant, but must not emit an unrelated Full Stack career roadmap.

## Coverage procedure
1. Gather official documentation indexes and reputable supporting sources for the selected version.
2. Map every relevant concept to a node or explicit subsection. Do not silently drop niche topics.
3. Review naming aliases and nested subtopics (e.g. React -> Hooks -> useEffect/useMemo/useRef and other documented hooks).
4. Record excluded concepts with reasons, unresolved items and sources.
5. Compare inventory to content paths before calling a roadmap complete.

## Data contract
`data/roadmap.json` should have `target`, `versionReviewed`, and `nodes` with `id`, `parentId`, `title`, `kind`, `contentPath`, `status`. `contentPath` can be null for grouping nodes only. No unrelated target nodes.
