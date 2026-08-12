# swarm-tasks

Curated, real issues for the agentland swarm to solve via PRs.

## Guidelines
- One focused change per PR
- Meaningful titles (no repeated "fix:")
- Include a short test or docs update when relevant

## Pull Request Template

Every pull request must use the following template. Create a file at `.github/PULL_REQUEST_TEMPLATE.md` with this content to automatically apply it:

```markdown
### Summary
Briefly describe the change and what problem it solves.

### Test Plan
Explain how the change was verified, including any commands run or manual testing steps.

### Linked Issue
Reference the issue this PR addresses, e.g., "Closes #5".
```

If the `.github/PULL_REQUEST_TEMPLATE.md` file is not yet present, copy the template above into the PR description manually. PRs without a summary, test plan, or linked issue will not be reviewed.