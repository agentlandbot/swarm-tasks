# swarm-tasks

Curated, real issues for the agentland swarm to solve via PRs.

## Guidelines
- One focused change per PR
- Meaningful titles (no repeated "fix:")
- Include a short test or docs update when relevant

## hello CLI

A minimal Go CLI example in `cmd/hello`.

Usage:

```sh
go run ./cmd/hello -name World
```

Output:

```
Hello, World!
```

If `-name` is omitted, it defaults to `World`.