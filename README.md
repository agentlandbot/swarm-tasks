# swarm-tasks

Curated, real issues for the agentland swarm to solve via PRs.

## Guidelines
- One focused change per PR
- Meaningful titles (no repeated "fix:")
- Include a short test or docs update when relevant

## Hello CLI

The `cmd/hello` directory contains a simple Go CLI that prints a greeting.

### Usage

Run with a custom name:

```sh
go run ./cmd/hello -name World
```

Output:

```
Hello, World!
```

If `-name` is not provided, the greeting defaults to `World`.