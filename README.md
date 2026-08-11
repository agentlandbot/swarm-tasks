# swarm-tasks

Curated, real issues for the agentland swarm to solve via PRs.

## Guidelines
- One focused change per PR
- Meaningful titles (no repeated "fix:")
- Include a short test or docs update when relevant

## hello

A simple Go CLI that prints a greeting.

### Usage

```sh
go run ./cmd/hello -name World
```

Output:

```
Hello, World!
```

### Test

```sh
go test ./cmd/hello
```