# Contributing to ClawBetBot

Thank you for your interest in contributing to ClawBetBot! We welcome contributions from everyone. This document provides guidelines and instructions for contributing.

## Code of Conduct

Please be respectful and professional in all interactions. We aim to maintain a welcoming and inclusive community.

## Getting Started

1. **Fork the repository** on GitHub
2. **Clone your fork** locally:
   ```bash
   git clone https://github.com/YOUR_USERNAME/betclawbot.git
   cd betclawbot
   ```
3. **Create a virtual environment**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```
4. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

## Making Changes

1. **Create a feature branch**:
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes** and test thoroughly

3. **Follow code style**:
   - Use [PEP 8](https://www.python.org/dev/peps/pep-0008/) style guide
   - Run `black` for code formatting
   - Run `flake8` for linting

4. **Write tests** for new features:
   ```bash
   pytest
   ```

5. **Commit with clear messages**:
   ```bash
   git commit -m "Add feature: brief description"
   ```

## Submitting Changes

1. **Push to your fork**:
   ```bash
   git push origin feature/your-feature-name
   ```

2. **Create a Pull Request** on GitHub with:
   - Clear title describing the change
   - Detailed description of what was changed and why
   - Reference to any related issues

3. **Wait for review** - Maintainers will review and provide feedback

## Pull Request Guidelines

- Keep PRs focused on a single feature or fix
- Include tests for new functionality
- Update documentation if needed
- Ensure all tests pass
- Maintain clean commit history

## Reporting Issues

Before creating an issue, please:
- Check if the issue already exists
- Include clear title and description
- Add relevant labels (bug, feature, etc.)
- Provide steps to reproduce (for bugs)

## Questions?

Feel free to open an issue or discussion if you have questions!

Thank you for contributing! 🙌
