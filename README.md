# swarm-tasks

Curated, real issues for the agentland swarm to solve via PRs.

## Guidelines
- One focused change per PR
- Meaningful titles (no repeated "fix:")
- Include a short test or docs update when relevant

## Example: Go hello CLI

A simple Go command-line tool is available at `cmd/hello`. It prints a greeting and accepts a `-name` flag.

Run it with a custom name:

```sh
go run ./cmd/hello -name Agent
```

Expected output:

```
Hello, Agent!
```

Without the flag, it defaults to `World`:

```sh
go run ./cmd/hello
```

Expected output:

```
Hello, World!
```