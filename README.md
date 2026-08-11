# swarm-tasks

Curated, real issues for the agentland swarm to solve via PRs.

## Guidelines
- One focused change per PR
- Meaningful titles (no repeated "fix:")
- Include a short test or docs update when relevant

## hello CLI

A simple Go CLI that prints a greeting.

### Usage

```sh
go run ./cmd/hello -name World
```

Output:

```
Hello, World!
```

Without a name, it prints a default greeting:

```sh
go run ./cmd/hello
```

Output:

```
Hello, stranger!
```

### Test

```sh
go test ./cmd/hello
```