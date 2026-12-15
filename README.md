# NovaPay — AI-Agent-Driven Infrastructure Assessment on AWS

**Role:** Infrastructure & Operations Engineer · **Stack:** AWS · Claude Code · AI agents · AWS Systems Manager ·
CloudWatch · Linux · Git/GitHub

![Solution architecture](architecture.png)

## The problem
A payments platform deployed in my own AWS account, in an engagement based on a real fintech scenario: a serverless app (API Gateway,
Lambda, DynamoDB, S3) plus one legacy EC2 server that pays the merchants every evening. No documentation, no inventory,
and the previous admin was gone. The ask from the engineering lead: "Tell me what we have."

## What I did
- Directed a team of AI agents (Claude Code), each defined as a file in `.claude/agents/`, and wrote the agent's
  memory (`CLAUDE.md`) with the rules: read only, never print a secret, plan first and wait for my OK.
- Had the `infra-engineer` agent assess the legacy server through AWS Systems Manager (SSM Run Command: no passwords,
  no SSH keys) and the serverless side in CloudWatch (Lambda metrics, logs, alarms).
- Reviewed every plan before approving it, and checked every finding myself.
- Had a second, independent `security-reviewer` agent review the runbook.

## Results
- **6 operational risks found** and each one matched to a row of the platform's status page:

| # | Risk | Evidence | Impact |
|---|---|---|---|
| 1 | Disk 93% full (a debug log that never stops) | `df -h` through SSM | When it fills, the payouts stop |
| 2 | Payouts job scheduled twice | two timers in `/etc/cron.d` | Merchants paid twice: [$ amount] over [N] evenings |
| 3 | SSH open to the internet with root login, and an old admin page on port 8081 with a default password | security group + `sshd` settings | Anyone could try to get in, or change where payouts go |
| 4 | Backups stopped [N] days ago, and none ever left the server | backup folder + empty backups bucket | No way to recover the data |
| 5 | The API has no alarm | CloudWatch alarms | If checkout breaks, nobody is told |

- **Incident runbook:** `RUNBOOK.md`, one card per risk (symptom, how to confirm, safe fix, how to verify, who to call),
  validated by a second, independent security-review agent.
- **Prioritized remediation plan:** `FINDINGS.md`, one page for the engineering lead, ordered by risk, in business terms
  (money, customers, data).

## Evidence
| What it shows | Screenshot |
|---|---|
| The agent's plan and my approval | ![plan](01-plan-and-go.png) |
| The agents and CLAUDE.md in the repo | ![agents](02-agents-and-claude-md.png) |
| The read-only commands on the legacy server through SSM | ![ssm](03-ssm-commands.png) |
| The inventory and a runbook card | ![runbook](05-runbook-card.png) |
| The findings next to the status page | ![findings](06-findings-and-status.png) |

## How it works
1. The platform runs in my AWS account (one CloudFormation stack).
2. The agent gets its own limited AWS identity, read only.
3. I give the `infra-engineer` agent the assessment, review its plan, then approve it.
4. I review the inventory, the runbook and the findings, and commit them.

## What I learned
- An agent's output is only as good as the direction it gets. A broad request like "assess this infrastructure" leaves it to decide what matters, so it helps to spell out the scope, what it may and may not touch, and what the finished result should look like. Setting limits up front, such as read-only access during an assessment, lets the agent investigate without risking changes to the environment.
- Reviewing the plan before the agent acts is the cheapest point to catch a wrong assumption or a missed system. Its findings also need checking, because an agent can state something confidently that the evidence doesn't support. I now treat each finding as a claim to verify against the actual configuration, logs or console output before I report it or act on it.
- Legacy servers often carry undocumented dependencies and manual fixes that only one or two people remember. A runbook turns that knowledge into steps anyone on call can follow, which matters most during an incident, when there is little time to investigate from scratch. It also has to be kept current, since an outdated runbook can send a responder in the wrong direction.
---
Dominick DeQuarto · https://www.linkedin.com/in/dominick-dequarto/ · https://medium.com/@ddequarto/an-ai-agent-driven-infrastructure-assessment-on-aws-for-fintech-5affcbdc5fc7

Built hands-on during the AI Agents Bootcamp (The Cloud Bootcamp).
