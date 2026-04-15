# Development Workflow

## Branch Strategy

We use a simplified Git Flow approach:

- `main` - Production-ready code, protected branch
- `develop` - Integration branch for features
- `feature/*` - Feature branches (e.g., `feature/user-auth`)
- `bugfix/*` - Bug fix branches
- `hotfix/*` - Emergency production fixes

## Workflow Steps

### 1. Starting New Work

```bash
# Update your local develop branch
git checkout develop
git pull origin develop

# Create a feature branch
git checkout -b feature/your-feature-name
```

### 2. Development

- Make small, focused commits
- Write clear commit messages
- Test your changes locally
- Keep your branch up to date with develop

### 3. Pull Request Process

1. Push your branch to GitHub
2. Open a Pull Request to `develop`
3. Fill out the PR template with:
   - Description of changes
   - Testing performed
   - Screenshots (if UI changes)
4. Request review from team members
5. Address review feedback
6. Merge once approved

### 4. Code Review Guidelines

**For Authors:**
- Keep PRs small and focused (< 400 lines when possible)
- Provide context in the description
- Respond to feedback promptly

**For Reviewers:**
- Review within 24 hours
- Be constructive and specific
- Approve when code meets standards

## Branch Protection Rules

The `main` branch has the following protections:
- Require pull request reviews (1 approval minimum)
- Require status checks to pass
- No direct pushes allowed
- No force pushes allowed

## Commit Message Format

```
type(scope): brief description

Longer explanation if needed

Fixes #issue-number
```

**Types:**
- `feat` - New feature
- `fix` - Bug fix
- `docs` - Documentation changes
- `style` - Code style changes (formatting)
- `refactor` - Code refactoring
- `test` - Adding or updating tests
- `chore` - Maintenance tasks

**Example:**
```
feat(auth): add OAuth2 login support

Implemented Google and GitHub OAuth providers.
Added user session management.

Fixes #42
```

## Testing Requirements

- All new features must include tests
- Bug fixes should include regression tests
- Maintain minimum 80% code coverage
- All tests must pass before merging

## CI/CD Pipeline

GitHub Actions will automatically:
1. Run linting checks
2. Execute test suite
3. Build the application
4. Deploy to staging (on develop)
5. Deploy to production (on main)

## Getting Help

- Ask questions in team chat
- Tag relevant team members in PR comments
- Schedule pairing sessions for complex work
