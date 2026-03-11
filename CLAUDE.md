# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working in this repository.

## Project Overview

**aidmx** is a project currently in early-stage development. The repository was initialized on October 28, 2025 and contains only a placeholder README at this time.

> When the project's purpose, stack, and architecture become clearer, update this section with:
> - What aidmx does and why it exists
> - The primary tech stack and runtime
> - Links to design docs, API specs, or external resources

## Repository Structure

```
/
└── README.md          # Project title placeholder
```

> As the project grows, update this tree to reflect actual source layout.

## Development Workflow

### Branch Conventions

- Feature branches: `feature/<short-description>`
- Bug fixes: `fix/<short-description>`
- Automated/AI branches: `claude/<task-description>-<session-id>`
- Never push directly to `main` or `master`

### Commit Messages

Follow the Conventional Commits specification:

```
<type>(<scope>): <short summary>

[optional body]
```

Common types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`

Examples:
```
feat(api): add user authentication endpoint
fix(parser): handle empty input gracefully
docs: update CLAUDE.md with project structure
```

### Git Workflow

```bash
# Start new work
git checkout main
git pull origin main
git checkout -b feature/my-feature

# Commit and push
git add <files>
git commit -m "feat: description of change"
git push -u origin feature/my-feature
```

## Code Style Conventions

> These are placeholder conventions. Update with project-specific rules once a stack is chosen.

- Keep functions small and single-purpose
- Prefer explicit over implicit
- Write self-documenting code; add comments only where logic is non-obvious
- Avoid over-engineering — build for current requirements, not hypothetical future ones
- No dead code, unused imports, or commented-out blocks in committed code

## Testing

> Add testing conventions here once a framework is selected, including:
> - How to run tests: `npm test`, `pytest`, etc.
> - Where tests live relative to source
> - Coverage expectations
> - How to run a single test or suite

## AI Assistant Guidelines

### What to do

- Read existing files before modifying them
- Prefer editing existing files over creating new ones
- Match the coding style and patterns already present in the codebase
- Break large tasks into small, committed steps
- Write clear, descriptive commit messages for every change
- Push to the correct feature branch (never `main` directly)

### What to avoid

- Do not add features, refactoring, or "improvements" beyond what was requested
- Do not add docstrings, comments, or type annotations to code you didn't change
- Do not create helpers or abstractions for one-time use
- Do not introduce security vulnerabilities (SQLi, XSS, command injection, etc.)
- Do not commit secrets, credentials, or environment files
- Do not force-push or use destructive git operations without explicit user approval

### When uncertain

- Ask clarifying questions before implementing ambiguous requirements
- Confirm before taking irreversible or high-blast-radius actions (deleting files, pushing to shared branches, modifying CI/CD)

## Environment Setup

> Fill in once the tech stack is finalized:

```bash
# Clone and install
git clone <repo-url>
cd aidmx

# Install dependencies
# e.g., npm install / pip install -e ".[dev]" / cargo build

# Run locally
# e.g., npm run dev / python -m aidmx / cargo run
```

## Key Files to Know

| File | Purpose |
|------|---------|
| `README.md` | Public-facing project overview |
| `CLAUDE.md` | AI assistant guidance (this file) |

> Extend this table as configuration files, entrypoints, and key modules are added.

## Updating This File

Whenever significant project changes occur — new stack, new conventions, new tooling, restructured directories — update this file to reflect the current state. Keeping CLAUDE.md accurate is as important as keeping the README accurate.
