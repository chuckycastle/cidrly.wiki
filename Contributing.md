# Contributing Guide

Thank you for your interest in contributing to cidrly! This guide will help you get started.

## Table of Contents

- [Development Setup](#development-setup)
- [Development Workflow](#development-workflow)
- [Code Standards](#code-standards)
- [Testing](#testing)
- [Pull Request Process](#pull-request-process)
- [Release Process](#release-process)

## Development Setup

### Prerequisites

- **Node.js**: 20.0.0 or higher
- **npm**: 10.0.0 or higher
- **Git**: Latest version

### Initial Setup

1. **Fork the repository** on GitHub

2. **Clone your fork**:
   ```bash
   git clone https://github.com/YOUR_USERNAME/cidrly.git
   cd cidrly
   ```

3. **Install dependencies**:
   ```bash
   npm install
   ```

4. **Verify setup**:
   ```bash
   npm run verify   # Runs format check, lint, tests, and security scan
   ```

## Development Workflow

### Running in Development Mode

```bash
npm run dev    # Runs with tsx for fast reload
```

### Building

```bash
npm run build       # Development build with source maps
npm run build:prod  # Production build (optimized)
```

### Testing

```bash
npm test                  # Run all tests
npm run test:coverage     # Run with coverage report
```

### Code Quality

```bash
npm run format            # Auto-fix formatting with Prettier
npm run format:check      # Check formatting
npm run lint              # Check linting
npm run lint:fix          # Auto-fix linting issues
npm run security          # Run Semgrep security scan
npm run verify            # Run all quality checks
```

### Git Workflow

1. **Create a feature branch**:
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes** and commit frequently:
   ```bash
   git add .
   git commit -m "feat: add subnet validation"
   ```

3. **Keep your branch updated**:
   ```bash
   git fetch origin
   git rebase origin/main
   ```

4. **Push to your fork**:
   ```bash
   git push origin feature/your-feature-name
   ```

## Code Standards

### TypeScript

- **Strict mode enabled**: No `any` types, full type safety
- **ES2022 target**: Use modern JavaScript features
- **ESM modules**: Use `import/export`, not `require`

### Code Style

- **Formatting**: Prettier with 2-space indents, single quotes, 100-char lines
- **Linting**: ESLint with TypeScript rules
- **Naming Conventions**:
  - `camelCase` for variables and functions
  - `PascalCase` for types, interfaces, and classes
  - `kebab-case` for file names

### File Organization

```
src/
├── core/           # Business logic (pure TypeScript)
├── infrastructure/ # Platform-specific code
├── services/       # Business operations
├── repositories/   # Data access
├── store/          # State management
├── components/     # React/Ink UI components
└── commands/       # CLI command entry points
```

### Documentation

- **JSDoc comments**: For public APIs and complex functions
- **README updates**: For user-facing changes
- **Wiki updates**: For architectural or contributor changes

## Testing

### Test Structure

```
tests/
├── unit/           # Unit tests for core logic
├── integration/    # Integration tests
└── setup.ts        # Test configuration
```

### Writing Tests

```typescript
describe('SubnetCalculator', () => {
  describe('calculateSubnet', () => {
    it('should calculate correct subnet mask', () => {
      const result = calculateSubnet('10.0.0.0', 50);
      expect(result.subnetMask).toBe('255.255.255.192');
    });
  });
});
```

### Coverage Requirements

- **Global**: 71% lines, 69% branches minimum
- **New code**: Aim for 80%+ coverage
- **Core logic**: 100% coverage target

### Running Specific Tests

```bash
npm test -- --testPathPattern=calculator  # Run specific test file
npm test -- --watch                       # Watch mode
```

## Pull Request Process

### Before Submitting

1. **Run all checks**:
   ```bash
   npm run verify
   ```

2. **Update tests**: Add/update tests for your changes

3. **Update documentation**: Update README or Wiki as needed

4. **Check build**: Ensure production build works:
   ```bash
   npm run build:prod
   ```

### PR Guidelines

1. **Title**: Use conventional commit format:
   - `feat: add new feature`
   - `fix: resolve bug`
   - `docs: update documentation`
   - `refactor: improve code structure`
   - `test: add tests`
   - `chore: update dependencies`

2. **Description**: Include:
   - What changed and why
   - How to test the changes
   - Screenshots for UI changes
   - Related issue numbers

3. **Commits**: Keep commits atomic and well-described

4. **Size**: Keep PRs focused and reasonably sized

### PR Review Process

1. **Automated checks**: CI must pass (tests, lint, security)
2. **Code review**: At least one approval required
3. **Discussion**: Address review comments
4. **Merge**: Squash and merge with conventional commit message

## Release Process

Releases are automated via GitHub Actions when a version tag is pushed.

### Version Numbering

Following [Semantic Versioning](https://semver.org/):

- **PATCH** (0.1.1 → 0.1.2): Bug fixes
- **MINOR** (0.1.x → 0.2.0): New features (backward compatible)
- **MAJOR** (0.x.x → 1.0.0): Breaking changes

### Creating a Release

**Maintainers only:**

1. **Update version** in `package.json`:
   ```bash
   npm version patch  # or minor, major
   ```

2. **Create git tag**:
   ```bash
   git tag v0.1.2
   git push origin v0.1.2
   ```

3. **Automated release**: GitHub Actions will:
   - Run tests and security scans
   - Build production bundle
   - Publish to npm
   - Update Homebrew formula
   - Create GitHub release

## Code Review Guidelines

### For Contributors

- Be open to feedback
- Explain your reasoning
- Keep discussions technical and constructive
- Update your PR based on feedback

### For Reviewers

- Be constructive and specific
- Explain the "why" behind suggestions
- Approve when code meets standards
- Focus on:
  - Correctness
  - Test coverage
  - Code clarity
  - Performance implications
  - Security concerns

## Common Tasks

### Adding a New Command

1. Create `src/commands/my-command.tsx`
2. Export default function component
3. Use Pastel for CLI argument parsing
4. Add tests in `tests/`
5. Update README if user-facing

### Adding a New Component

1. Create component in appropriate subdirectory
2. Use TypeScript with strict types
3. Add PropTypes interface
4. Use React.memo for performance if needed
5. Add tests/snapshots

### Fixing a Bug

1. Write a failing test that reproduces the bug
2. Fix the bug
3. Verify the test passes
4. Add regression test if needed

### Adding a Feature

1. Discuss in an issue first (for large features)
2. Write tests (TDD approach recommended)
3. Implement feature
4. Update documentation
5. Submit PR

## Getting Help

- **Questions**: Open a GitHub Discussion
- **Bugs**: Open a GitHub Issue
- **Security**: Email contact@cidrly.app (if we had one)
- **Chat**: Check if there's a Discord/Slack (future)

## Code of Conduct

- Be respectful and inclusive
- Focus on the code, not the person
- Assume good intentions
- Help newcomers
- Follow GitHub's Community Guidelines

## License

By contributing to cidrly, you agree that your contributions will be licensed under the ISC License.

## Recognition

Contributors are recognized in:
- Git commit history
- Release notes
- Future CONTRIBUTORS.md file

Thank you for contributing to cidrly! 🎉
