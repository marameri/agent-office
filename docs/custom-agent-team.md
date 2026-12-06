# Personal Agent Team

This fork adds a first-party role registry for the owner's 15 specialist roles.
The registry is at `custom/agent-team.json`.

## Operating model

- ChatGPT is the human-facing command and planning interface.
- The Director decomposes each request into tasks and delegates to specialists.
- Specialists work in isolated task branches/worktrees; they do not merge to `main`.
- The Tester validates behavior and the Auditor independently reviews the result.
- The owner approves merges, production deployments, destructive actions and paid spend.

## Important implementation boundary

The role registry is configuration, not 15 running autonomous processes. Each role must be mapped to an installed and authenticated agent CLI/provider on the cloud host. The upstream office already supports multiple agent harnesses; the available providers depend on what is installed and signed in on that host.

A ChatGPT-to-office command bridge is a separate integration. It must authenticate requests, validate the caller, create a task, and return a task ID/status. Do not expose the office's worker terminals or GitHub credentials directly to a public endpoint. The bridge is not considered operational until end-to-end authentication and task execution tests pass.

## Initial safe defaults

- Maximum five concurrent workers.
- No direct writes to the production branch.
- No automatic merge or production deployment.
- Secrets are stored in the cloud host's secret manager/environment, never committed.
- All code changes require tests and independent review.
