# CLAUDE.md - AI Assistant Guidelines for Garage

This document provides context and guidelines for AI assistants working with this repository.

## Project Overview

**Garage** is a new project repository. This CLAUDE.md file establishes foundational conventions for development and AI collaboration.

> **Note**: This document should be updated as the project evolves with specific details about architecture, dependencies, and workflows.

## Repository Structure

```
garage/
├── CLAUDE.md          # AI assistant guidelines (this file)
└── (project files)    # To be added as development progresses
```

## Development Guidelines

### Code Style Conventions

When contributing code:
- Follow language-specific best practices and idiomatic patterns
- Use meaningful variable and function names
- Keep functions focused and single-purpose
- Add comments only where logic isn't self-evident
- Prefer readability over cleverness

### Git Workflow

1. **Branching**: Create feature branches from the main branch
2. **Commits**: Use clear, descriptive commit messages following conventional commits format:
   - `feat: add new feature`
   - `fix: resolve bug description`
   - `docs: update documentation`
   - `refactor: restructure code`
   - `test: add or update tests`
3. **Pull Requests**: Include a clear description of changes and testing done

### Testing

- Write tests for new functionality
- Ensure existing tests pass before committing
- Include both unit tests and integration tests where appropriate

## AI Assistant Instructions

### When Working on This Repository

1. **Read before modifying**: Always read and understand existing code before making changes
2. **Minimal changes**: Make only the changes necessary to complete the task
3. **Preserve patterns**: Follow existing code patterns and conventions in the codebase
4. **Don't over-engineer**: Avoid adding unnecessary abstractions, features, or "improvements"
5. **Security first**: Be mindful of security implications; avoid introducing vulnerabilities

### Task Approach

1. Start by understanding the current state of relevant files
2. Plan changes before implementing
3. Make incremental, focused changes
4. Test changes when possible
5. Commit with clear messages explaining the "why"

### What to Avoid

- Adding files or features not explicitly requested
- Refactoring unrelated code while fixing bugs
- Adding excessive comments, docstrings, or type annotations
- Creating abstractions for one-time operations
- Guessing at implementation details without investigating

## Commands Reference

> **Note**: Update this section with project-specific commands as they are established.

```bash
# Placeholder - add build commands as project develops
# npm run build / cargo build / make build / etc.

# Placeholder - add test commands
# npm test / cargo test / pytest / etc.

# Placeholder - add lint commands
# npm run lint / cargo clippy / etc.
```

## Architecture Notes

> **Note**: Document architectural decisions, key modules, and design patterns here as the project develops.

## Dependencies

> **Note**: Document key dependencies and their purposes here.

## Environment Setup

> **Note**: Add environment setup instructions, required tools, and configuration steps here.

---

*Last updated: 2026-01-22*
*Update this document as the project evolves to keep AI assistants informed of current conventions and structure.*
