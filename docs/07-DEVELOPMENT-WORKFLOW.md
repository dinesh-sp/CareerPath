# Development Workflow

1. **Intake:** read `AGENTS.md`; ask target only if missing.
2. **Plan:** lock selected career; define relevant domains; record decisions and boundaries.
3. **Inventory:** enumerate technologies/topics/subtopics; research authoritative current indexes; record version and evidence.
4. **Review:** compare inventory against sources; log ambiguities, exclusions and unresolved gaps.
5. **Generate:** write original topic Markdown in small batches; validate each; persist status in manifest. Do not shrink scope to save tokens.
6. **Build:** create deterministic static HTML/CSS/JS pages and index for the selected target.
7. **Validate:** run coverage, content, links, source, security, navigation and responsive checks; report failures.
8. **Handoff:** deliver site files, selected target, inventory, manifest, validation report, remaining work and token report (actual if provided, otherwise estimated/unknown).

## Recovery
Read the manifest first; skip validated content unless invalidated by an explicit source or requirement change. Preserve existing work. Failed or blocked topics remain visible in final report. Never claim completed if known gaps remain.

## Change control
Changes to target, scope, approved validated content, or publishing require human authorization. No autonomous commits or deployment.

## Git Workflow and Branch Safety

1. Confirm the current Git branch before development.
2. If the current branch is `main`, create a new
   feature branch before making changes.
3. Perform all development on the feature branch.
4. Run tests and validation before requesting approval.
5. Do not commit or push without user authorization.
6. Push only the approved feature branch.
7. Create a Pull Request only with user approval.
8. Never merge into `main` without user approval.
9. Never bypass repository branch protection.
10. Include the branch name, changed files,
    validation results, and remaining issues
    in the final handoff report.