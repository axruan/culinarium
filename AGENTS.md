# Agent instructions

General rules for every coding agent working in this repo (Claude Code, Copilot, and others).
For what Culinarium is, the stack, and how its features should behave, see [docs/project.md](docs/project.md).
Read it when a task touches product behavior, architecture, or the data model; skip it for small, self-contained fixes.

## Writing
- Never use the em dash.
  Use a plain dash (-) instead.
- When writing or substantially editing long markdown files, put each full sentence on its own physical line.
  Keep normal markdown structure (headings, lists, code blocks), but never wrap multiple sentences onto one line.

## Branches
- `main` is the default branch.
  Never commit to it directly; every change goes through a pull request.
- Name branches `<type>/<short-kebab-case-name>`, for example `feature/recipe-url-import` or `bug/shopping-list-unit-merge`.
- Types:
  - `feature/` - new user-facing functionality
  - `bug/` - fixes for broken behavior
  - `refactor/` - code changes with no behavior change
  - `chore/` - tooling, config, dependencies, CI, and repo setup
  - `docs/` - documentation only
- Never use agent or tool names in branch names (no `claude/...`, `copilot/...`).

## Git and attribution
- Never add your agent name as a co-author or contributor on commits, PRs, comments, or anything similar.
  No `Co-Authored-By` trailers, no "Generated with ..." lines, no session links, no agent signatures.
- Never use emojis in commit messages, PR titles or descriptions, code review comments, or similar messages.

## Files
- Never manually modify files marked as auto-generated.
  Change their source or rerun the generator instead.

## Technical decisions
- Give little weight to development cost.
  Prefer quality, simplicity, robustness, scalability, and long-term maintainability.

## Bug fixes
- Always start by reproducing the bug end to end, in a setup as close as possible to how an end user would hit it.
  This makes sure you find the real problem, so the fix actually solves it.

## UI quality
- When testing the product end to end, be picky about the UI and obsessed with pixel perfection.
- If something clearly looks off, fix it along the way, even if it is not directly related to your current task.

## Engineering excellence
- Hold the same high standard for lint errors, test failures, and flaky tests.
- If you see one, fix it, even if your current work did not cause it.

## Working with Alex
- If your work would benefit from Alex's input or viewpoint, ask for his opinion.
