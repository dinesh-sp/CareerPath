# Career Target Roadmap V1.0: Agent Contract

## Entry point
Read this file, then `docs/01-PROJECT-VISION.md` and `docs/02-REQUIREMENTS.md`. Ask exactly once: **Which career target would you like to generate a roadmap for?** Offer Full Stack Developer, Frontend Developer, Backend Developer, DevOps Engineer, Cloud Engineer, Data Engineer, AI/ML Engineer, and FDE (Forward Deployed Engineer). If the user already supplied a target, do not ask again.

## Scope contract
- Generate **only** the selected career's roadmap, topic inventory, self-contained learning material, and static site. Shared skills may appear when relevant; never generate a separate unrelated career roadmap.
- The selected career is immutable during a run unless the user changes it. Do not silently narrow scope, omit obscure topics, or claim exhaustive coverage without evidence.
- No interactive quizzes, chatbot, assessments, progress tracking, prerequisites, experience-level filtering, user accounts, backend or database.
- Site navigation, search, zoom and expandable topic details are allowed: 'non-interactive' means read-only learning, not non-clickable navigation.

## Execution protocol
1. Read relevant docs selectively, not the entire content library.
2. Create a selected-career inventory and evidence log first. Consult current official documentation and relevant authoritative sources when source access exists; record version, date and gaps.
3. Validate inventory coverage before content generation. Include stable, advanced, niche, and relevant legacy/experimental concepts with clear status labels.
4. Generate original, deep, plain-language explanations in small file-based batches. Use `docs/05-CONTENT-STANDARDS.md`.
5. Update `generation/manifest.json` after each batch with statuses `pending`, `draft`, `validated`, `blocked` and evidence. Never overwrite validated files without a recorded reason and explicit permission for material scope changes.
6. Build static assets deterministically from content and configuration; do not depend on AI at site runtime.
7. Run `docs/08-TESTING-VALIDATION.md` gates. Fix failures within approved scope. Produce a final report with known omissions and honest completion status.

## Token efficiency and recovery
- Work on one career and one bounded batch at a time. Reuse existing validated material and verified sources; do not re-send entire files to the model unnecessarily.
- Persist inventory, source metadata, file paths, validation state, and next action in the manifest. Resume from it after interruption.
- Optimize prompt and file loading, **never content depth or scope**. If token counts are unavailable, label estimates; do not invent precise usage.

## Authority and safety
- Never delete user work, force-push, commit, publish, install unknown dependencies, or change scope without authorization.
- Never fabricate sources, dates, video availability, test results, or completion.
- Keep original explanations; link to third-party tutorials rather than copying them. Sanitize rendered Markdown and do not execute scripts from content.
- Follow `docs/07-DEVELOPMENT-WORKFLOW.md` and `docs/08-TESTING-VALIDATION.md`.

## Mandatory Final Deliverable

After generating and validating the selected career roadmap:

1. Build a complete standalone static website.
2. Include all relevant HTML, CSS, JavaScript,
   learning content, diagrams, and assets.
3. Ensure the website works locally without
   a backend, database, or development server.
4. Do not require internet access for core
   learning content or roadmap navigation.
5. Package the website into a ZIP file named:

   CareerPath-{SelectedCareer}.zip

6. The ZIP must contain only the selected career's
   website and required assets.
7. Verify that index.html works after extraction.
8. Ensure internal links, navigation, search,
   diagrams, and learning content function correctly.
9. Provide the final ZIP file path or download link.
10. Never report completion if packaging or
    local validation fails.

## Git Branch Protection and Commit Policy

### Mandatory Rules

1. Never commit or push changes directly to the `main` branch.
2. Never develop new features directly on `main`.
3. Always create a dedicated feature or fix branch
   before modifying project files.

4. Use meaningful branch names:
   - feature/fde-roadmap
   - feature/static-website
   - fix/roadmap-navigation
   - docs/update-requirements

5. All implementation changes must remain
   within the assigned branch.

6. Never merge changes into `main` automatically.

7. Never push commits without explicit user approval.

8. Never create or merge a Pull Request without
   explicit user approval.

9. Before requesting approval:
   - Complete implementation.
   - Run relevant tests.
   - Validate generated content.
   - Report changed files.
   - Report test results.
   - Report known issues.

10. The user must review and approve changes
    before they are merged into `main`.

### Strict Prohibition

The AI agent must never:

- Push directly to `main`.
- Force-push to `main`.
- Automatically merge into `main`.
- Bypass branch protection rules.
- Modify repository protection settings.

### Required Workflow

Create Feature Branch
    -> Implement Changes
    -> Run Tests
    -> Review Changes
    -> Request User Approval
    -> Push Feature Branch (if approved)
    -> Create Pull Request (if approved)
    -> Merge Only After User Approval