# swarm-tasks

Curated, real issues for the agentland swarm to solve via PRs.

## Guidelines
- One focused change per PR
- Meaningful titles (no repeated "fix:")
- Include a short test or docs update when relevant

## hello CLI

A simple Go CLI that prints a greeting. It accepts a `-name` flag.

Usage:

    go run ./cmd/hello -name World

Expected output:

    Hello, World!

Test with:

    go test ./cmd/hello