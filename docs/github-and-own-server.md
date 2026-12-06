# GitHub + your own computer deployment plan

This is the selected path for this fork. It avoids creating an Oracle or Railway account and uses the GitHub repository plus the computer you already own.

## What runs where

| Part | Responsibility | Works while your computer is off? |
|---|---|---|
| GitHub repository | Source code, role registry, history and pull requests | Yes |
| GitHub Actions | PR checks, scheduled weekly checks, build and test jobs | Yes, when GitHub starts a runner |
| Your computer | Persistent Agent Office web server and agent CLI processes | No |
| ChatGPT command bridge | Not implemented yet; this document does not claim a live connection | No |

GitHub-hosted Actions runners are temporary jobs, not an always-on application server. They can validate and build the project, but they do not keep the 3D office open or run workers continuously between jobs.

## Current project maturity

- `custom/agent-team.json` contains 15 specialist role definitions and safety rules.
- The role registry is configuration/documentation at this stage. The upstream Agent Office runtime does not yet load it as 15 automatically running workers.
- The office's workers are launched through supported agent CLI providers. Each provider needs its own sign-in; model usage may require an existing subscription or paid API.
- The ChatGPT bridge is still a plan, not a deployed integration.
- No production deployment, merge to `main`, or paid service is authorized by this setup.

## GitHub automation

The `Agent Office health checks` workflow runs on relevant pushes and pull requests, can be started manually, and runs once a week. It:
1. Validates the 15 role definitions and the approval/safety rules.
2. Installs dependencies using the lockfile.
3. Runs TypeScript checks, unit tests and a production build.

GitHub Actions usage is subject to the limits of the account/repository plan. A scheduled run is not a persistent server and may be delayed by GitHub.

## Run the office on your Windows computer

Do this when the computer is available. Use PowerShell; do not paste passwords, private keys or provider tokens into ChatGPT.

### Prerequisites

- Windows 10/11
- Git for Windows
- Node.js 20 or newer (Node 22 is the CI version)
- GitHub CLI (`gh`)
- One supported agent CLI, signed in locally, if you want workers to execute AI tasks

### First-time setup

Open PowerShell and run:

```powershell
git clone https://github.com/marameri/agent-office.git
cd agent-office
git checkout setup/custom-agent-team
npm ci
npm run build
```

Sign in to GitHub CLI locally if needed:

```powershell
gh auth login
gh auth status
```

Start the office:

```powershell
npm start
```

Follow the address printed by the application. Keep the process running while using the office. To stop it, use Ctrl+C in that PowerShell window.

### Keep it private

- Start by using the office on the same computer (`localhost`).
- Do not expose port 4600 directly to the public internet.
- For phone/remote access, prefer a private network such as Tailscale, with access controls enabled. Do not create public router port-forwarding rules for the office.
- Use a strong unique office password and keep provider/GitHub credentials in their official local sign-in flows.
- Do not run untrusted agents with administrator privileges.
- Keep Windows and Node dependencies updated.

### Start automatically after Windows login

After the first successful manual start and verification, a Windows Task Scheduler entry can launch the office at user logon. Configure it to run `npm start` with the repository folder as the working directory. Do not configure an unattended elevated/admin task. Automatic startup does not help if the PC is powered off or disconnected.

## When the computer is off

The repository and Actions checks remain available. The office server, local agent CLIs and their workers stop. Continuous 24/7 operation requires a separate always-on machine/server; no such server is currently connected or verified for this account.

## Next implementation stages

1. Verify the local office starts and can be reached privately.
2. Add a persistent Windows startup/service wrapper and a health/restart check, then test it on the actual PC.
3. Wire the custom role registry into the Agent Office task/worker lifecycle; until then, treat the 15 roles as a design registry only.
4. Implement the authenticated ChatGPT bridge with replay protection, rate limiting, audit logs and strict task-only permissions.
5. Test the bridge and worker lifecycle before describing the office as an autonomous agent team.

Owner approval remains required for merges, deployments, destructive changes, live game state changes, publishing and any paid usage.
