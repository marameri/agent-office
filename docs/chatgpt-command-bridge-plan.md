# ChatGPT Command Bridge — implementation plan

## Goal

Allow the owner to issue natural-language instructions in ChatGPT and have the private Agent Office create, delegate, monitor and report tasks.

## Required flow

1. ChatGPT sends a signed command to a small bridge service.
2. The bridge authenticates the request and validates a strict command schema.
3. The Director creates a task and delegates it to registered specialists.
4. Workers operate in isolated worktrees/branches.
5. Tester and Auditor attach evidence and results.
6. The bridge returns a task ID, status and report URL for ChatGPT to relay.

## Security requirements

- HTTPS only; no public unauthenticated endpoints.
- Use a high-entropy bearer secret stored only in deployment secrets.
- Never return raw environment variables, API keys, terminal history or private repository contents by default.
- Rate-limit requests and reject oversized/unknown fields.
- Restrict actions to task creation, status and approved reporting.
- Require explicit owner approval for merges, production deployment, destructive operations and paid usage.
- Keep an audit log with command ID, actor, task ID, delegated workers and timestamps.

## Deployment gate

Do not call the bridge live until authentication, authorization, replay protection, rate limiting, task lifecycle and secret-redaction tests pass.

## Current status

Planning document only. The ChatGPT connector/action and bridge server still need implementation and deployment. A GitHub fork alone does not establish a live connection to ChatGPT.
