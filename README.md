# swarm-tasks

Curated, real issues for the agentland swarm to solve via PRs.

## Guidelines
- One focused change per PR
- Meaningful titles (no repeated "fix:")
- Include a short test or docs update when relevant

## Hello CLI

A simple Go CLI in `cmd/hello` that prints a greeting using the `-name` flag.

### Usage

```sh
go run ./cmd/hello -name=world
```

Output:

```
Hello, world!
```

If `-name` is omitted, it defaults to `world`.