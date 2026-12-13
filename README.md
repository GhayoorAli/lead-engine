# Sales Lead Engine

An automated B2B outbound pipeline built in **n8n**. A target customer profile goes in. Out come found and researched
leads, personal German email sequences written by AI, sorted replies, booked meetings, CRM deals and a live client
dashboard.

One person launches a whole campaign in **three clicks**. After that everything runs on its own. A person is asked
again only when the AI is not sure about a reply.

Built as a demo project for a job interview (Working Student IT Automation & Software Development).
**Test mode is on by default:** no email can reach a real company. Every prospect email goes to a test inbox and
carries the header `X-Sales-Lead-Engine-Test: true`.

| | |
|---|---|
| n8n workflows | **23** (one per module) |
| n8n nodes | **503** (198 HTTP Request with retry, 177 Code, 41 Execute Workflow, 33 IF/Switch) |
| Tested JS modules | **32** in `code/`, all logic of the Code nodes |
| AI prompts | **10** Markdown files in `prompts/` |
| Automated tests | **477** Jest + **14** pytest, plus workflow, integration and end-to-end levels |
| Airtable tables | **9** |

**New here? Start with the [Handover Guide](docs/HANDOVER.md)**: installation, daily use, testing and troubleshooting.

**Everything is operated from the Control Center:** http://localhost:5678/webhook/app
(login `CONTROL_USER` / `CONTROL_PASSWORD` from `.env`).

![Architecture](docs/architecture.svg)

---

## Contents

1. [Tech stack](#tech-stack)
2. [Features](#features)
3. [Three clicks to launch](#three-clicks-to-launch)
4. [How a lead moves through the system](#how-a-lead-moves-through-the-system)
5. [Modules (n8n workflows)](#modules-n8n-workflows)
6. [Data model (Airtable)](#data-model-airtable)
7. [Scoring](#scoring)
8. [AI usage](#ai-usage)
9. [Safety (test mode)](#safety-test-mode)
10. [Error handling](#error-handling)
11. [Data protection (GDPR)](#data-protection-gdpr)
12. [Setup](#setup)
13. [Running it](#running-it)
14. [Configuration](#configuration)
15. [Tests](#tests)
16. [Repository](#repository)
17. [Troubleshooting](#troubleshooting)
18. [Further documentation](#further-documentation)

---

## Tech stack

### Core

| Layer | Technology | Used for |
|---|---|---|
| Automation | **n8n 1.x** (`n8nio/n8n:1.123.5`), self-hosted | All 23 workflows: triggers, HTTP calls, Code nodes, sub-workflows |
| Database for n8n | **PostgreSQL 16** (`postgres:16-alpine`) | n8n's own data: workflows, credentials, executions |
| Containers | **Docker** + **Docker Compose** | Runs n8n, Postgres and the tunnel with one command |
| Public address | **ngrok** (free static domain) | Lets Slack button clicks reach the local n8n; every other path is blocked (`ngrok/policy.yml`) |
| Logic | **JavaScript** (Node.js) + **Jest 29** | Every Code node is a tested module in `code/` before it is embedded in a workflow |
| Setup scripts | **Python 3.11** with `requests`, `python-dotenv`, `pytest` | Create the Airtable base, seed data, deploy workflows, run tests |
| CI | **GitHub Actions** | Unit tests and a secret scan on every push |
| Timezone | `Europe/Berlin` everywhere | Send windows, reminders, reports |

### External services

| Service | API | Used for |
|---|---|---|
| **Airtable** | REST API (personal access token) | Single source of truth: clients, campaigns, leads, emails, replies, meetings, tasks, logs, Blocklist |
| **Google Places API (New)** | Text Search | Finding companies by industry and city/district |
| **OpenAI** (`gpt-4o-mini`) or **Anthropic** | Chat completions, JSON output | Company summaries, email sequences, quality check, reply sorting, meeting briefs, weekly report |
| **Gmail** | OAuth2 (n8n credential) | Sending emails in one thread, reading replies, bounce check |
| **Slack** | Bot token, Block Kit, interactivity, incoming webhook | "Campaign ready", approvals, alerts, meeting briefs, weekly report |
| **Calendly** | API v2 + webhooks (polling on the free plan) | Booking link with tracking, booked/cancelled meetings |
| **HubSpot** | CRM API (private app token) | Contacts, companies and deals for interested leads |
| Public websites | HTTP Request | Impressum, team/contact and jobs pages of each company (public pages only, never behind a login) |
| DNS | MX lookup | Checks that an email domain can receive mail |

---

## Features

### Campaigns
- **Campaign form** (click 1): name, client, industry (search term), city, company size, target role, max leads.
- **Two kinds of campaigns**, chosen by the form's Client field:
  - **Own outreach** (empty field = default client "Sales Lead Engine"): writes to companies it wants as clients.
  - **Client campaigns**: writes **in the client's name** to the client's customers, e.g. Real Service (cleaning) →
    property managers, hotels, practices. Sender, offer, signature, legal footer, booking link and qualifying
    questions all come from the client record in Airtable.
- **Campaign fit check**: warns when the industry is the client's own (it would write to competitors) or the city is
  outside the client's service area.
- **Live status page** after the form: progress of sourcing, research and writing.

### Lead sourcing and research
- **Google Places search** per city and per district (a city is split into districts, because one search returns at
  most 60 results). Google is paged only as far as "Max leads" needs (+20 % buffer, 20 per request).
- **Duplicate protection**: one lead per website domain, and one sequence per person (same email, or same
  name + address/phone).
- **Website research**: Impressum, team/contact and jobs pages → managing director or the right decision-maker for the
  target role, every published email, register number, and a **trigger** (e.g. a job ad) that fits the offer.
- AI fallback for unusual Impressum layouts.
- **MX check** of the email domain, then a **lead score** (see [Scoring](#scoring)).

### AI emails
- **4-email German sequence** per lead (day 0, 3, 7, 14), formal "Sie", in the sender's name.
- Every email uses **real facts from the company's own website**; nothing may be invented.
- **Rules enforced in code**: first email under 90 words, follow-ups at most 50 words, subject at most 5 words, one
  question, no filler phrases, salutation with Herr/Frau + name, signature and legal footer.
- **Evidence-based quality check**: the AI answers concrete questions with quotes, and code calculates the score
  (80+ needed, one rewrite with exact fix hints).
- **A/B subject test**: subject A or B is assigned alternately.

### Launch and sending
- **"Campaign ready"** message in Slack (click 2): lead count, average score, 3 sample sequences, link to all leads.
- **"Approve and launch"** (click 3) runs **5 pre-launch checks**: enough approved leads, all sequences passed the
  quality check, nobody on the Blocklist, no overlap with another live campaign, Gmail works.
- **Sending** Mon–Fri 08:00–17:00 with daily limits and random gaps; follow-ups in the same email thread; first emails
  before follow-ups; a daily **bounce check**. In test mode, days become minutes.

### Replies and meetings
- **Reply sorting** (rules + AI): Interested, Question, Later, Not interested, Referral, Unsubscribe, Out of office,
  Bounce; anything the AI is unsure about is marked **Unclear** and goes to a person.
- **Interested** (≥ 85 % sure) → automatic answer with the booking link and the client's qualifying questions.
- **Question** → drafted answer, approved with one click in Slack.
- **Referral** → intro email to the named colleague.
- **STOP / unsubscribe** → Blocklist, permanently.
- **Later** → follow-up task at the right date.
- **Calendly booking** → status "Meeting booked", **AI meeting brief** in Slack, deal in HubSpot.
- **Reminders** 24 h before the meeting; after the meeting Slack asks "Held or no-show?".
- A later "no" closes the HubSpot deal as lost.

### Inbound, CRM and Slack
- **Inbound leads** (website quiz / Meta ads) → AI rating hot/warm/cold, a 3-line call brief in Slack, a call task.
- **HubSpot sync**: contact, company and deal, idempotent and safe under concurrent runs.
- **Slack buttons** for launch and approvals, verified with Slack's request signature.

### Control Center, dashboard and reports
- **Control Center** (password-protected, local only): clients, campaigns (create, launch, pause, stop, rewrite all
  emails), leads with scores and reasons, replies, meetings, system status.
- **Live dashboard** per client: guarantee progress (20 positive replies, 4–5 meetings per month) with pace, funnel,
  cost per lead and per meeting, A/B subject results.
- **Hourly metrics** and a **weekly report** in Slack every Monday at 08:00 (5 lines written by AI from real numbers).

### Safety, errors and GDPR
- Test mode, allowlist guard and Blocklist before every send (see [Safety](#safety-test-mode)).
- Central error workflow with Slack alerts and logs (see [Error handling](#error-handling)).
- GDPR: source stored for every lead, deletion workflow (see [Data protection](#data-protection-gdpr)).

---

## Three clicks to launch

| | What happens |
|---|---|
| **Click 1** | Fill in the campaign form (Control Center → **+ Neue Kampagne**, or `http://localhost:5678/form/campaign-setup`) → lands on a **live status page** |
| auto (≈ 1–4 min) | Google Places → website research → decision-maker, email, trigger → MX check → lead score → AI summary → 4-email sequence → code checks + AI quality check (80+, one rewrite) |
| **Click 2** | Open the **"Campaign ready"** message in Slack: lead count, average score, 3 sample sequences, link to the full list |
| **Click 3** | **"Approve and launch"** → 5 pre-launch checks → Live → emails go out on day 0 / 3 / 7 / 14 (minutes in test mode) |
| auto | Reply sorting and answers, bookings, meeting briefs, reminders, HubSpot deals, dashboard, weekly report |

Nobody ticks single emails. A person is only asked when the AI is unsure about a reply.

---

## How a lead moves through the system

Each workflow only picks up leads in "its" status, so modules never depend on each other's internals. They talk
through Airtable, webhooks and schedules.

```
New → Enriched (or Rejected) → Approved (or Needs review) → Contacted
    → Replied → Interested / Later / Not interested / Unsubscribed / Bounced
    → Meeting booked → Meeting held / No-show
```

Campaign status: `Draft → Sourcing → Ready → Launch → Live → Completed`, plus `Paused` (a failed launch check goes back
to `Ready`).

---

## Modules (n8n workflows)

| File | Module | Trigger |
|---|---|---|
| `00_error_handler` | Error workflow of every workflow → Logs + Slack alert | Error Trigger |
| `01_campaign_setup` · `01b_campaign_status` | Campaign form (click 1) · live status page after submit | Form Trigger · Webhook (GET) |
| `02_lead_sourcing` | Google Places (New) Text Search → Leads | Webhook from 01 |
| `03_enrichment` | Impressum + team/contact + jobs pages → decision-maker, email, trigger, register → MX → score | Schedule 5 min + kick from 02 |
| `04_ai_emails` | 4-step sequence, AI quality check, "Campaign ready" (click 2) | Schedule 5 min + kick from 03 |
| `05_campaign_launch` | 5 pre-launch checks → Live | Slack button (11) / status `Launch` |
| `06_sending` | Sending + follow-ups, daily bounce check | Mon–Fri 08–17 every 15 min (test mode: every minute) |
| `07_replies` · `07a_gmail_inbox` | Reply sorting and branches · Gmail inbox poller | Gmail Trigger → webhook |
| `07b_calendly` · `07c_reminders` · `07d_calendly_poll` | Bookings · reminders and "held or no-show?" · polling for the free Calendly plan | Calendly webhook · hourly · every 3 min |
| `08_reporting` · `08b_dashboard` | Metrics (hourly), weekly report Monday 08:00 · live dashboard (`/webhook/dashboard`) | Schedule · Webhook (GET) |
| `09_inbound_leads` | Quiz / Meta lead → AI rating, call task, Slack brief, confirmation | Webhook / form |
| `10_crm_sync` | HubSpot contact, company, deal (idempotent) | Status change (kick) + 15 min |
| `11_slack_actions` | All Slack buttons, signature-verified | Slack interactivity |
| `12_delete_lead` | GDPR deletion, keeps only the Blocklist entry | Webhook |
| `13_send_email` | **The only place that sends email**: Blocklist + safety guard right before the send node | Sub-workflow |
| `14_ai_call` | Every AI call: prompt from `prompts/`, JSON only, validated, 1 retry | Sub-workflow |
| `15_slack_notify` | Post / update Slack messages, fails loudly on `ok:false` | Sub-workflow |
| `16_control_center` | **Control Center** web app | GET `/webhook/app`, POST `/webhook/app-action` |

---

## Data model (Airtable)

| Table | Holds |
|---|---|
| **Clients** | Each client: offer, sender name/title/phone, legal footer, booking link, qualifying questions, target segments, service area, monthly targets; one is the default |
| **Campaigns** | Form input, status, launch checks, counters, costs |
| **Leads** | Company, website, contact person, email, score + breakdown, status, reason, source and `sourced_at` |
| **Emails** | The 4 steps per lead, subjects A/B, quality score, send status, thread IDs |
| **Replies** | Incoming replies, AI category and confidence, drafted answers |
| **Meetings** | Calendly bookings, brief, held / no-show |
| **Tasks** | Call inbound lead, call no-show, follow up later, follow up referral |
| **Logs** | Errors and events with workflow, node and execution link |
| **Blocklist** | Emails and domains that must never be contacted again |

The base is created by `setup/create_airtable_base.py` from `setup/schema.py` (safe to run twice).

---

## Scoring

### Lead score (0–100, `code/score.js`)

| Signal | Points |
|---|---|
| Managing director / decision-maker name found | 30 |
| Personal email (not info@, kontakt@ …) | 20 |
| Email domain has an MX record | 15 |
| Google rating ≥ 4.0 | 10 |
| 20+ Google reviews | 10 |
| Hiring signal (job ad) | 15 |

A lead becomes **Enriched** with a score of 50+ and an email; otherwise it is **Rejected** with a reason
(no email, no MX record, score too low, duplicate).

### Email quality score (0–100, `code/validators.js`)

The AI answers concrete questions with quotes from the emails. **Code** then calculates the score, because the AI's own
score for the same emails varied between 70 and 85.

| Check | Points |
|---|---|
| Opening sentence names a detail that fits only this company (verified against the website text) | 35 |
| No invented claims (any invented claim = 0) | 35 |
| Company detail in each of the 4 emails (5 each) | 20 |
| No filler phrases | 10 |

80+ → **Approved**. Below 80 → one rewrite with exact fix hints; still below → **Needs review**.

---

## AI usage

- Provider and model are set in `.env` (`AI_PROVIDER=openai|anthropic`, `AI_MODEL`, default `gpt-4o-mini`).
- Every call goes through one workflow (`14_ai_call`): prompt from `prompts/*.md`, **JSON output only**, parsed and
  validated in code, **retried once** on invalid output; then the item goes to "Needs review".
- Prompts: `company_summary`, `impressum_fallback`, `email_sequence`, `quality_check`, `reply_classifier`,
  `interested_reply`, `referral_intro`, `meeting_brief`, `inbound_lead_brief`, `weekly_report`.
- Prompts never ask the AI to invent facts; only text from the company's own pages is used.
- Cost: roughly one cent of AI for a 10-company campaign (tracked per campaign on the dashboard).

---

## Safety (test mode)

- `DEMO_MODE=true`: every prospect email goes to `TEST_PROSPECT_EMAIL`; internal messages (Campaign ready, weekly
  report) go only to `SENDER_EMAIL`. Test emails carry the header `X-Sales-Lead-Engine-Test: true`. Follow-up days
  become minutes.
- A **guard** right before the only send node stops the run if any recipient (to, cc, bcc) is not on
  `TEST_RECIPIENT_ALLOWLIST`; an empty allowlist blocks everything. A test proves that a real company address is blocked.
- Real sending would need `DEMO_MODE=false` **and** `ALLOW_REAL_SENDING=true`.
- **Blocklist** checked before every send; STOP / unsubscribe is permanent.
- "Max leads" in the form decides how many companies a campaign gets; `TEST_LEAD_LIMIT=10` is the default for an
  empty field.
- Only public pages are read, never pages behind a login.
- No keys in any file except `.env` (gitignored); exported workflows contain no credentials; a secret scan runs in CI.

---

## Error handling

- **Retry on every external call**: 3 tries, 5 seconds apart (all 198 HTTP Request nodes).
- **One error workflow** (`00_error_handler`) is set on every workflow: it writes the error to the **Logs** table and
  sends a Slack alert with the workflow, the node, the message and a link to the execution.
- **Independent alert path**: if the Slack bot token fails, alerts still go out through the Slack incoming webhook.
- **One bad lead never stops a run**: leads are processed in batches, and a failing lead gets a status and a reason.
- **Invalid AI output** is retried once, then marked "Needs review" for a person.
- **Schedules as safety net**: workflows hand over by webhook, and scheduled runs pick up anything that was missed.
- **Idempotent writes**: replies, bookings and CRM syncs use keys, so running the same event twice never duplicates data.

---

## Data protection (GDPR)

- Only public business data is used; `source` and `sourced_at` are stored for every lead (Art. 14 GDPR).
- Every email ends with a legal footer and an opt-out ("Reply STOP").
- STOP → Blocklist, checked before every send and in every future campaign (Art. 21).
- `12_delete_lead` deletes a person everywhere (lead, emails, replies, meetings, tasks, logs) and keeps only the
  Blocklist entry (Art. 17).
- Cold email advertising needs consent in Germany (§ 7 UWG), so the demo sends only to the builder's own test inboxes.

Details, processors and the go-live checklist: [`docs/datenschutz.md`](docs/datenschutz.md).

---

## Setup

Full step-by-step guide with every account: [`docs/HANDOVER.md`](docs/HANDOVER.md), section 3.

**Software:** Docker Desktop, Node.js (for the tests), Python 3.11 (e.g. with `uv`).

1. Copy the config and fill it in:
   ```bash
   cp .env.example .env
   ```
2. Start n8n, Postgres and the tunnel. With `COMPOSE_PROFILES=tunnel`, `NGROK_AUTHTOKEN` and `NGROK_DOMAIN` in `.env`,
   the same command starts the ngrok tunnel on your fixed domain:
   ```bash
   docker compose up -d
   ```
   n8n runs on http://localhost:5678. Create an owner account and an API key (`N8N_API_KEY`).
3. Python environment:
   ```bash
   uv venv --python 3.11 .venv && uv pip install --python .venv requests python-dotenv pytest
   ```
4. Create the Airtable base (9 tables) and the two example clients:
   ```bash
   .venv/bin/python setup/create_airtable_base.py
   .venv/bin/python setup/seed_test_data.py --no-replies
   ```
5. Build and deploy all workflows (imports or updates them through the n8n API and activates them):
   ```bash
   npm install && npm run build:workflows
   .venv/bin/python setup/deploy_workflows.py
   ```
6. In n8n, connect the **Gmail OAuth credential** (Credentials → Gmail → Sign in with Google) and put its ID in
   `GMAIL_CREDENTIAL_ID`.

---

## Running it

**Start** (e.g. after turning the laptop on): open Docker Desktop, then

```bash
docker compose up -d
```

**Open the Control Center:** http://localhost:5678/webhook/app

**Run a campaign:** Control Center → **+ Neue Kampagne** (click 1) → open "Campaign ready" in Slack #leads (click 2)
→ **Approve and launch** (click 3).

**Other pages:**

| Page | URL |
|---|---|
| Control Center | http://localhost:5678/webhook/app |
| Live dashboard | http://localhost:5678/webhook/dashboard |
| Campaign form | http://localhost:5678/form/campaign-setup |
| Inbound quiz | http://localhost:5678/form/inbound-quiz |
| n8n editor | http://localhost:5678 |

**Stop** (keeps all data):

```bash
docker compose stop
```

Never use `docker compose down -v`: `-v` deletes the database volumes.

---

## Configuration

All settings live in `.env` (template: `.env.example`). Never commit `.env`.

| Group | Variables |
|---|---|
| General | `TZ`, `WEBHOOK_URL`, `N8N_API_KEY`, `N8N_INTERNAL_URL` |
| Tunnel | `COMPOSE_PROFILES`, `NGROK_AUTHTOKEN`, `NGROK_DOMAIN` |
| Control Center | `CONTROL_USER`, `CONTROL_PASSWORD` |
| Test mode | `DEMO_MODE`, `ALLOW_REAL_SENDING`, `TEST_RECIPIENT_ALLOWLIST`, `TEST_PROSPECT_EMAIL`, `TEST_LEAD_LIMIT`, `AUTO_REPLY_MIN_CONFIDENCE`, `MOCK_EXTERNAL` |
| Airtable | `AIRTABLE_PAT`, `AIRTABLE_BASE_ID`, `AIRTABLE_INTERFACE_URL` |
| Google | `GOOGLE_MAPS_API_KEY` |
| AI | `AI_PROVIDER`, `AI_MODEL`, `OPENAI_API_KEY`, `ANTHROPIC_API_KEY` |
| Email | `SENDER_EMAIL`, `GMAIL_CREDENTIAL_ID` |
| Slack | `SLACK_BOT_TOKEN`, `SLACK_SIGNING_SECRET`, `SLACK_WEBHOOK_URL`, `SLACK_CHANNEL` |
| Calendly | `CALENDLY_LINK`, `CALENDLY_TOKEN`, `CALENDLY_WEBHOOK_SIGNING_KEY` |
| HubSpot | `HUBSPOT_TOKEN` |
| Optional | `APIFY_TOKEN` (Indeed hiring signal, not built) |

Client-specific settings (sender, offer, footer, booking link, targets) are edited in the Control Center → Clients,
with no code change or deployment.

---

## Tests

| Level | What | Command | Needs |
|---|---|---|---|
| 1 Unit | Every function in `code/` (Jest, 80 %+ coverage) and the Python scripts (pytest) | `npm test` · `.venv/bin/python -m pytest tests/python` | nothing / mock server |
| 2 Workflow | Each workflow on a real n8n with mocked APIs (fixtures in `tests/fixtures/`) | `python tests/workflows/run_module.py all` | test stack |
| 3 Integration | Modules together, failure cases, safety tests | `python tests/integration/run_integration.py all` | test stack |
| 4 End-to-end | The full 3-click flow, twice in a row | `python tests/e2e/run_e2e.py` · `--live` for real services | test stack · all keys |
| Safety | A real company address is blocked by the guard | part of every run | — |

Other checks:

```bash
npm run lint:workflows     # workflow structure: retries, error workflow, guard before send
npm run scan:secrets       # no keys in any file
```

Test stack (a second n8n on port 5679, every external API mocked):

```bash
python tests/mock_server/server.py &
docker compose -p sales-lead-engine-test -f docker-compose.yml -f docker-compose.test.yml up -d
python tests/n8n_bootstrap.py && python setup/deploy_workflows.py --test-stack
```

Results: [`docs/test_report.md`](docs/test_report.md) (`npm run report` regenerates it).
GitHub Actions (`.github/workflows/tests.yml`) runs the unit tests and the secret scan on every push.

---

## Repository

```
code/        logic of every Code node (plain JS) + Jest tests
prompts/     AI prompts (Markdown), one per task
workflows/   importable n8n 1.x JSON – GENERATED, do not edit by hand
scripts/     workflow builder (scripts/workflows/*.js), lint, secret scan, test report
setup/       Python setup: Airtable schema and base, seed data, n8n deploy
tests/       fixtures, mock server, workflow / integration / e2e tests, live AI quality eval
ngrok/       tunnel policy (only Slack's button clicks get through)
docs/        handover guide, architecture, demo script, decisions, blockers, progress, test report, data protection
```

`workflows/*.json` is generated by `npm run build:workflows` from `scripts/workflows/*.js`, which embeds the tested
modules from `code/` and the prompts from `prompts/`. A test fails if the JSON is out of date.

**To change something:**

| Change | Where | Then |
|---|---|---|
| Client data (sender, offer, footer, targets) | Control Center → Clients | nothing |
| Logic of a Code node | `code/<module>.js` + its test | `npm test`, build, deploy |
| An AI prompt | `prompts/<name>.md` | build, deploy |
| A workflow's nodes or wiring | `scripts/workflows/<group>.js` | build, deploy |

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Nothing loads on localhost:5678 | Start Docker Desktop, then `docker compose up -d` |
| Emails are not sent / launch blocked at "Gmail credential works" | The Gmail login expired: n8n → Credentials → Gmail → **Sign in with Google** again. To stop it expiring every 7 days, publish the Google OAuth app ("In production") |
| Slack buttons do nothing | The tunnel is down: `docker compose up -d --force-recreate`; keep the laptop awake during a demo |
| "Start blocked: At least 5 Approved leads" | The campaign already ran (its leads are Contacted) or none passed the quality check; start a new campaign or approve leads under "For testing" |
| Control Center is slow | It reads every table on each page; delete old test campaigns in Airtable to speed it up |
| A Slack alert names a workflow and node | Open the execution link in the alert; the error is also in the Logs table |

More cases: [`docs/HANDOVER.md`](docs/HANDOVER.md), section 12.

---

## Further documentation

| Document | Content |
|---|---|
| [`docs/HANDOVER.md`](docs/HANDOVER.md) | Installation, daily use, testing, troubleshooting |
| [`PLAN.md`](PLAN.md) | Full specification and build order |
| [`docs/decisions.md`](docs/decisions.md) | Every design decision and why |
| [`docs/datenschutz.md`](docs/datenschutz.md) | Data protection and go-live checklist |
| [`docs/demo_script.md`](docs/demo_script.md) | Demo script for the presentation |
| [`docs/manual_test_guide.md`](docs/manual_test_guide.md) | Manual test steps |
| [`docs/test_report.md`](docs/test_report.md) | Latest test results |
| [`docs/blockers.md`](docs/blockers.md) | Steps only the owner can do (logins, keys) |
| [`docs/architecture.svg`](docs/architecture.svg) | Architecture diagram |
