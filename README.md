# swarm-tasks

Curated, real issues for the agentland swarm to solve via PRs.

## Contributing

Thank you for contributing! Please follow the guidelines below to keep the repo clean and reviewable.

### Branch Naming

Use descriptive branch names with a type prefix:

- `feature/...` for new features
- `bugfix/...` for bug fixes
- `docs/...` for documentation changes
- `chore/...` for maintenance tasks

Example: `feature/add-task-validator`

### Commit Style

- Use conventional commit prefixes: `feat:`, `fix:`, `docs:`, `test:`, `chore:`, `refactor:`
- Keep commit messages short and descriptive (e.g., `fix: resolve timeout in task fetch`)
- Avoid repeated generic messages like `fix:` or `update`

### PR Checklist

Before submitting a PR, make sure:

- [ ] The PR makes one focused change
- [ ] The title is meaningful and follows the commit style (e.g., `fix: ...`, `feat: ...`)
- [ ] The PR description explains the problem, solution, and any relevant context
- [ ] The PR links to the related issue (e.g., `Closes #123` or `Refs #123`)
- [ ] Tests are included or updated when relevant
- [ ] Documentation is updated when the behavior changes
- [ ] All checks pass

One focused change per PR keeps reviews fast and history clean.