# n8n Slack Signal Router

**The problem:** some product events are revenue moments (an account hits its send limit, runs out of balance, gets stuck in setup, or opts out), but they usually sit in a log where reps never see them.

**What this does:** it sends each of those events to the team that can act on it, right in Slack, and logs every signal it sends. If something breaks along the way, it tries again, alerts me, and saves the event so I can resend it.

![Signal router workflow](screenshots/signal-router.png)

## What's new in this version

The first version routed signals well, but it had a blind spot. If Slack or Google Sheets had a hiccup, a signal could get lost and nobody would know. This update fixes that, so a team can count on it and someone other than me can keep it running.

Here's what I added:

- **Retries.** Every Slack and Sheets step now tries up to 3 times, 2 seconds apart. Most outages are brief, so a quick blip doesn't cost us a signal.
- **Error alerts.** If a step still fails, a separate workflow sends me a Slack DM with what broke, the account it affected, and a link to the failed run.
- **A failed events log.** Every failed event gets saved with its original data, so nothing disappears.
- **One-click resend.** I can send failed events back through the router without touching any code. A status column tracks what's been handled: Needs resend, Resent, or Won't resend.
- **A catch-all for unknown events.** Events with no data or an unfamiliar type used to vanish. Now they're logged as "Unrouted."
- **A locked-down API key.** The error workflow's n8n key can only read past runs. It can't change anything.

The original version is saved in [archive/v1](archive/v1/) and under the [v1 tag](../../tree/v1) if you want to compare.

## How it works

An event comes in through a webhook. The router drops any duplicates, checks what kind of signal it is, posts it to the right Slack channel, and logs it.

```mermaid
flowchart LR
  A[Webhook] --> B[Drop duplicates]
  B --> C{What kind of signal?}
  C -->|BUSINESS_020| S[Slack: Sales]
  C -->|BUSINESS_003| CS[Slack: CS]
  C -->|changes_requested| O[Slack: Onboarding]
  C -->|contact.opt_out| D[Slack: Do Not Contact]
  C -->|MARKETING| M[Slack: Marketing]
  C -->|no match| U[Unrouted]
  S & CS & O & D & M & U --> L[(Signal log)]
```

| Signal | What triggers it | Who hears about it |
|---|---|---|
| Expansion | An account hit its onboarding send limit (`BUSINESS_020`) | Sales |
| Churn risk | An account ran out of balance and messages are blocked (`BUSINESS_003`) | CS |
| Stuck in setup | A registration needs changes (`channel.changes_requested`) | Onboarding |
| Opt-out | A contact texted STOP (`contact.opt_out`) | Do Not Contact |
| Campaign moment | A marketing template got approved (`category = MARKETING`) | Marketing |
| Anything else | Nothing matched | Logged as Unrouted |

## When something goes wrong

![Error handler workflow](screenshots/error-handler.png)

The error handler has two parts. The first runs on its own whenever the router fails: it pulls the original event from n8n, saves it to the failed events tab, and DMs me. The second is a resend button. It picks up everything marked "Needs resend," sends each event back through the router one at a time, and marks it "Resent."

## What testing caught

I tested this end to end by breaking things on purpose, and found a few problems worth fixing:

- **The same event arriving twice.** The duplicate check drops it. I confirmed this by sending the same event again.
- **Resent events getting blocked as duplicates.** Resends now get a fresh ID that still points back to the original.
- **Two resends overwriting each other in Sheets.** When two writes landed at the same moment, one replaced the other. Resends now go out one at a time, 2 seconds apart.
- **Marking a row "Resent" wiped its other columns.** The update step now only touches the Status column.
- **Unknown events disappearing.** They're now logged as Unrouted.
- **Google logging me out every 7 days.** That came from how the Google app was set up. I fixed the setup, and the error alerts now flag login problems right away.

## A few choices I made

- **No AI in the routing.** Sorting events by known codes needs to be exact and easy to check, so it uses a Switch node and a little code. Where AI would actually help is next: summarizing account context inside each alert.
- **Google Sheets for the log.** It's easy for anyone on the team to read and act on. If volume grew, I'd move it to a database.

## Setting it up

1. Import `signal_router.json` and `signal_router_error_handler.json` into n8n.
2. Connect your Slack and Google Sheets accounts, then swap in your own channel IDs and Sheet.
3. Create an n8n API key with only the `execution:read` permission. Save it as a Header Auth credential named `X-N8N-API-KEY`.
4. Make a Google Sheet with two tabs:
   - **signal log:** Event Time, Event, Reason Code, Account ID, Routed To, Logged At, Webhook ID
   - **failed events:** Failed at, Run ID, Failed step, Error message, Event, Account ID, Webhook ID, Original event data, Status, Run link
5. Publish the error handler, set it as the router's Error Workflow, then publish the router.

## What I'd add next

- Pull the account owner and ARR from Salesforce into each alert
- Run resends on a schedule instead of by hand
- Track how long it takes a rep to act on each kind of signal
