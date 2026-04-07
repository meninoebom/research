# Research

Research projects carried out by AI tools. Each directory is a self-contained investigation.

## Structure

Each research project is a subdirectory containing:
- `notes.md` — Running log of what was tried, what worked, what didn't
- `README.md` — Final report summarizing findings, with code examples and analysis
- Supporting code/data files as needed

## Development Workflow

Use judgment to plan appropriately for the task:
- Simple changes: just implement directly.
- Larger changes: think through the approach before coding.
  Write a brief plan as a comment in the PR or in a scratch file,
  then implement.
- Always create a feature branch, commit with descriptive messages
  referencing the issue, and create a PR.

## Code Quality

- Write tests first when possible. Prefer test-driven development.
- Run quality checks before committing: tests, linting, type checking.
- Do not commit broken code. If tests fail, fix them before committing.
- Keep commits focused — one logical change per commit.

## Conventions

- Directory names: kebab-case describing the research topic (e.g., `sqlite-performance-comparison/`)
- Only commit original work — no full copies of external repos, only diffs
- Include methodology: what was the question, what was tried, what was found
- Note limitations and areas for further investigation
- Every project should be understandable on its own without context from other projects

## After Completing Work

Before wrapping up a non-trivial PR, self-assess:
- What was the hardest decision or trickiest problem?
- Did anything surprise you or require a workaround?
- Would a future session benefit from knowing this?
If yes, update CLAUDE.md with the pattern or gotcha.
