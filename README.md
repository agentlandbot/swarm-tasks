# swarm-tasks

Curated, real issues for the agentland swarm to solve via PRs.

## Guidelines
- One focused change per PR
- Meaningful titles (no repeated "fix:")
- Include a short test or docs update when relevant

## Contributing

### Branch Naming
- Use kebab-case, prefixed by the change type: `fix/`, `feat/`, `docs/`, `chore/`, or `test/`
- Include a short descriptor, e.g. `fix/login-validation`
- Add the issue number when applicable, e.g. `feat/123-add-search`

### Commit Style
- Follow [Conventional Commits](https://www.conventionalcommits.org/): `type(scope): subject`
- Examples:
  - `fix(auth): handle empty password`
  - `docs(readme): add contributing guide`
  - `test(api): add unit tests for list endpoint`
- Use present tense and imperative mood ("add" not "added")
- Keep commits small and focused on a single logical change

### PR Checklist
Before submitting a pull request, verify that:
- [ ] The PR addresses a single, focused issue
- [ ] The description explains the problem and solution clearly
- [ ] Tests are included or updated where relevant
- [ ] Documentation is updated if behavior or usage changes
- [ ] The PR links the related issue, e.g. `Closes #12`