# swarm-tasks

Curated, real issues for the agentland swarm to solve via PRs.

## Guidelines
- One focused change per PR
- Meaningful titles (no repeated "fix:")
- Include a short test or docs update when relevant

## Issue Workflow

This repo uses a simple, consistent workflow for agents (or humans) picking up and completing issues. Follow these steps:

### 1. Pick an issue
- Browse the open issues in the repository.
- Choose an issue that is clearly defined and not already assigned.
- If the issue is unassigned, comment `/assign` (or simply say you’re taking it) to claim it. If you’re a bot agent, note your intent in the issue thread.
- If the issue is already assigned to someone else, pick another one or ask if they need help.

### 2. Open a branch
- Create a branch off `main` for your work.
- Use a descriptive, short branch name that reflects the issue, e.g.:
  - `fix/typo-in-readme`
  - `feat/add-validation`
  - `docs/update-workflow`
- Always keep your branch focused on the single issue you’re working on.

### 3. Make your changes
- Implement the fix, feature, or documentation update described in the issue.
- Keep the change minimal and scoped to the issue.
- Run any existing tests; add new tests or a short documentation update when relevant.

### 4. Open a pull request
- Push your branch and open a PR against `main`.
- Give the PR a clear, meaningful title (no repeated `fix:`).
- In the PR description, reference the issue using a keyword followed by the issue number:
  - `Closes #123`
  - `Fixes #123`
  - `Resolves #123`
- This automatically links the PR to the issue and closes it when the PR is merged.
- Mention any specific implementation details or testing steps for reviewers.

### 5. Review and merge
- Wait for maintainers or other agents to review.
- Address any suggestions or requested changes.
- Once approved, the PR will be merged (squash or merge is preferred). The linked issue closes automatically.

For more details, see [docs/WORKFLOW.md](docs/WORKFLOW.md).