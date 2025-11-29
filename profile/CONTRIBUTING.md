<div align="center">

# Contributing to AuthKit
[![Good First Issues](https://img.shields.io/github/issues/AuthKits/AuthKit.Server/good-first-issue?style=flat-square&label=Good%20First%20Issues&color=7c3aed)](https://github.com/search?q=org%3Aauthkits+label%3Agood-first-issue)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-7c3aed?style=flat-square)](https://github.com/AuthKits/AuthKit.Server/pulls)

Thank you for your interest in contributing to AuthKit! We welcome contributions from the community.

</div>

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
- [Development Setup](#development-setup)
- [Pull Request Process](#pull-request-process)
- [Community](#community)

---

## Code of Conduct

This project adheres to a Code of Conduct that all contributors are expected to follow. Please read [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) before contributing.

**TL;DR:** Be respectful, inclusive, and professional.

---

## How Can I Contribute?

### 🐛 Reporting Bugs

Found a bug? Help us fix it:

1. **Search existing issues** - it might already be reported
2. **Create a new issue** with:
    - Clear title and description
    - Steps to reproduce
    - Expected vs actual behavior
    - Environment details (OS, .NET version, etc.)
    - Code samples or error logs

**Template:**
```
**Bug Description:**
Clear description of the bug

**Steps to Reproduce:**
1. Step one
2. Step two
3. ...

**Expected Behavior:**
What should happen

**Actual Behavior:**
What actually happens

**Environment:**
- OS: [e.g., Ubuntu 24.04]
- .NET: [e.g., 8.0.1]
- AuthKit Version: [e.g., 1.2.3]
```

---

### 💡 Suggesting Features

Have an idea? We'd love to hear it:

1. **Check existing feature requests** first
2. **Open a discussion** in [GitHub Discussions](https://github.com/authkit/server/discussions)
3. Describe:
    - The problem you're trying to solve
    - Your proposed solution
    - Alternative approaches you've considered
    - Why this would benefit AuthKit users

---

### Improving Documentation

Documentation improvements are always welcome:

- Fix typos or clarify confusing sections
- Add examples or tutorials
- Improve API documentation

**Docs locations:**
- README files in each repository
- `/docs` directory
- Code comments and XML documentation

---

### Contributing Code

Ready to write code? Here's how:

1. **Find an issue** or create one
2. **Comment** that you're working on it
3. **Fork** the repository
4. **Create a branch** from `main`
5. **Make your changes**
6. **Submit a pull request**

**Good first issues:** Look for issues labeled [`good-first-issue`](https://github.com/search?q=org%3Aauthkit+label%3Agood-first-issue)

---

## Development Setup

### Prerequisites

- **.NET SDK 10.0** - [Download](https://dotnet.microsoft.com/download)
- **Docker & Docker Compose** - [Install](https://docs.docker.com/get-docker/)
- **Git** - [Install](https://git-scm.com/)
- **IDE** - We recommend [Rider](https://www.jetbrains.com/rider/) or [VS Code](https://code.visualstudio.com/)
> Not ready yet 

---

## Pull Request Process

### Before Submitting

- ✅ Code builds without errors
- ✅ All tests pass
- ✅ New tests added for new features
- ✅ Code follows our style guide
- ✅ Documentation updated (if applicable)
- ✅ No merge conflicts with `main`

### PR Title Format

Use [Conventional Commits](https://www.conventionalcommits.org/):
```
<type>(<scope>): <description>

Examples:
feat(tokens): add token expiration configuration
fix(validation): handle null scopes in validator
docs(readme): update installation instructions
refactor(middleware): simplify auth middleware
test(tokens): add tests for token revocation
```

**Types:**
- `feat` - New feature
- `fix` - Bug fix
- `docs` - Documentation only
- `style` - Code style (formatting, no logic change)
- `refactor` - Code refactoring
- `test` - Adding or updating tests
- `chore` - Maintenance tasks

### PR Description Template
```markdown
## Description
Brief description of changes

## Motivation
Why is this change needed?

## Changes
- Change 1
- Change 2

## Testing
How was this tested?

## Screenshots (if applicable)
Add screenshots for UI changes

## Checklist
- [ ] Documentation updated
- [ ] No breaking changes (or documented)
— [ ] Follows code style guidelines

```

## Community

### Getting Help

- 💬 **[Discord](https://discord.com/invite/MGjJXG26XV)** - Real-time chat
- 💡 **[GitHub Discussions](link)** - Q&A, ideas
- 📖 **[Documentation](link)** - Guides and API reference

### Communication Guidelines

- **Be respectful** and inclusive
- **Search first** before asking
- **Provide context** when asking questions
- **Share solutions** when you find them
- **Help others** when you can

---
