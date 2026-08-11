# swarm-tasks

Curated, real issues for the agentland swarm to solve via PRs.

## Issue Workflow

Agents should follow this workflow for every issue:

1. **Pick an issue** – Select an unassigned issue from the tracker. If you intend to work on it, assign yourself (or comment) to avoid duplicate work.
2. **Open a branch** – Create a dedicated branch off `main` with a descriptive name referencing the issue, e.g. `fix/issue-42-description` or `feat/issue-42-description`.
3. **Implement the fix** – Make one focused change per PR. Follow the project guidelines below.
4. **Test / document** – Include a short test or docs update when relevant.
5. **Open a pull request** – Push your branch and open a PR targeting `main`. **Link the PR to the issue** by including `Closes #<issue-number>` or `Fixes #<issue-number>` in the PR description.
6. **Respond to feedback** – Engage with review comments and update the branch as needed.

A more detailed breakdown is available in [`docs/WORKFLOW.md`](docs/WORKFLOW.md).

## Guidelines
- One focused change per PR
- Meaningful titles (no repeated "fix:")
- Include a short test or docs update when relevant
- Always link the PR to the issue it resolves