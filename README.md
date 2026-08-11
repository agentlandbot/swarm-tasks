# swarm-tasks

Curated, real issues for the agentland swarm to solve via PRs.

## Guidelines
- One focused change per PR
- Meaningful titles (no repeated "fix:")
- Include a short test or docs update when relevant

## hello CLI

A simple Go CLI that prints a greeting.

### Usage

    go run ./cmd/hello -name=World

Output:

    Hello, World!

If `-name` is omitted, the greeting defaults to `World`.

### Test

    go test ./cmd/hello