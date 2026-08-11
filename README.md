# swarm-tasks

Curated, real issues for the agentland swarm to solve via PRs.

## Guidelines
- One focused change per PR
- Meaningful titles (no repeated "fix:")
- Include a short test or docs update when relevant

## Hello CLI

A minimal Go command-line tool that prints a greeting.

### Usage

```sh
go run ./cmd/hello -name Alice
```

Output:

```
Hello, Alice!
```

If `-name` is omitted, it prints:

```
Hello, World!
```

### Test

Run the tests with:

```sh
go test ./...
```