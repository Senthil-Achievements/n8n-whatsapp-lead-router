# n8n-whatsapp-lead-router

An importable **n8n workflow** that turns inbound WhatsApp messages (WhatsApp Business Cloud API) into qualified leads: it verifies the Meta webhook, parses messages, scores buying intent, pushes the lead to your CRM, and sends a compliant reply — without unofficial automation that gets numbers banned.

Two workflow files are included:

| File | Purpose |
| --- | --- |
| `workflows/whatsapp-lead-router.json` | Main workflow — webhook verification, parsing, opt-out handling, intent scoring, CRM sync, auto-reply |
| `workflows/whatsapp-lead-router-error-alerts.json` | Error workflow — sends a Slack-compatible alert when an execution fails |

```
Meta Cloud API webhook (GET verify / POST events)
        │
        ▼
┌───────────────────┐   GET  hub.challenge matches? ──► 200 + challenge value
│  WhatsApp Webhook │
│  (GET + POST)     │   POST event body? ──► 200 EVENTS_RECEIVED (immediately)
└───────────────────┘
        │
        ▼
 Parse Meta Events (Code)  — one item per inbound message; status callbacks skipped
        │
        ▼
 Opt-out keyword? ── yes ──► Flag Opt-Out in CRM ──► opt-out confirmation reply
        │ no
        ▼
 Score Lead Intent (Code)  — hot / warm + matched keywords (no external AI call)
        │
        ▼
 Create or Update CRM Lead (HTTP)  — posts a flat JSON lead to your CRM webhook
        │
        ▼
 Hot lead? ── yes ──► Send WhatsApp Reply (Hot)
        └──── no ────► Send WhatsApp Reply (Warm)
```

---

## What you need

- An **n8n instance** (self-hosted or cloud) with public HTTPS access for webhooks.
- A **Meta app** with the WhatsApp product added, a **WhatsApp Business Account (WABA)** and a phone number.
- A **permanent access token** (System User token recommended) with `whatsapp_business_messaging` and `whatsapp_business_management` permissions.
- A **CRM webhook URL** that accepts a JSON `POST` (HubSpot, Zoho, Pipedrive, Salesforce, Airtable, or a no-code webhook like Make/Zapier).
- Optional: a Slack-compatible webhook URL for error alerts.

## Setup

### 1. Import the workflows

In n8n: **Workflows → Add workflow → Import from File** and select `workflows/whatsapp-lead-router.json`. Repeat for `whatsapp-lead-router-error-alerts.json` if you want alerts.

### 2. Set environment variables

Copy `.env.example` for the full list. The workflow reads them with `$env.*`:

| Variable | Used by | Description |
| --- | --- | --- |
| `WHATSAPP_VERIFY_TOKEN` | Verify Token OK? | Any random string you choose; paste the same value into Meta's webhook config |
| `WHATSAPP_ACCESS_TOKEN` | Reply nodes | Permanent System User token for the WhatsApp Business Account |
| `CRM_WEBHOOK_URL` | CRM lead + opt-out nodes | Your CRM's inbound webhook endpoint |
| `CRM_API_TOKEN` | CRM lead + opt-out nodes | Bearer token for the CRM endpoint (use any placeholder if your endpoint needs no auth, or delete that header) |
| `ALERT_WEBHOOK_URL` | Error workflow | Slack/Google Chat/generic webhook for failure alerts |

> `$env` access must be allowed on your n8n instance. If you use n8n Cloud, create **Headers → Credential** entries or put the values directly in the HTTP Request nodes instead.

### 3. Configure the Meta webhook

1. In the Meta developer console: **WhatsApp → Configuration → Webhook → Edit**.
2. **Callback URL:** `https://<your-n8n-domain>/webhook/whatsapp-lead-router` (use the production URL; the test URL `/webhook-test/...` is only for the editor's "Listen for test event" mode).
3. **Verify token:** the exact value of `WHATSAPP_VERIFY_TOKEN`.
4. Click **Verify and save** — Meta sends `GET ?hub.mode=subscribe&hub.verify_token=...&hub.challenge=...`; the workflow answers with the challenge value (or `403` if the token does not match).
5. Under **Webhook fields**, subscribe to **`messages`**.

### 4. Point it at your CRM

Set `CRM_WEBHOOK_URL` to the endpoint that should receive leads. The workflow posts a flat JSON body so it maps trivially in any automation tool:

```json
{
  "event": "whatsapp.lead",
  "source": "whatsapp_cloud_api",
  "wa_message_id": "wamid.HBgL...",
  "phone": "15557654321",
  "name": "Alex Morgan",
  "message": "Hi, how much does a new website cost? Can we book a call?",
  "score": 100,
  "temperature": "hot",
  "matched_keywords": ["cost", "book", "call", "how much"],
  "interested_in": ["website"],
  "phone_number_id": "123456789012345",
  "received_at": "2026-01-02T10:15:00.000Z"
}
```

Opt-outs post a separate event (`"event": "whatsapp.opt_out"`, `"do_not_contact": true`) so your CRM can suppress the contact before any campaign touches it.

### 5. Activate and test

Activate the workflow, then send a WhatsApp message to your business number from a phone whose number is allowed to receive test messages (add it under **WhatsApp → API Setup → To** while in development mode). Check the n8n execution: you should see the parsed lead, the CRM response and the outgoing reply.

`examples/sample-webhook-message.json` and `examples/sample-webhook-status-callback.json` are real payload shapes you can paste into a **Webhook → Listen for test event** run (send them as the request body with `POST`).

## How qualification works

`Score Lead Intent` is a transparent keyword scorer — deterministic, no external API call, no per-message cost:

- **Hot keywords** — `price`, `pricing`, `cost`, `quote`, `budget`, `proposal`, `demo`, `book`, `call`, `consultation`, `hire`, `buy`, `timeline`, `how much`, `get started`, `start`
- **Service keywords** — `website`, `app`, `automation`, `whatsapp`, `crm`, `seo`, `ads`, `n8n`, `store`, `shop`, `integration`

`score = min(100, hot_hits × 20 + (service_hit ? 20 : 0) + (name_known ? 10 : 0))`, and `temperature` is `hot` at `score ≥ 40`, otherwise `warm`. Edit the two arrays in the Code node to match how your buyers phrase things. If you later swap in an LLM classifier, keep the deterministic scorer as a fallback for when the model is slow or unavailable.

Hot leads get a reply that asks for an email or call time; warm leads get an acknowledgement that promises a human reply. Both replies are plain session messages sent seconds after the lead wrote to you — inside the customer-service window (see below).

## Staying ban-safe on WhatsApp

WhatsApp bans numbers for policy violations and low quality ratings. This workflow is built around the official Cloud API, but the rules below are yours to keep:

1. **Official API only.** This uses the WhatsApp Business Platform (Cloud API) with your own WABA. Never point it at unofficial libraries or browser automations that log in as a person (Baileys, whatsapp-web.js, Puppeteer, scraped sessions) — those are the usual cause of permanent number bans.
2. **Respect the 24-hour customer-service window.** Free-form messages (like the two replies here) are allowed only within 24 hours of the user's last message. After that you must start with a pre-approved **template**. Handle Meta error `131047` ("re-engagement message") by switching to a template instead of retrying blindly.
3. **Opt-in first for business-initiated messages.** Only message people who asked to hear from you (form, website, ad click-to-WhatsApp, QR code) and keep a record of when and how consent was given.
4. **Honour opt-outs immediately.** This workflow detects `stop`, `unsubscribe`, `opt out`, `optout` and `cancel`, flags the contact in your CRM and sends one confirmation. Never message them again unless they opt back in.
5. **Use approved templates for anything proactive.** Templates are reviewed by Meta; marketing templates need particular care. Keep them relevant, truthful and free of misleading claims.
6. **Protect your quality rating.** Quality drops when recipients block or report you. Send useful, expected messages at a sane frequency; don't blast your whole list on every campaign. Low quality lowers your messaging limits.
7. **Reply fast, retry responsibly.** Meta retries webhooks when you do not answer `200` quickly — the workflow acknowledges first and processes afterwards. For outbound failures, respect `429`/rate-limit responses and back off instead of hammering the Graph API.
8. **Check Meta's current rules.** Rate limits, pricing (template messages are charged per message in most markets) and policy wording change; confirm the latest in your WhatsApp Manager and the Business Messaging Policy.

## Production hardening (recommended before go-live)

The starter is deliberately small. For production traffic:

- **Verify the webhook signature.** Meta signs POSTs with `X-Hub-Signature-256` (HMAC-SHA256 of the raw body using your Meta App Secret). Add a Code node right after the webhook to reject mismatched signatures.
- **De-duplicate retries.** Store `waMessageId` values (in Redis, Airtable, Postgres or n8n static data) and skip ids you have already processed.
- **Use credentials instead of `$env`** for the Graph API and CRM tokens, and give the System User token the minimum scopes it needs.
- **Queue and throttle outbound sends.** If you grow past a few messages per minute, put a queue (n8n queue mode) in front of the reply nodes.
- **Attach the error workflow.** Open the main workflow → **Settings → Error Workflow** → select `WhatsApp Lead Router — Error Alerts`.
- **Log conservatively.** Keep lead data to what your CRM needs; do not send message content to services that do not need it.

## Files

```
workflows/
  whatsapp-lead-router.json             ← import this into n8n
  whatsapp-lead-router-error-alerts.json ← optional failure alerts
examples/
  sample-webhook-message.json           ← inbound text message payload shape
  sample-webhook-status-callback.json   ← delivery-status callback (correctly ignored)
.env.example
LICENSE
```

## License

[MIT](./LICENSE)

---

Built and maintained by [THERUINS](https://theruins.in) — a software studio in Coimbatore, India, building websites, apps and business automation for clients worldwide.

- Business & WhatsApp automation: [theruins.in/business-automation](https://theruins.in/business-automation)
- WhatsApp Business automation: [theruins.in/whatsapp-business-automation](https://theruins.in/whatsapp-business-automation)
- n8n workflow automation: [theruins.in/n8n-workflow-automation-agency](https://theruins.in/n8n-workflow-automation-agency)
- Website cost calculator: [theruins.in/tools/website-cost-calculator](https://theruins.in/tools/website-cost-calculator)
