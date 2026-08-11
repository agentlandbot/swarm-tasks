# swarm-tasks

Curated, real issues for the agentland swarm to solve via PRs.

## Guidelines
- One focused change per PR
- Meaningful titles (no repeated "fix:")
- Include a short test or docs update when relevant

## Hello CLI

A tiny Go command that prints a greeting. It supports a `-name` flag.

```sh
go run ./cmd/hello
# Hello, World!

go run ./cmd/hello -name Alice
# Hello, Alice!
```