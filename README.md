# Career Target Roadmap V1.0

An AI-agent-guided **single-career** roadmap generator and static learning site specification. It uses Markdown as source content, JSON for hierarchy, and HTML/CSS/JavaScript for presentation.

## Getting started
1. Give your coding AI agent the repository with `AGENTS.md` as its entry instructions.
2. The agent asks which career target to generate, unless you already supplied one.
3. For example, reply `FDE` and the agent must generate **only FDE-relevant** content and a static website.
4. The agent builds and validates an inventory, then creates detailed topic Markdown in batches, builds the site, tests it and reports gaps.

## Included now
This archive contains **complete planning documentation and starter scaffolding**, not a pre-generated exhaustive career roadmap. The agent must research and generate selected-career content after target selection. The sample `site/` is an initial static shell, not the final roadmap generator.

## Structure
`docs/` requirements and standards; `content/` topic template; `data/` selected target and roadmap schema examples; `generation/` checkpoint; `site/` starter HTML/CSS/JS.

## Important
Do not treat the example shell or empty inventory as 100% complete. Follow `docs/08-TESTING-VALIDATION.md` before claiming completion.
