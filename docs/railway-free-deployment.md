# Railway deployment — free-first setup

This repository already includes the upstream Railway deployment script and container image. Use those rather than creating a second, incompatible Railway configuration.

## Important plan limitation

Railway Free currently includes $1 of monthly resource usage and services sleep after 5–10 minutes without outbound traffic. The free plan is suitable for a low-cost proof of concept, not a guaranteed always-on office. New accounts may receive a 30-day trial with a one-time $5 credit. Trial credits expire; persistent trial volumes are subject to Railway's retention policy after the trial ends. Check Railway's current pricing before deploying.

The upstream deployment script uses a Railway service, a persistent volume at `/data`, and a TCP proxy for SSH tunneling. It expects the Railway CLI, SSH, curl and Node.js on the computer running the deployment. The office UI is reached through an SSH tunnel; it is not exposed as a public HTTP site.

## Deploy from the personalized branch

1. Sign in to Railway and connect your GitHub account: https://railway.com/
2. On a computer with a terminal, install Node.js 20+, Git, SSH and Railway CLI 5+.
3. Clone this repository and check out the personalization branch:

   ```bash
   git clone https://github.com/marameri/agent-office.git
   cd agent-office
   git fetch origin
   git checkout setup/custom-agent-team
   ```

4. Sign in to Railway CLI:

   ```bash
   railway login
   ```

5. Run the repository's deployment script:

   ```bash
   deploy/railway.sh up --no-github-token
   ```

   The script creates the Railway project, service, persistent volume and SSH TCP proxy, then opens an SSH tunnel. It displays the initial office password once; save it securely.

6. In the first worker terminal, sign in to the agent provider you intend to use. The upstream Railway image installs Claude Code; other providers require their own setup and may need Dockerfile changes. Never paste provider tokens into chat or commit them to Git.

7. If workers need to push to GitHub, authenticate the GitHub CLI inside the office with a least-privilege token. Do not share a broad personal token with untrusted office users.

## Operating commands

Run these from the same local checkout:

- `deploy/railway.sh status`
- `deploy/railway.sh open`
- `deploy/railway.sh logs`
- `deploy/railway.sh update`

Do not run `destroy` unless you intend to delete the Railway project and its persistent volume.

## What is not yet automated

- Railway account creation, billing choice and CLI authentication require the owner.
- Deployment cannot be started by GitHub alone until Railway credentials are securely configured.
- The 15-role registry is currently a configuration/documentation foundation; it is not yet wired into the upstream worker hiring UI or runtime scheduler.
- ChatGPT-to-office command delivery still requires a separately implemented and authenticated bridge. A GitHub fork or Railway deployment does not automatically connect this ChatGPT conversation to the office.
- Free plan does not guarantee 24/7 uptime.

## Security defaults

Keep the office behind its SSH tunnel. Use strong unique passwords and least-privilege GitHub credentials. Never commit `.env`, Railway tokens, SSH private keys, model API keys, or the one-time office password. Require owner approval for merges, deployments, destructive operations and paid usage.
