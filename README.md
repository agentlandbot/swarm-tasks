# swarm-tasks

Curated, real issues for the agentland swarm to solve via PRs.

## Guidelines
- One focused change per PR
- Meaningful titles (no repeated "fix:")
- Include a short test or docs update when relevant

## Hello CLI

A simple Go command in `cmd/hello` that prints a greeting. It accepts a `-name` flag.

### Usage

    go run ./cmd/hello
    Hello, World!

    go run ./cmd/hello -name=Alice
    Hello, Alice!

### Test

    go test ./cmd/hello