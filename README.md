# Lead Follow-up Automation

> Automated lead follow-up system that nurtures prospects until they convert or opt out — built with n8n, Gmail, and Google Sheets.

## The Problem

Sales teams lose deals not because leads aren't interested, but because nobody follows up consistently. A lead that doesn't get a second touch within 48 hours has a much lower probability of converting. Manual follow-up is error-prone and time-consuming: someone has to remember who needs a reply, when, and what to say.

This workflow takes a list of leads (in a Google Sheet) and runs a structured follow-up sequence automatically. The sales team only steps in when a lead actually replies.

## How It Works

1. **Trigger** — New rows added to the "Leads" Google Sheet (manually, from a form, or pushed from a CRM) kick off the workflow.
2. **Personalize** — The workflow reads the lead's name, company, and source, then renders a personalized first email from a template.
3. **First email** — Sent through Gmail with tracking metadata so future steps know what was sent.
4. **Wait & check** — After a configurable delay (e.g. 2 days), the workflow checks whether the lead replied or the row's status changed.
5. **Sequence follow-ups** — If no reply, sends the next email in the sequence (up to 3-4 touches with increasing time gaps).
6. **Mark and stop** — When the lead replies, opts out, or finishes the sequence, the row status updates to `Replied`, `Opted Out`, or `Completed`.

## Stack

- **n8n** — workflow orchestration
- **Gmail** — outbound email and reply detection
- **Google Sheets** — lead database and status tracking

## Screenshots

See [`/screenshots`](./screenshots/) — workflow diagram, sheet structure, and sample email output.

## How to Replicate

1. Import [`workflow.json`](./workflow.json) into your n8n instance (Workflows → Import from File).
2. Create a Google Sheet with these columns: `Name`, `Email`, `Company`, `Source`, `Status`, `Last Contacted`, `Touch Count`.
3. Configure credentials in n8n:
   - **Gmail OAuth2** — for sending and reading replies
   - **Google Sheets OAuth2** — pointing to your spreadsheet
4. Adjust the email templates in the `Compose Email` nodes to match your tone and offer.
5. Tune the delay between touches in the `Wait` nodes (defaults: 2d, 4d, 7d).
6. Activate the workflow and start adding leads.

## Customization Ideas

- Add Telegram/Slack notifications when a lead replies, so the sales rep gets pinged immediately.
- Push converted leads to a CRM (HubSpot, Pipedrive) automatically.
- Add AI-based reply classification (`interested` / `not interested` / `needs follow-up`) to triage incoming responses.

---

Part of the [AI Automation portfolio](https://github.com/Echitoh) by Ezequiel Andrade.
