# Signal Router (n8n)

An n8n workflow that takes in messaging platform webhook events, routes each one to the right team in Slack, and logs every alert to Google Sheets.

## What it does

| Signal | Trigger | Routed to |
|---|---|---|
| Expansion | Account hit its onboarding send limit (`BUSINESS_020`) | Sales |
| Churn risk | Account ran out of balance and messages are blocked (`BUSINESS_003`) | CS |
| Stuck in setup | Channel registration needs changes (`channel.changes_requested`) | Onboarding |
| Opt-out | Contact texted STOP (`contact.opt_out`) | Do Not Contact |
| Campaign | Marketing template approved (`category = MARKETING`) | Marketing |

## How it works

1. **Webhook** receives the event as a POST.
2. **Dedupe** drops repeat deliveries using the `webhook-id` header, so retries don't create duplicate alerts.
3. **Switch** reads the reason code, event type, or category and picks the team.
4. **Slack** posts a short alert with the account ID and context to that team's channel.
5. **Google Sheets** logs the event time, event, reason code, account, team, and webhook ID.

## Setup

1. In n8n, go to **Workflows > Import from File** and choose `signal_router.json`.
2. Connect your own Slack and Google Sheets credentials.
3. Replace the `YOUR_..._CHANNEL_ID` placeholders with your Slack channel IDs.
4. Replace `YOUR_GOOGLE_SHEET_ID` with your sheet's ID. The sheet needs these columns: Event Time, Event, Reason Code, Account ID, Routed To, Logged At, Webhook ID.

## Test it

```bash
curl -X POST http://localhost:5678/webhook-test/sent-signals \
  -H "Content-Type: application/json" \
  -H "webhook-id: test-001" \
  -d '{
    "event": "contact.opt_out",
    "timestamp": "2026-11-04T15:20:00Z",
    "payload": {
      "account_id": "acct_demo_123",
      "from": "+14155551234",
      "opt_out": true,
      "channel": "sms",
      "text": "STOP"
    }
  }'
```

All sample data is fake.
