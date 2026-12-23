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

[Portfolio](https://naveensharma.net/) · [Opility](https://opility.com/) · [Setup](SETUP.md) · [Workflow](WORKFLOW.md) · [Deployment](DEPLOYMENT.md) · [FAQ](FAQ.md)

</div>

## Overview

Customer inquiries land in a shared inbox and wait for a human to read, classify, and assign them. That manual triage is slow, inconsistent, and easy to drop.

Customer Inquiry Router is a reference project for email-priority triage. The current Zapier code sample asks Claude for one of three labels — HIGH, MEDIUM, or LOW — and the sample paths send different Gmail responses; the MEDIUM path also creates a HubSpot contact. The current Zapier code does not return a calibrated confidence score or implement a human-review branch. The local keyword classifier has separate rule-based confidence values, but those are not used by the Claude Zapier step.

This repository contains workflow documentation, JavaScript classifier examples, a reference configuration, and local tests. It is not evidence that a live Zap is currently connected or deployed. Configure and verify each integration in your own accounts before use.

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
2. **Classify** — the current Zapier code sample asks Claude for a priority label only: HIGH, MEDIUM, or LOW.
3. **Route** — the reference paths send Gmail responses for all three labels; the MEDIUM path also creates a HubSpot contact. The sample does not implement category-to-owner assignment or a general HubSpot route for every priority.
4. **Review** — human review is a recommended safeguard for ambiguous or malformed results, but it is not implemented in the current Zapier code sample.

## Example

An illustrative inquiry and the classification/routing shape the workflow produces:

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

## What's in this repository

| Path | Contents |
| --- | --- |
| `code/` | JavaScript classification modules (`claude-classifier.js`, `email-classifier.js`, `utils.js`) |
| `zapier/` | Workflow blueprint, illustrative JSON configuration, and the Code by Zapier step example |
| `config/`, `examples/` | Configuration and example material |
| `tests/` | Test runner, regression tests, test cases, and sample emails |
| [SETUP.md](SETUP.md) | Prerequisites and account setup |
| [WORKFLOW.md](WORKFLOW.md) | Step-by-step Zap construction |
| [DEPLOYMENT.md](DEPLOYMENT.md) | Deployment and testing in your own accounts |
| [MONITORING.md](MONITORING.md) | Monitoring and failure handling |
| [FAQ.md](FAQ.md) | Frequently asked questions |
| [.env.example](.env.example) | Example environment variables (placeholder values only) |

## Getting started

You will need your own Gmail, Zapier, Claude API, and HubSpot accounts. Multi-step Zaps require a paid Zapier plan.

```bash
git clone https://github.com/naveensharmatech/customer-inquiry-router-zapier.git
cd customer-inquiry-router-zapier
cp .env.example .env   # fill in your own values; never commit real secrets
npm install
npm test
```

Then follow, in order:

1. **[SETUP.md](SETUP.md)** — prerequisites and account setup.
2. **[WORKFLOW.md](WORKFLOW.md)** — Gmail trigger → Claude classification → branching → HubSpot actions.
3. **[DEPLOYMENT.md](DEPLOYMENT.md)** — deploying and testing in your own accounts.
4. **[MONITORING.md](MONITORING.md)** — what to watch once it is running.

Requires Node.js 18 or later for the local code and tests. There is no local server to run: the workflow itself runs in Zapier.

## Configuration

Copy `.env.example` to `.env` and replace every placeholder with your own values. The example file documents placeholder settings for the sample integration. Do not assume that every setting is consumed by the current Zapier code step. Keep real API keys in your own secret store or account settings — never commit them.

## Limitations

- This is a workflow you deploy in your own accounts, not a hosted service; account plans, API quotas, and CRM configuration are yours to manage.
- Classification quality depends on the categories, prompts, and thresholds you configure — review the human-review queue and tune thresholds against your own inquiry mix before relying on automatic routing.
- Routing destinations and owner queues must be adapted to your HubSpot setup.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Improvements to classification prompts, routing rules, tests, and documentation are welcome.

## License

MIT — see [LICENSE](LICENSE).

---

<div align="center">

Built by **[Naveen Sharma](https://naveensharma.net/)**, AI Automation & Integration Engineer · Founder of **[Opility](https://opility.com/)**

</div>
