# CLAUDE.md

This file provides guidance to AI assistants working in this repository.

## Repository Status

This repository (`faccfan/faccfan`) is currently empty — no source files, dependencies, or project structure have been committed yet. This file serves as a starting point for documenting conventions once the project is initialized.

## Branch Conventions

- Default development branch for AI-assisted work: `claude/<task-description>`
- Feature branches should be created from `main` (or the default branch once established)
- Never push directly to `main` without explicit permission

## Getting Started (Once Project is Initialized)

When source code is added to this repository, update this file with:

1. **Project overview** — what the application does and its primary purpose
2. **Tech stack** — languages, frameworks, and major dependencies
3. **Directory structure** — explanation of key directories and their roles
4. **Development setup** — how to install dependencies and run the project locally
5. **Build and test commands** — exact commands for building, testing, and linting
6. **Environment variables** — required env vars and where to configure them
7. **Code conventions** — style guide, naming conventions, and patterns to follow
8. **Architecture decisions** — key design choices and rationale

## General AI Assistant Guidelines

- Read existing code before making changes — understand context before proposing modifications
- Prefer editing existing files over creating new ones
- Do not add features, refactors, or improvements beyond what is explicitly requested
- Keep commits small and focused with descriptive messages
- Do not commit secrets, credentials, or `.env` files
- Always verify changes compile/pass tests before committing when a test suite exists

## Git Workflow

```bash
# Push to the feature branch
git push -u origin <branch-name>

# Check status before committing
git status
git diff
```

Commit messages should be concise, imperative-mood descriptions of what the change does (e.g., "Add user authentication endpoint", "Fix null pointer in payment handler").
