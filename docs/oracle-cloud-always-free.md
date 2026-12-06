# Oracle Cloud Always Free deployment

This is the free-first cloud path for the Agent Office. It uses the upstream project's existing Ubuntu/Debian installer, rather than maintaining a second installation implementation.

## What is free (and what is not)

Oracle's official Always Free allowance currently includes, in the tenancy's **home region**:

- Up to 2 OCPUs and 12 GB RAM total on Ampere A1 (ARM64), subject to monthly OCPU/GB-hour limits.
- Up to 200 GB combined block-volume storage.
- Up to two AMD E2.1.Micro VMs (1 GB RAM each), subject to the same home-region and storage constraints.

For this office, start with **one Ubuntu 24.04 ARM64 VM, 2 OCPU, 12 GB RAM, and a 50 GB boot volume**, but only if the console labels the selected shape and boot volume **Always Free-eligible**. If A1 capacity is unavailable, do not switch to a paid shape. Wait or use an eligible AMD micro VM only for a lightweight test; 1 GB RAM is not recommended for a full worker office.

Always Free is not a 24/7 availability SLA. Oracle says it may reclaim idle compute instances when CPU, network, and (for A1) memory utilization all remain below 20% at the 95th percentile over a 7-day period. Capacity shortages can also prevent provisioning.

Oracle account registration may request a mobile number and a credit/debit card for identity/payment verification. Oracle's documentation says the card is not charged unless the account is upgraded, but a temporary verification hold may appear. **Do not upgrade to Pay As You Go, enable paid resources, or accept a paid shape.** Stop if the console does not clearly show Always Free eligibility.

Official references:
- Always Free resource limits: https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm
- Free Tier signup: https://docs.oracle.com/en/learn/cloud_free_tier/
- Launch a Linux VM: https://docs.oracle.com/en-us/iaas/Content/Compute/tutorials/first-linux-instance/overview.htm

## 1. Create the Oracle account (owner action required)

1. Open https://signup.oraclecloud.com/ and sign up for the Free Tier.
2. Choose the home region carefully; Always Free compute must be created there and the home region cannot be changed later.
3. Complete Oracle's identity and payment-method verification privately in Oracle's own page. Never send card details, passwords, OTPs, API keys, or private SSH keys in ChatGPT.
4. Do not choose an upgrade or a paid plan.

ChatGPT cannot complete the identity check or accept Oracle's account terms on the owner's behalf.

## 2. Create the Always Free VM

In Oracle Cloud Console:

1. Open **Compute → Instances → Create instance**.
2. Name it `agent-office`.
3. Select **Ubuntu 24.04 ARM64** (or another Ubuntu ARM64 image explicitly marked Always Free-eligible).
4. Select **VM.Standard.A1.Flex** and allocate no more than **2 OCPUs and 12 GB memory total**.
5. Keep the boot volume at 50 GB initially; ensure the UI marks it Always Free-eligible.
6. Create or select a VCN with a public subnet and internet gateway.
7. Assign a public IPv4 address.
8. Add your SSH public key. Do not upload or share your private key.
9. Review the final cost/eligibility summary. If any compute, storage, image, or networking item is not explicitly Always Free-eligible, cancel and do not launch it.

## 3. Network access

The office itself listens only on loopback port 4600. The recommended access method is an SSH tunnel; do not expose port 4600 publicly.

- Permit inbound TCP 22 from your own public IP address only, in both the VCN security list/NSG and Ubuntu firewall.
- Do not open TCP 4600 to the internet.
- After connecting by SSH, open a local tunnel from your computer:

```bash
ssh -N -L 4600:localhost:4600 ubuntu@YOUR_PUBLIC_IP
```

Then visit http://localhost:4600 in your browser. Keep the SSH tunnel terminal open while using the office.

## 4. Install this fork and its configuration

Connect to the VM over SSH, then run:

```bash
curl -fsSL https://raw.githubusercontent.com/marameri/agent-office/setup/custom-agent-team/deploy/provision.sh | sudo env APP_REPO=https://github.com/marameri/agent-office.git APP_REF=setup/custom-agent-team bash
```

This invokes the repository's existing idempotent Ubuntu/Debian provisioner and installs the custom fork branch. The first run prints a one-time claim URL and password. Open that URL only through the SSH tunnel, save the password in a password manager, and do not paste it into chat or commit it to Git.

After installation, sign in to GitHub from a shell on the VM if the provisioner did not complete the interactive sign-in:

```bash
gh auth login
```

The office's first AI worker may require provider sign-in in its terminal (for example, Claude Code `/login`). Provider authentication is separate from Oracle account authentication and may require an existing subscription or API billing. Do not enter a paid provider key unless you have explicitly chosen that cost.

## 5. Useful administration commands

```bash
sudo systemctl status agent-office
sudo journalctl -u agent-office -f
sudo systemctl restart agent-office
```

To update from the same fork branch, rerun the provisioner command in section 4. It is designed to be idempotent.

## Important project status

- The 15 specialist roles in `custom/agent-team.json` are a role registry/configuration foundation, not 15 independently running workers yet.
- The ChatGPT command bridge described in `docs/chatgpt-command-bridge-plan.md` is not implemented yet.
- Deploying the office does not automatically connect it to this ChatGPT conversation.
- The cloud VM can host the office, but actual AI worker execution still depends on signing in to a supported model provider; free compute does not make model inference or provider subscriptions free.

## Cost guardrails

- Stay on the Free Tier; never upgrade to Pay As You Go for this setup.
- Use only resources explicitly marked Always Free-eligible in the Oracle console.
- Do not add paid disks, load balancers, reserved public IPs, premium images, or other paid resources.
- Check **Billing & Cost Management → Cost Analysis** and **Governance & Administration → Limits, Quotas and Usage** periodically.
- If Oracle cannot provide an Always Free instance in the selected home region, wait and retry later. Do not solve capacity errors by selecting a paid shape.
