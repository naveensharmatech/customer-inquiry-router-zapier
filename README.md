![Customer Inquiry Router — Gmail to Zapier to Claude to HubSpot](docs/assets/banner.svg)

<div align="center">

# Customer Inquiry Router

**AI-assisted triage for customer inquiries: Gmail in, Claude classification, HubSpot routing out — with a human-review path when confidence is low.**

![Gmail](https://img.shields.io/badge/Gmail-EA4335?logo=gmail&logoColor=white)
![Zapier](https://img.shields.io/badge/Zapier-FF4A00?logo=zapier&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?logo=anthropic&logoColor=white)
![HubSpot](https://img.shields.io/badge/HubSpot-FF7A59?logo=hubspot&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![License](https://img.shields.io/github/license/naveensharmatech/customer-inquiry-router-zapier?color=a7d94f)
![Last commit](https://img.shields.io/github/last-commit/naveensharmatech/customer-inquiry-router-zapier?color=a7d94f)

[Portfolio](https://naveensharma.net/) · [Opility](https://opility.com/) · [Deployment guide](DEPLOYMENT.md) · [FAQ](FAQ.md) · [Monitoring](MONITORING.md)

</div>

> **Honest status first.** This is a reference implementation with tests and documentation. The live Zap is **inactive after the Zapier trial expired**, end-to-end operation in a production account is **not established**, and the impact figures below are **reported, not independently audited**. The code and docs are here so you can inspect, adapt, and re-deploy the pattern in your own accounts.

## The problem

Customer inquiries land in a shared inbox and wait for a human to read, classify, and assign them. That manual triage is slow, inconsistent, and easy to drop. This project automates the first pass: classify each inquiry with an LLM, route it to the right place in the CRM, and escalate anything uncertain to a human instead of guessing.

## How it works

```mermaid
flowchart LR
    A([Customer email]) --> B[Gmail<br/>new inquiry trigger]
    B --> C[Zapier<br/>orchestration]
    C --> D[Claude<br/>classification]
    D --> E{Confidence<br/>check}
    E -->|High confidence| F[HubSpot<br/>create / update record<br/>+ assign owner queue]
    E -->|Low confidence| G[Human review<br/>no silent guessing]
    F --> H([Routed inquiry])
    G --> H
```

1. **Trigger** — a new inquiry arrives in Gmail and starts the Zap.
2. **Classify** — Claude reads the inquiry and returns a structured classification (category, intent, and a confidence signal) rather than free text alone.
3. **Route** — Zapier branches on the classification: confident results create/update the HubSpot record and assign it to the matching owner queue.
4. **Escalate** — low-confidence or malformed results go to human review. The system is designed to say "I'm not sure" instead of misrouting quietly.

## Illustrative payload & routing

The shape below is illustrative of the pattern documented in this repo (see [WORKFLOW.md](WORKFLOW.md) and [FAQ.md](FAQ.md) for the repo's own details):

```json
{
  "inquiry": {
    "from": "customer@example.com",
    "subject": "Question about my invoice",
    "body": "Hi, I was charged twice this month. Can you check?"
  },
  "classification": {
    "category": "billing",
    "intent": "billing_dispute",
    "confidence": 0.93
  },
  "routing": {
    "destination": "hubspot",
    "owner_queue": "billing",
    "human_review": false
  }
}
```

| Classification outcome | Route |
| --- | --- |
| High-confidence category match | HubSpot record created/updated, assigned to that category's owner queue |
| Low confidence or ambiguous intent | Human review queue — a person decides before anything is assigned |
| Malformed / unparseable AI output | Human review, with the raw payload preserved for debugging |

## Reported impact (not audited)

Figures reported from the original run — including **~98% of inquiries triaged automatically** — are **reported figures, not independently audited**, and they predate the Zap going inactive. Treat them as the author's report of what the workflow did while it ran, not as a benchmark this repository can currently reproduce. End-to-end behaviour in a fresh production account has not been established; re-deploying it (below) is how you'd verify it in your own environment.

## Quick start

This is a workflow pattern plus supporting JavaScript, not a one-click app — you recreate the Zap in your own accounts:

```bash
git clone https://github.com/naveensharmatech/customer-inquiry-router-zapier.git
cd customer-inquiry-router-zapier
cp .env.example .env   # fill in your own values; never commit real secrets
```

Then follow, in order:

1. **[SETUP.md](SETUP.md)** — prerequisites and account setup.
2. **[WORKFLOW.md](WORKFLOW.md)** — the step-by-step Zap construction (Gmail trigger → Claude classification → branching → HubSpot actions).
3. **[DEPLOYMENT.md](DEPLOYMENT.md)** — deploying and testing it in your own accounts, including the test suite in this repo.
4. **[MONITORING.md](MONITORING.md)** — what to watch once it's running, and how failures surface.
5. **[FAQ.md](FAQ.md)** — common questions, including the trial-expiry status above.

You'll need your own Gmail, Zapier (a paid plan for multi-step Zaps), Claude API, and HubSpot accounts.

## Repository guide

| File | What's in it |
| --- | --- |
| [README.md](README.md) | This overview |
| [SETUP.md](SETUP.md) | Setup entry point |
| [WORKFLOW.md](WORKFLOW.md) | Workflow construction |
| [DEPLOYMENT.md](DEPLOYMENT.md) | Deployment and testing |
| [MONITORING.md](MONITORING.md) | Monitoring and failure handling |
| [FAQ.md](FAQ.md) | Frequently asked questions |
| [CHANGELOG.md](CHANGELOG.md) | Change history |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to contribute |
| [.env.example](.env.example) | Example environment variables (no real secrets) |

## Status & caveats

- ⚠️ The original Zap is **inactive** — the Zapier trial expired. Nothing in this repo is currently routing live mail.
- ⚠️ End-to-end operation in a production account is **not established**; the tests and docs cover the classification/routing logic and the intended workflow.
- ⚠️ Impact figures (including ~98% automated triage) are **reported, not audited**.
- ✅ Classification/routing logic, tests, deployment, monitoring, and FAQ documentation are in the repo for inspection and reuse.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Improvements to the classification prompts, routing rules, tests, and docs are welcome — please keep the honest-status labelling intact in any change.

## License

See [LICENSE](LICENSE).

---

<div align="center">

Built by **[Naveen Sharma](https://naveensharma.net/)**, AI Workflow Automation Specialist · Founder of **[Opility](https://opility.com/)**

</div>
