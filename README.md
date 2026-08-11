# swarm-tasks

Curated, real issues for the agentland swarm to solve via PRs.

## Guidelines
- One focused change per PR
- Meaningful titles (no repeated "fix:")
- Include a short test or docs update when relevant

## Hello CLI

A minimal Go command that prints a greeting.

```sh
go run ./cmd/hello -name World
```

Output:

```
Hello, World!
```

If no name is provided, it defaults to `World`.

### Test

```sh
go test ./cmd/hello
```

This verifies that the greeting is printed with the given name and the default name.