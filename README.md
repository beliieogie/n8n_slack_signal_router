# n8n Slack Signal Router

Routes product events to the team that can act on them in Slack, logs every signal, and catches, alerts on, and resends anything that fails.

![Signal router canvas](screenshots/signal-router.png)

## What changed in this update and why

The first version routed signals correctly, but if Slack or Google Sheets hiccuped, a signal could be lost without anyone knowing. This update makes the router something a team can rely on and someone else can maintain.

| Change | Why |
|---|---|
| Retry On Fail (3 tries, 2s apart) on every Slack and Sheets step | Rate limits and timeouts are usually brief. Retrying keeps a short blip from dropping a signal. |
| Separate error workflow with a Slack DM alert | Failures surface right away with the failed step, error, account, and a link to the run, instead of being found days later. |
| Failed Events log with the original event data | Every failed event is saved in full, so nothing is lost and it can be resent. |
| One-click resend lane with Status tracking | Failed events can be resent without touching code. Status (Needs resend, Resent, Won't resend) shows what's handled. |
| Switch fallback to "Unrouted" | Events with no data or an unknown type used to disappear. Now they're logged. |
| Least-privilege API key (`execution:read` only) | The error workflow can read failed runs and nothing else. |

## The problem

Some product events are revenue moments: an account hits its send limit, runs out of balance, gets stuck in registration, or opts out. Those events usually sit in a log where reps never see them. This router pushes each one to the right Slack channel with the context needed to act, and keeps a record of every signal sent.

## How it works

```mermaid
flowchart LR
  A[Webhook] --> B[Dedupe on webhook-id]
  B --> C{Switch}
  C -->|BUSINESS_020| S[Slack: Sales]
  C -->|BUSINESS_003| CS[Slack: CS]
  C -->|changes_requested| O[Slack: Onboarding]
  C -->|contact.opt_out| D[Slack: Do Not Contact]
  C -->|MARKETING| M[Slack: Marketing]
  C -->|no match| U[Unrouted]
  S & CS & O & D & M & U --> L[(Sent Signal Log)]
```

| Signal | Trigger | Routed to |
|---|---|---|
| Expansion | `reason_code = BUSINESS_020` (hit onboarding send limit) | Sales |
| Churn risk | `reason_code = BUSINESS_003` (out of balance, messages blocked) | CS |
| Stuck in setup | `event = channel.changes_requested` | Onboarding |
| Opt-out | `event = contact.opt_out` | Do Not Contact |
| Campaign moment | `category = MARKETING` (template approved) | Marketing |
| Anything else | no rule matched | Logged as Unrouted |

## Reliability layer

![Error handler canvas](screenshots/error-handler.png)

- **Dedupe:** drops repeat deliveries of the same `webhook-id`.
- **Retries:** every Slack and Sheets step retries 3 times, 2 seconds apart, so a brief outage doesn't drop a signal.
- **Error workflow:** if a run still fails, a separate workflow pulls the original event from the n8n API, logs it to a Failed Events tab, and DMs the owner with the failed step, error, account, and a link to the run.
- **One-click resend:** reads rows marked `Needs resend`, sends each back through the router, and marks it `Resent`. Rows can also be set to `Won't resend`.
- **Fallback:** events that match no rule are logged as `Unrouted` instead of disappearing.

## Edge cases found in testing

| What broke | Fix |
|---|---|
| The same webhook delivered twice | Dedupe drops it (tested by resending the same id) |
| Resent events blocked by Dedupe | Resends get a new id: `replay-<original id>-<timestamp>` |
| Two resends at once overwrote each other's row in Sheets | Resends go out one at a time, 2 seconds apart |
| Marking a row resent blanked its other columns | Update step only writes Run ID (match key) and Status |
| Events with no data or an unknown type were silently dropped | Switch fallback logs them as Unrouted |
| Google login expired after 7 days (OAuth app in testing mode) | App published; the error workflow now surfaces auth failures right away |

## Design choices

- **Deterministic logic, no LLM.** Routing on known codes needs to be exact and auditable, so it uses a Switch and a small Code step. An LLM would fit next for summarizing account context inside the alert.
- **Least-privilege API key.** The error workflow's n8n key can only read executions.
- **Google Sheets as the log** so non-technical teammates can see and act on it. At higher volume, this should move to a database or warehouse.

## Setup

1. Import `signal_router.json` and `signal_router_error_handler.json`.
2. Connect Slack and Google Sheets credentials, and update the channel IDs.
3. Create an n8n API key with only the `execution:read` scope. Add it as a Header Auth credential named `X-N8N-API-KEY`.
4. Create a Sheet with two tabs:
   - **signal log:** Event Time, Event, Reason Code, Account ID, Routed To, Logged At, Webhook ID
   - **failed events:** Failed at, Run ID, Failed step, Error message, Event, Account ID, Webhook ID, Original event data, Status, Run link
5. Publish the error handler, set it as the router's Error Workflow, then publish the router.

## What's next

- Pull account owner and ARR from Salesforce into each alert
- Run resends on a schedule instead of manually
- Track time from signal to rep action, per signal type
