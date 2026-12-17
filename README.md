# Payout Copilot

**Pay suppliers by just saying "yes". Nothing moves until you approve.**

Payout Copilot is a chat agent for finance teams. Type a payout in plain language, or drop in PDF invoices. The agent drafts a priced receipt, you say **yes** and enter a PIN, and only then is the payout sent through the Airwallex Payouts API.

> **The model reads. Code decides. You approve.**

It runs on the Airwallex sandbox with test money. API calls are real, not mocked. It is not ready for production; see [Known limits](#known-limits).

![Draft receipt](docs/screenshots/03-draft-receipt.png)

## The problem

| Today | With Payout Copilot |
| --- | --- |
| **Log in to a portal.** Every payout starts at a desk, hunting for the supplier | Say who to pay, in plain language |
| **Re-key the details.** One slip pays the wrong amount | The invoice is read for you. Bank details come from a vetted directory |
| **Pay it twice.** Nobody notices the invoice went out yesterday | A repeat invoice for the same supplier is refused |

## What it does

- **Single or batch payouts.** "Pay Acme €4,000 for INV-1032 and Northwind $1,500 for INV-1044." One receipt per payout, a yes to each, then one PIN.
- **PDF invoices.** Drop in up to 6. It reads the supplier, total, currency and invoice number.
- **Live status.** Each transfer moves from PROCESSING to SENT to PAID on screen.
- **History.** Filter by date, supplier, status or reference.
- **Cancel.** "Cancel the last two" shows the exact transfers, then cancels them after a yes.
- **HTTP console.** A side panel shows every Claude and Airwallex call, with secrets redacted.

## How it works

### AI agent overview

![AI agent overview: the agent runs a ReAct loop with Claude, short-term memory and six read and draft tools. Only code sends payouts or cancels transfers](docs/architecture.svg)

### Payout flow

```mermaid
flowchart LR
    U[You: text or PDF] --> A[Agent loop]
    A <--> C[Claude Sonnet 5.5]
    A --> T[6 tools: read and draft only]
    T --> P[policy.py: fee, rail, limits, blocks]
    T --> X[Airwallex sandbox]
    P --> R[Receipt, held]
    R --> H{Yes + PIN}
    H -->|approved| S[transfers/create]
    S --> X
```

The agent calls tools in a loop, up to 6 rounds per message plus one per uploaded invoice. Claude sees the last 10 messages of the chat. State is kept in a local `state.json`.

### Claude can read or draft. Only code can pay.

| Claude may call | Only code, after a person approves |
| --- | --- |
| `get_balances`: live wallet | `transfers/create`: needs yes + PIN |
| `list_suppliers`: vetted directory | `transfers/{id}/cancel`: needs yes on the card |
| `list_transfers`: history, every match | Rail, fee and limits: `app/policy.py` |
| `get_transfer`: one transfer by id | Bank details: `app/suppliers.py` |
| `draft_payout`: priced receipt, held | |
| `draft_cancel`: matches only | |

None of the six tools can send, cancel or simulate a transfer.

## Controls

**Bad input is stopped**
- Unknown payee, wrong currency for the payee, missing invoice number, or more than the wallet holds
- A PDF field that can't be read is named, not guessed
- If one payout in a batch is blocked, none are held

**A person approves**
- Every payout needs a yes and a PIN
- Three wrong PINs lock the account, counted across drafts and restarts

**No double pay**
- Approval is tied to the exact receipt. If anything changes, it returns 409 and sends nothing
- An invoice already paid to that supplier is refused at draft and again at approval
- Each plan has one `request_id`, checked before sending, so a retry can't pay twice

**When something breaks, nothing new moves**
- Claude is down: simple shortcuts still answer balances, suppliers, history and cancels, with a notice
- A tool fails: the error goes back to the model
- Airwallex returns an error: the real code is shown
- A batch payout fails: it stops there, and the rest stay unsent. Payouts already sent are not reversed

## Quick start

You need Python 3.9+, an [Airwallex sandbox](https://sandbox.airwallex.com) Client ID and API key (Account → Developer → API keys), and an [Anthropic API key](https://console.anthropic.com).

```bash
git clone https://github.com/mreddiedu/payout-copilot.git
cd payout-copilot
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
cp .env.example .env                     # add your three keys
.venv/bin/python scripts/test_core.py    # offline, no keys needed
.venv/bin/python scripts/preflight.py    # live and read-only
.venv/bin/python -m uvicorn app.main:app --reload --port 8000
```

Open <http://127.0.0.1:8000>. On Windows, use `.venv\Scripts\python` in place of `.venv/bin/python`.

| Key | Required | What it is |
| --- | --- | --- |
| `AWX_CLIENT_ID`, `AWX_API_KEY` | yes | Airwallex sandbox credentials |
| `ANTHROPIC_API_KEY` | yes | Claude key |
| `AWX_BASE_URL` | no | Defaults to the sandbox. Leave it there |
| `ANTHROPIC_MODEL` | no | Defaults to `claude-sonnet-5-5` |
| `APPROVAL_PIN` | no | 4 digits. Default `1234`, so change it |
| `AUTO_APPROVE_LIMIT_USD` | no | Default `0`: every payout needs a person |
| `PREFLIGHT` | no | `0` skips the live check on start |

**Funding:** the sample suppliers are paid in EUR, USD and GBP. If USD is empty, `scripts/setup_sandbox.py` simulates a deposit, and does so every time it runs. Fund EUR and GBP in the sandbox web app.

Setting this up with a coding agent? Point it at [AGENTS.md](AGENTS.md).

## Try it

| Input | What should happen |
| --- | --- |
| `Pay Acme Logistics €4,000 for invoice INV-1032` | Priced with the SWIFT fee, held for approval |
| `Pay Acme €500 for INV-50 and Northwind $300 for INV-51` | Two receipts. Yes to each, then one PIN |
| Drop in 3 PDFs from [`samples/invoices/`](samples/invoices) | One receipt per invoice |
| `Pay Globex $5,000` | Blocked. Not in the supplier directory |
| `Pay Acme $4,000` | Blocked. Acme receives EUR, not USD |
| `Pay Acme €99,999,999 for INV-1` | Blocked if the wallet holds less than that |
| `Show me transactions from 10/07/2026` | Every transfer that day |
| `Cancel the latest transfer` | Shown first, cancelled after a yes |

Cancelled transfers can be paid again, because the money never went out. Sent or paid transfers can't be cancelled.

## Screenshots

From the live sandbox.

| Duplicate guard | History |
| --- | --- |
| ![Duplicate guard](docs/screenshots/02-duplicate-guard.png) | ![History](docs/screenshots/04-history.png) |

| Balances | HTTP console |
| --- | --- |
| ![Balances](docs/screenshots/01-balances.png) | ![HTTP console](docs/screenshots/05-http-console.png) |

## Airwallex APIs

Base URL `https://api.sandbox.airwallex.com/api/v1`. See the [API docs](https://www.airwallex.com/docs/api).

| Endpoint | Used for |
| --- | --- |
| `POST /authentication/login` | Bearer token, cached and refreshed a minute before it expires |
| `GET /balances/current` | Wallet card and affordability check |
| `POST /beneficiaries/validate`, `/create` | Check bank details, then create the payee on first payout |
| `GET /transfers` | History, repeat-invoice check, `request_id` lookup |
| `GET /transfers/{id}` | Status of one transfer |
| `POST /transfers/create` | The only call that moves money |
| `POST /transfers/{id}/cancel` | Cancel an open transfer |
| `GET /global_accounts`, `POST /global_accounts/create` | Setup script only |
| `POST /simulation/...` | Sandbox only. Deposits test funds and moves transfers to SENT, then PAID |

Test suppliers cover three routes: Germany (EUR, SWIFT), the US (USD, local) and the UK (GBP, local).

## Design choices

| Choice | Why | Cost |
| --- | --- | --- |
| Claude Sonnet instead of Haiku | Keeps context better across follow-ups | Slower, and costs more per token |
| Model with tools instead of keyword rules | Any phrasing works, with no new rule per sentence | 2 to 3 model calls per message |
| PDF fields read by rules, not the model | Predictable and testable. Bank details never come from a PDF | Scanned invoices need OCR, which it doesn't have |
| Polling and a JSON file instead of webhooks and a database | No public URL or database to set up | Extra API calls, and one user only |

**What was hard:** the first version was purely rule-based, and every odd phrase ("Hello?", "pay all of them") needed another hand-written rule. Giving the model tools, with tests around them, replaced most of those rules.

## Known limits

- **No user accounts.** One PIN is shared, and anyone who can open the page can clear a PIN lock by triple-clicking the title.
- **Single user, local state.** There is no database or full audit trail.
- **Text PDFs only.** Scanned invoices can't be read.
- **Approval can still be wrong.** If the supplier directory is wrong, or someone approves a bad invoice, the payout goes out.

## What's next

### Enhanced AI agent overview

![Enhanced AI agent overview. Planned additions in green: evals, SSO with maker-checker roles, long-term memory, a mix of models, webhooks, and docs, file and live FX tools](docs/architecture-next.svg)

- **Identity:** SSO and maker-checker roles, so one person drafts and another approves
- **Webhooks:** paid and failed events instead of polling
- **Evals:** reviewed chats replayed as regression tests
- **Long-term memory:** an audit trail and transfer history
- **Invoice intake:** pick up invoices from email or a phone photo
- **More tools:** docs, file I/O and live FX
- **Model mix:** smaller models for simple steps, to save tokens

### Close the loop on quality

![Quality loop: develop, release, quality assurance, testing. Today, develop is done, release is partial and QA is manual](docs/quality-loop.svg)

The next step is to review real chats and replay them as regression tests. The loop is based on Sierra's [The Agent Development Life Cycle](https://sierra.ai/blog/agent-development-life-cycle).

## Project layout

| File | Role |
| --- | --- |
| `app/main.py` | Routes, PIN check, approval, startup checks |
| `app/agent.py` | Model loop and system prompt |
| `app/tools.py` | The six tools |
| `app/policy.py` | Every decision about moving money |
| `app/airwallex.py` | Sandbox client, token cache, typed errors |
| `app/suppliers.py` | Vetted supplier directory |
| `app/invoice_reader.py` | PDF text to supplier, amount, currency, invoice number |
| `app/invoices.py` | Repeat-invoice check |
| `app/cancel.py` | Matches a cancel request to real transfers |
| `app/sandbox_progress.py` | Sandbox status timer |
| `app/httplog.py` | Redacted request log |
| `app/static/index.html` | Chat page |
| `scripts/` | Offline tests, live preflight, sandbox setup |

## Tests

```bash
.venv/bin/python scripts/test_core.py
```

43 offline checks cover the guardrails, PIN lock, double-pay protection, cancels, tools and invoice reading. The server runs them on every start and won't launch if one fails.

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| `Server not started` | Run `scripts/test_core.py` to see which check failed |
| `preflight FAILED` | The terminal names the check. Usually a wrong key or an empty currency |
| `proxy_blocked` or `ProxyError: 403` | Your shell added a proxy. Start the server from your own terminal |
| `insufficient funds` | That currency is empty in the sandbox. See Funding above |
| Account locked after 3 PINs | Triple-click the "Payout Copilot" title |
