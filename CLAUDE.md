# CLAUDE.md - AI Assistant Guide

> **Purpose**: This document helps AI assistants (like Claude) understand the codebase structure, development workflows, and conventions to follow when working on this project.

Last Updated: 2026-01-22

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Codebase Structure](#codebase-structure)
3. [Development Workflow](#development-workflow)
4. [Code Conventions](#code-conventions)
5. [Testing Strategy](#testing-strategy)
6. [Git Workflow](#git-workflow)
7. [Common Tasks](#common-tasks)
8. [Architecture Patterns](#architecture-patterns)
9. [Dependencies](#dependencies)
10. [Troubleshooting](#troubleshooting)

---

## Project Overview

### What This Project Does
<!-- TODO: Add project description, purpose, and key features -->

**Status**: New Repository - To be populated

### Tech Stack
<!-- TODO: Add primary languages, frameworks, and tools -->
- Language: TBD
- Framework: TBD
- Build Tool: TBD
- Testing: TBD

### Key Features
<!-- TODO: List main features and capabilities -->
- Feature 1: TBD
- Feature 2: TBD

---

## Codebase Structure

### Directory Organization

```
/
├── src/              # Source code (TODO: Update when created)
├── tests/            # Test files (TODO: Update when created)
├── docs/             # Documentation (TODO: Update when created)
├── config/           # Configuration files (TODO: Update when created)
└── scripts/          # Build and utility scripts (TODO: Update when created)
```

### Key Files and Their Purpose

<!-- TODO: Add important files as project develops -->

| File/Directory | Purpose | Notes |
|---------------|---------|-------|
| CLAUDE.md | AI assistant guide | This file |
| README.md | Project documentation | User-facing docs |
| package.json | Dependencies (if Node.js) | TBD |

### Module Organization

<!-- TODO: Document how code is organized into modules/packages -->

**Pattern**: TBD

---

## Development Workflow

### Setting Up the Development Environment

```bash
# TODO: Add setup commands when project structure is defined
# Example:
# 1. Clone the repository
# 2. Install dependencies
# 3. Configure environment variables
# 4. Run initial setup scripts
```

### Running the Project

```bash
# TODO: Add run commands
# Development:
# Production:
# Tests:
```

### Building the Project

```bash
# TODO: Add build commands
# Build:
# Clean:
# Watch mode:
```

---

## Code Conventions

### General Principles

1. **Simplicity First**: Write simple, clear code. Avoid over-engineering.
2. **No Premature Abstraction**: Don't create abstractions until you have 3+ similar cases.
3. **Explicit Over Implicit**: Code should be self-documenting where possible.
4. **Delete Unused Code**: Remove code completely rather than commenting it out.
5. **Minimal Error Handling**: Only handle errors at boundaries (user input, external APIs).

### Naming Conventions

<!-- TODO: Define naming standards as code is written -->

**Pattern**: TBD

- Variables: `camelCase` or `snake_case` (TBD)
- Functions: `camelCase` or `snake_case` (TBD)
- Classes: `PascalCase` or other (TBD)
- Constants: `UPPER_CASE` or other (TBD)
- Files: TBD

### Code Style

<!-- TODO: Define code style preferences -->

- Indentation: TBD (2 spaces, 4 spaces, tabs)
- Line Length: TBD
- Quotes: TBD (single, double)
- Semicolons: TBD
- Trailing Commas: TBD

### Comments and Documentation

**Philosophy**: Code should be self-explanatory. Add comments only when:
- The logic is genuinely complex and non-obvious
- There's a business reason that isn't clear from the code
- You're working around a bug or limitation

**Avoid**:
- Redundant comments that just restate the code
- Commented-out code (delete it instead)
- TODO comments (use issue tracker instead)

### File Organization

<!-- TODO: Define how files should be organized -->

**Pattern**: TBD

---

## Testing Strategy

### Testing Philosophy

<!-- TODO: Define testing approach as tests are added -->

**Coverage Goals**: TBD
**Test Types**: Unit, Integration, E2E (TBD)

### Running Tests

```bash
# TODO: Add test commands
# All tests:
# Unit tests:
# Integration tests:
# Watch mode:
```

### Writing Tests

<!-- TODO: Add testing patterns and examples -->

**Pattern**: TBD

### Test File Organization

<!-- TODO: Define test file naming and location -->

**Convention**: TBD (e.g., `*.test.js`, `*.spec.js`, `__tests__/`)

---

## Git Workflow

### Branch Naming

**Convention**: `<type>/<description>`

Types:
- `feature/` - New features
- `fix/` - Bug fixes
- `refactor/` - Code refactoring
- `docs/` - Documentation updates
- `test/` - Test additions or updates
- `chore/` - Maintenance tasks
- `claude/` - AI assistant work (auto-generated)

### Commit Messages

**Format**:
```
<type>: <description>

[optional body]

[optional footer]
```

**Types**: feat, fix, docs, style, refactor, test, chore

**Examples**:
- `feat: add user authentication`
- `fix: resolve null pointer in data processor`
- `docs: update API documentation`

### Pull Request Process

1. Create a feature branch from main
2. Make changes with clear, atomic commits
3. Push to remote branch
4. Create PR with description of changes
5. Address review feedback
6. Merge after approval

---

## Common Tasks

### Adding a New Feature

1. Create feature branch: `git checkout -b feature/feature-name`
2. Implement feature following code conventions
3. Add tests for new functionality
4. Update documentation if needed
5. Commit and push changes
6. Create pull request

### Fixing a Bug

1. Create fix branch: `git checkout -b fix/bug-description`
2. Write a failing test that demonstrates the bug (if possible)
3. Fix the bug
4. Verify test passes
5. Commit and push changes

### Refactoring Code

1. Ensure existing tests pass
2. Make refactoring changes
3. Verify all tests still pass
4. Ensure functionality is unchanged
5. Commit with clear description of refactoring

### Adding Dependencies

<!-- TODO: Define dependency management process -->

```bash
# TODO: Add dependency installation commands
```

**Process**:
1. Evaluate if dependency is truly needed
2. Check license compatibility
3. Install dependency
4. Update documentation
5. Commit changes including lock file

---

## Architecture Patterns

### Design Patterns in Use

<!-- TODO: Document patterns as they emerge -->

**Patterns**: TBD

### Error Handling

**Philosophy**:
- Only handle errors at system boundaries (user input, external APIs, file I/O)
- Trust internal code and framework guarantees
- Let errors bubble up to be handled at appropriate levels
- Use specific error types when meaningful

### State Management

<!-- TODO: Define state management approach -->

**Pattern**: TBD

### API Design

<!-- TODO: Document API patterns if applicable -->

**REST/GraphQL/Other**: TBD

---

## Dependencies

### Core Dependencies

<!-- TODO: List and explain major dependencies -->

| Dependency | Purpose | Version | Notes |
|-----------|---------|---------|-------|
| TBD | TBD | TBD | TBD |

### Development Dependencies

<!-- TODO: List dev dependencies -->

| Dependency | Purpose | Version | Notes |
|-----------|---------|---------|-------|
| TBD | TBD | TBD | TBD |

### Dependency Update Policy

- **Security patches**: Apply immediately
- **Minor versions**: Review and update monthly
- **Major versions**: Evaluate breaking changes, plan migration

---

## Troubleshooting

### Common Issues

<!-- TODO: Add common issues and solutions as they're discovered -->

#### Issue: TBD
**Symptom**:
**Cause**:
**Solution**:

### Debug Tips

<!-- TODO: Add debugging strategies -->

1. TBD
2. TBD

### Getting Help

- Check existing issues and PRs
- Review this document
- Consult external documentation
- Ask the team

---

## AI Assistant Guidelines

### When Working on This Codebase

**DO**:
- ✅ Read existing code before making changes
- ✅ Follow established conventions in this document
- ✅ Write simple, clear code
- ✅ Delete unused code completely
- ✅ Update this document when patterns change
- ✅ Ask questions when requirements are unclear
- ✅ Make minimal changes that solve the specific problem
- ✅ Use the TodoWrite tool for multi-step tasks

**DON'T**:
- ❌ Make assumptions about code you haven't read
- ❌ Over-engineer solutions
- ❌ Add features that weren't requested
- ❌ Create abstractions prematurely
- ❌ Add error handling for impossible scenarios
- ❌ Comment out code (delete it instead)
- ❌ Add unnecessary documentation or type annotations
- ❌ Refactor code outside the scope of the task

### Code Review Checklist

Before committing changes, verify:
- [ ] Code follows established conventions
- [ ] Tests are added/updated and passing
- [ ] No unnecessary changes or "improvements"
- [ ] No security vulnerabilities introduced
- [ ] Documentation updated if needed
- [ ] Changes are minimal and focused
- [ ] Unused code is deleted, not commented
- [ ] No backwards-compatibility hacks added

### Security Considerations

Always check for:
- Command injection vulnerabilities
- XSS (Cross-Site Scripting)
- SQL injection
- Insecure authentication/authorization
- Exposed secrets or credentials
- OWASP Top 10 vulnerabilities

---

## Maintenance Notes

### Updating This Document

This document should be updated when:
- Project structure changes significantly
- New conventions are adopted
- Architecture patterns change
- New technologies are added
- Common issues are discovered

**Process**: Make updates in the same PR that introduces the changes

### Version History

| Date | Changes | Updated By |
|------|---------|------------|
| 2026-01-22 | Initial creation | AI Assistant |

---

## Additional Resources

<!-- TODO: Add links to relevant resources -->

- Project Repository: TBD
- Documentation: TBD
- Issue Tracker: TBD
- CI/CD Pipeline: TBD
- Style Guide: TBD

---

## Notes for Future Development

As this project develops, focus on updating these sections:
1. **Project Overview** - Define what the project does
2. **Tech Stack** - Specify languages and frameworks
3. **Codebase Structure** - Map out actual directory structure
4. **Code Conventions** - Document actual patterns used
5. **Testing Strategy** - Define testing approach
6. **Dependencies** - List actual dependencies used
7. **Common Issues** - Add troubleshooting as problems arise

Remember: This document is most valuable when it reflects the **actual state** of the codebase, not aspirational goals. Update it as the project evolves.
