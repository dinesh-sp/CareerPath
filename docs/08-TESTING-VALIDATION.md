# Testing and Validation

## Pass/fail gates
- **Scope:** selected target only; shared relevant topics allowed; no unrelated career pages.
- **Inventory:** each known relevant topic and subtopic mapped to a node or subsection; missing items = fail. Log evidence, versions, and limitations. No absolute guarantee of future completeness.
- **Content:** every leaf topic has original deep explanations, applicable examples/scenarios, interview Q&A with V.IMP/IMP/ADV tags, and references. No link-only pages or placeholder prose.
- **Sources:** verify official links and available videos, matching topic and version; check date and publisher. Missing 3-5 videos is a documented exception, never a fabricated pass.
- **Code:** validate runnable examples where feasible; document environment assumptions.
- **Build:** repeated builds from identical sources produce consistent outputs (excluding intentional timestamps); no broken internal links or duplicate IDs.
- **UX:** keyboard navigation, responsive widths, breadcrumbs, search, diagrams/text alternatives and browser navigation.
- **Security:** sanitized Markdown/HTML, no executable content injection or unsafe external scripts.
- **Recovery:** interrupted batches resume without losing validated content.

## Final report
Include target, versions, inventory counts, validated/draft/blocked counts, omissions, unresolved source gaps, tests executed and outcomes, changes made, and actual/estimated/unknown token usage. If any gate fails, mark **INCOMPLETE**, not 100%.
