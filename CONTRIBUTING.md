# Contributing Guidelines

Thank you for your interest in contributing to this project! By participating, you agree to follow these guidelines.

## How to Contribute

1. **Fork the repository**
   - Click the "Fork" button at the top right of the repository page.
2. **Clone your fork**
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   cd <repo-name>
   ```
3. **Create a new branch**
   ```bash
   git checkout -b <feature-or-bugfix-name>
   ```
4. **Make your changes**
   - Follow the existing code style and conventions.
   - Add tests for new functionality if applicable.
5. **Commit your changes**
   ```bash
   git add .
   git commit -m "Brief description of your changes"
   ```
6. **Push to your fork**
   ```bash
   git push origin <feature-or-bugfix-name>
   ```
7. **Open a Pull Request**
   - Go to the original repository and click "New Pull Request".
   - Provide a clear title and description of your changes.
   - Reference any related issues (e.g., `closes #12`).

## Code Style

- Use **PEP 8** for Python code (or the style guide appropriate for the language used).
- Keep line length under 100 characters.
- Use meaningful variable and function names.
- Include docstrings for public functions and classes.

## Testing

- Ensure all existing tests pass: `pytest` (or the test runner used).
- Add new tests for any new functionality.
- Run the test suite before submitting a PR.

## Documentation

- Update the `README.md` or other documentation files if your changes affect usage.
- Keep documentation clear and concise.

## Commit Messages

- Follow the [Conventional Commits](https://www.conventionalcommits.org/) format:
  - `feat:` for new features
  - `fix:` for bug fixes
  - `docs:` for documentation changes
  - `style:` for formatting, missing semicolons, etc.
  - `refactor:` for code changes that neither fix a bug nor add a feature
  - `test:` for adding or updating tests
  - `chore:` for maintenance tasks

## Issue Reporting

- Before opening a new issue, search the existing issues to avoid duplicates.
- Provide a clear title and detailed description, including steps to reproduce if applicable.

## License

By contributing, you agree that your contributions will be licensed under the project's existing license.

---

Happy coding!