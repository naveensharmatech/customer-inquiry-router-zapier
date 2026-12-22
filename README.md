![Customer Inquiry Router — Gmail, Zapier and Claude](docs/assets/banner.svg)

<div align="center">

# Customer Inquiry Router

**A reference workflow for classifying incoming customer email by priority and routing it through Zapier Paths.**

![Gmail](https://img.shields.io/badge/Gmail-EA4335?logo=gmail&logoColor=white)
![Zapier](https://img.shields.io/badge/Zapier-FF4A00?logo=zapier&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?logo=anthropic&logoColor=white)
![HubSpot](https://img.shields.io/badge/HubSpot-FF7A59?logo=hubspot&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![License](https://img.shields.io/github/license/naveensharmatech/customer-inquiry-router-zapier?color=a7d94f)

[Setup](SETUP.md) · [Workflow](WORKFLOW.md) · [Deployment](DEPLOYMENT.md) · [Monitoring](MONITORING.md) · [FAQ](FAQ.md)

</div>

## Overview

Customer Inquiry Router is a learning and reference project for an email-triage pattern: receive an email, classify its priority, and use Zapier Paths to select a follow-up action. It includes a Claude API code-step example, a local keyword-based classifier, synthetic test cases, configuration examples, and a sample Zap blueprint.

**This repository is not proof of a currently connected or running Zap.** Gmail, Zapier, Anthropic, and HubSpot accounts must be configured and tested by the person deploying the workflow.

## What the code currently does

There are two distinct classification examples:

- **Zapier Claude step** (`zapier/step-3-code.js`): sends the subject and body to the Anthropic Messages API and expects exactly one of `HIGH`, `MEDIUM`, or `LOW`. It returns the priority, subject, sender, and processing timestamp. It does not return a category, sentiment, calibrated confidence score, or owner queue.
- **Local keyword classifier** (`code/email-classifier.js`): applies keyword and rule-based heuristics to produce priority, sentiment, intent, and a rule-strength score. The score is not a calibrated probability, and this local classifier is not the same as the Claude code step used in the Zap example.

The current Zap code sample does not implement confidence-based human review. Add and validate that behaviour separately before describing it as an active workflow feature.

## Reference flow

```mermaid
flowchart LR
    A([Gmail: new email]) --> B[Code by Zapier]
    B --> C[Anthropic API]
    C --> D[HIGH / MEDIUM / LOW]
    D --> E{Zapier Paths}
    E --> F[Configured high-priority action]
    E --> G[Configured medium-priority action]
    E --> H[Configured low-priority action]
```

The repository's sample blueprint includes Gmail acknowledgements and a HubSpot contact action on the MEDIUM path. These are proposed Zap actions in a reference configuration, not verified live connections. Configure account connections, recipient mapping, CRM properties, response copy, and failure handling in your own Zapier workspace.

## Example output

The Claude step is expected to return one of the three priority labels. A separate illustrative local keyword-classifier result can include fields such as:

```json
{
  "priority": "MEDIUM",
  "sentiment": "NEUTRAL",
  "intent": "billing",
  "confidence": 0.6,
  "metadata": {
    "classifier": "keyword-based",
    "version": "1.0.0"
  }
}
```

This example is synthetic. The local score is a heuristic rule-strength value, not a model probability or measured accuracy.

## Repository map

| Path | Contents |
| --- | --- |
| `code/claude-classifier.js` | Local Anthropic API client that returns a priority label and currently includes placeholder metadata fields |
| `code/email-classifier.js` | Local keyword-based priority, sentiment, and intent heuristics |
| `code/utils.js` | Email parsing and helper functions |
| `zapier/step-3-code.js` | Code by Zapier example that calls Claude and returns priority only |
| `zapier/zap-blueprint.md` | Human-readable reference workflow |
| `zapier/zap-export.json` | Illustrative configuration; not a verified live Zap export |
| `config/`, `examples/` | Configuration and synthetic examples |
| `tests/` | Local keyword-classifier tests and sample emails |
| `docs/` | Architecture, workflow, setup, and performance-measurement guidance |

## Getting started

Prerequisites: Node.js 18 or later and your own provider accounts if you intend to configure the external workflow.

```bash
git clone https://github.com/naveensharmatech/customer-inquiry-router-zapier.git
cd customer-inquiry-router-zapier
npm install
npm test
```

The local test suite exercises the keyword classifier and regression fixtures. It does not call the Anthropic API, connect to Gmail or HubSpot, or execute a Zap.

For external setup, follow [SETUP.md](SETUP.md), [WORKFLOW.md](WORKFLOW.md), and [DEPLOYMENT.md](DEPLOYMENT.md). Keep real API credentials in the relevant provider's secret settings; never commit them.

## Important limitations

- No connected Gmail, Anthropic, Zapier, or HubSpot account is verified by this repository.
- The Claude code step returns only a priority label; it does not currently provide a calibrated confidence score, sentiment, intent, or human-review decision.
- The local keyword classifier is heuristic and needs evaluation against representative, human-labelled messages before operational use.
- The sample Zap export contains illustrative actions and must be reviewed for account mapping, duplicate handling, error paths, privacy, and response wording before deployment.
- The repository contains no verified production telemetry for latency, success rate, volume, or classification accuracy. Do not use historic figures in old sample metadata as performance evidence.

## Responsible use

Use only email data you are authorised to process. Minimise the content sent to external AI services, document the applicable retention and access controls, and keep a human responsible for consequential customer decisions. Review automated acknowledgements before enabling them; do not promise response times or outcomes unless your team can meet them.

## License

MIT — see [LICENSE](LICENSE).

Built by [Naveen Sharma](https://naveensharma.net/) · [Opility](https://opility.com/)
