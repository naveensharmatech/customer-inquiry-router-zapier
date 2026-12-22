# Zap Blueprint: Customer Inquiry Router

## Status

This document describes a reference Zapier configuration. It does not establish that a live Zap exists or that Gmail, Anthropic, and HubSpot accounts are connected. Configure and test each connection in the target Zapier workspace.

## Reference flow

```text
Gmail — New Email
        |
        v
Code by Zapier — call Anthropic Messages API
        |
        v
Return one priority label: HIGH / MEDIUM / LOW
        |
        v
Zapier Paths — compare the priority value
   |             |             |
  HIGH         MEDIUM          LOW
   |             |             |
Gmail reply   HubSpot contact  Gmail reply
              + Gmail reply
```

## Step 1 — Gmail trigger

Choose the Gmail trigger that matches the mailbox and message policy. Map the sender, subject, and plain-text body into the code step. Decide how to handle attachments, quoted threads, automated messages, and messages from internal/system senders before enabling the Zap.

## Step 2 — Code by Zapier

The supplied example in [`step-3-code.js`](step-3-code.js) calls the Anthropic Messages API and asks for a single priority label. It expects `HIGH`, `MEDIUM`, or `LOW` and returns:

- `priority`
- `subject`
- `from`
- `processedAt`

It does not return sentiment, intent, a confidence score, or a human-review flag. It also does not implement retry/backoff or a fallback classifier in the code sample. Add and test those behaviours before relying on them.

Store the Anthropic API key in the Code by Zapier environment/secret settings. Never paste a real key into the exported configuration or repository.

## Step 3 — Zapier Paths

Create three paths using exact matches on the returned priority value.

| Path | Condition | Example action |
| --- | --- | --- |
| A — High | `priority` equals `HIGH` | Send an acknowledgement or escalate to a staffed owner |
| B — Medium | `priority` equals `MEDIUM` | Optionally create a HubSpot contact, then send an acknowledgement |
| C — Low | `priority` equals `LOW` | Send an approved self-service response |

The actions in the sample export are illustrative. Verify sender mapping, CRM field mapping, duplicate-contact handling, and message content in your own account. Do not promise response times or issue resolution unless your team has approved and can meet those commitments.

## Integration setup

- **Gmail:** connect the intended mailbox and grant only the permissions needed for the trigger and any reply action.
- **Anthropic:** configure the API key securely and verify the model identifier and current provider requirements.
- **HubSpot:** connect the intended portal, map properties to fields that exist in that portal, and decide how duplicates should be handled.

No account connection is asserted by this repository.

## Testing

Before enabling the Zap:

1. Use synthetic messages for each priority path.
2. Verify the Code step returns only one allowed label.
3. Test missing sender, subject, or body values.
4. Test provider authentication failures, rate limits, malformed responses, and timeouts.
5. Confirm the right path runs and no message is sent to an unintended recipient.
6. Verify HubSpot contact creation and duplicate handling in a test portal.
7. Review acknowledgement copy and privacy/retention requirements.
8. Record the Zap run IDs and outcomes as evidence.

The local `npm test` suite checks the JavaScript keyword classifier. It does not execute this Zap, call Anthropic, or verify Gmail/HubSpot actions.

## Measurement

Do not treat the old sample metrics as verified results. Measure latency, task usage, error rate, delivery, and classification quality in the target accounts. Use a human-labelled sample to evaluate the priority classifier before enabling consequential routing.

## Related documentation

- [README](../README.md)
- [Setup](../SETUP.md)
- [Deployment](../DEPLOYMENT.md)
- [Performance measurement](../docs/PERFORMANCE.md)
