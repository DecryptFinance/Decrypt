# CLAUDE.md — DecryptFinance/Decrypt

## Project Overview

**Repository:** DecryptFinance/Decrypt
**Status:** New project — repository initialized, no code committed yet.

This file provides guidance for AI assistants working on this codebase. Update this document as the project evolves.

## Repository Structure

```
Decrypt/
├── CLAUDE.md          # AI assistant guide (this file)
└── .git/              # Git repository
```

> As the project grows, update this section with the actual directory layout, key modules, and architecture decisions.

## Development Setup

### Prerequisites

_To be defined as the project takes shape. Common requirements:_
- Runtime (e.g., Node.js, Python, Go)
- Package manager
- Environment variables (`.env` file)

### Getting Started

```bash
git clone <repo-url>
cd Decrypt
# Install dependencies (update when package manager is chosen)
# Copy environment template: cp .env.example .env
```

## Development Workflows

### Branch Strategy

- Feature branches follow the pattern: `claude/<description>-<session-id>`
- Always develop on your designated feature branch
- Never push directly to the main branch

### Commits

- Use clear, descriptive commit messages
- Follow conventional commits format when possible: `type(scope): description`
  - Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

### Pull Requests

- PRs should target the main branch unless otherwise specified
- Include a summary of changes and any relevant context

## Key Conventions

### Code Style

_To be defined. When linting/formatting tools are added, document them here:_
- Linter configuration
- Formatter configuration
- Pre-commit hooks

### Testing

_To be defined. When a test framework is chosen, document:_
- How to run tests
- Test file naming conventions
- Coverage requirements

### Environment & Secrets

- Never commit secrets, API keys, or credentials
- Use `.env` files for local configuration (add `.env` to `.gitignore`)
- Document required environment variables in `.env.example`

## Architecture

_To be documented as the project architecture is established. Include:_
- High-level system design
- Key modules and their responsibilities
- Data flow patterns
- External service integrations

## AI Assistant Guidelines

1. **Read before modifying** — Always read a file before proposing changes to it.
2. **Minimal changes** — Only make changes that are directly requested or clearly necessary. Avoid over-engineering.
3. **Security first** — Do not introduce vulnerabilities (injection, XSS, credential exposure). Never commit secrets.
4. **Update this file** — When significant architectural decisions are made, new tooling is added, or conventions change, update this CLAUDE.md to reflect the current state.
5. **Track tasks** — Use todo lists to plan and track multi-step work.
6. **Test your changes** — Run the test suite before committing when tests exist.
7. **Follow existing patterns** — Match the style and conventions already present in the codebase.
