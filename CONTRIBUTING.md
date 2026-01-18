# Contributing to K8s Home Lab 2026

Thank you for your interest in contributing! This document provides guidelines for contributing to this project.

## How to Contribute

### Reporting Issues

- Check if the issue already exists
- Provide clear description and steps to reproduce
- Include relevant logs and configuration
- Specify your environment (OS, K8s version, etc.)

### Suggesting Enhancements

- Open an issue with the enhancement proposal
- Describe the use case and benefits
- Discuss implementation approach if possible

### Pull Requests

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Test your changes thoroughly
5. Commit with clear messages (`git commit -m 'Add amazing feature'`)
6. Push to your fork (`git push origin feature/amazing-feature`)
7. Open a Pull Request

## Coding Standards

### Kubernetes Manifests

- Use proper indentation (2 spaces)
- Include resource limits and requests
- Add labels for organization
- Include namespace declarations
- Document resource purpose

### Scripts

- Use shellcheck for bash scripts
- Include error handling (`set -e`)
- Add usage instructions
- Use meaningful variable names
- Comment complex logic

### Documentation

- Use clear, concise language
- Include code examples
- Keep documentation up-to-date with code
- Use proper markdown formatting
- Check for spelling and grammar

## Commit Messages

Follow conventional commit format:

```
type(scope): subject

body

footer
```

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Formatting changes
- `refactor`: Code refactoring
- `test`: Adding tests
- `chore`: Maintenance tasks

## Testing

- Test changes in a development environment
- Verify manifests with `kubectl apply --dry-run`
- Test scripts before committing
- Document test procedures

## Code Review

All submissions require review. We use GitHub pull requests for this purpose.

## Community

- Be respectful and constructive
- Help others learn and grow
- Share knowledge and best practices
- Collaborate openly

## Questions?

Feel free to open an issue for questions or clarifications.

Thank you for contributing! 🎉
