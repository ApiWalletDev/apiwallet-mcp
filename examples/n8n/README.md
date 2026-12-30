# n8n workflow templates

Importable n8n workflows that call APIWallet with one API key. Each JSON file is a complete workflow export.

| File | Title |
| --- | --- |
| [01-company-research-ai-agent-apiwallet-mcp.json](01-company-research-ai-agent-apiwallet-mcp.json) | Research a company with an AI agent and APIWallet MCP tools |
| [02-enrich-leads-google-sheets-apiwallet.json](02-enrich-leads-google-sheets-apiwallet.json) | Enrich leads from Google Sheets with verified emails using APIWallet |
| [03-seo-rank-tracker-google-sheets-apiwallet.json](03-seo-rank-tracker-google-sheets-apiwallet.json) | Track Google rankings in Google Sheets and send change alerts using APIWallet |

## Import

1. Download the JSON file, or copy its contents.
2. In n8n, open **Workflows** and choose **Import from File** or **Import from URL**. You can also paste the JSON onto the canvas.
3. Create the credentials below and select them on the nodes that still show a missing credential.
4. Replace placeholders such as `YOUR_GOOGLE_SHEET_ID` and `alerts@example.com`.
5. Run the workflow manually with a small sample before you activate a schedule.

These workflows were imported into n8n 2.50. Their Code nodes were checked against sample responses. Run each one with your own credentials before relying on it.

All three templates' APIWallet calls were live-tested on 30 Dec 2026.

## Shared APIWallet credential

Every APIWallet node expects an n8n **Header Auth** credential named `APIWallet API key`:

| Field | Value |
| --- | --- |
| Credential type | Header Auth |
| Credential name | `APIWallet API key` |
| Name | `Authorization` |
| Value | `Bearer oa_live_...` |

Include the word `Bearer` and a space before the key. Get the key at [apiwallet.dev](https://apiwallet.dev) under **Dashboard → API Keys & MCP**. Do not paste the key into node parameters.

A daily spend cap on that key is a useful guardrail for unattended runs.

---

## 1. Research a company with an AI agent and APIWallet MCP tools

**File:** `01-company-research-ai-agent-apiwallet-mcp.json`

Ask a chat agent about a company and get a sourced brief plus checked contact emails. The agent uses APIWallet's hosted MCP server for web search, scraping, email finding, and email verification.

### What it does

1. You type a company name or domain into the n8n chat, for example `Research stripe.com`.
2. The AI Agent uses a chat model and the **MCP Client Tool** node, connected to `https://apiwallet.dev/mcp` over Streamable HTTP.
3. The agent chooses tools: `brave_search` or `exa_search` to find the official site, `firecrawl_scrape` to read it as markdown, `hunter_email` to find public emails for the domain, and `reoon_verify` to check up to three of them.
4. Window memory keeps the conversation so you can ask follow-ups.
5. A Code node turns the JSON brief into markdown. If contacts were found, the workflow outputs one row per contact with its verification status.

The system message tells the agent to cite source URLs, never invent emails or facts, and keep tool use economical.

### Required credentials

- **Header Auth** credential `APIWallet API key` (`Authorization`: `Bearer oa_live_...`), selected in **APIWallet MCP tools**
- A chat model credential. The workflow uses an **OpenAI** Chat Model by default

### Setup

1. Create the APIWallet Header Auth credential and select it in **APIWallet MCP tools**.
2. Connect your model provider credential in **Chat model**.
3. Open the chat and ask for a company. Then try a follow-up such as `Which contact looks safest to email?`.

Needs an n8n version whose MCP Client Tool node supports HTTP Streamable transport and Header Auth.

---

## 2. Enrich leads from Google Sheets with verified emails using APIWallet

**File:** `02-enrich-leads-google-sheets-apiwallet.json`

Take company domains from Google Sheets, find the best public contact email for each with Hunter, verify it with Reoon, and write the results back to the same row, all through one APIWallet key.

### What it does

1. Reads the `Leads` tab.
2. Keeps rows that have a domain and an empty `enrichment_status`, cleans each domain, and applies a per-run limit. Rows without a domain are marked `missing_domain`.
3. Loops over the leads one at a time and calls Hunter domain search at `POST https://apiwallet.dev/v1/email/hunter`.
4. Picks the best contact: a named personal address with the highest confidence when there is one, otherwise the best generic address.
5. If an email was found, verifies it with Reoon at `POST https://apiwallet.dev/v1/email/reoon`. `safe_to_send` is true only when Reoon reports `safe`.
6. Writes the result back to the same sheet row and continues.
7. Returns a count of leads per status.

If an API call fails, the error is written to the row (for example `error_wallet_balance` for a 402) and the workflow continues with the next lead.

### Required credentials

- **Header Auth** credential `APIWallet API key` (`Authorization`: `Bearer oa_live_...`), selected in **Find emails for domain (APIWallet Hunter)** and **Verify email (APIWallet Reoon)**
- **Google Sheets OAuth2** on the three Google Sheets nodes

### Setup

1. Create the APIWallet Header Auth credential and select it in both APIWallet nodes.
2. Connect Google Sheets OAuth2 and replace `YOUR_GOOGLE_SHEET_ID` with your spreadsheet ID.
3. Create a tab named `Leads` with these headers: `company`, `domain`, `contact_name`, `contact_position`, `email`, `email_type`, `hunter_confidence`, `verification_status`, `verification_score`, `safe_to_send`, `enrichment_status`, `notes`, `enriched_at`.
4. Add two or three domains and click **Run lead enrichment**.

In **Lead enrichment settings** you can change `max_leads_per_run`, `emails_per_domain`, or `verification_mode` (`verify_power` or `verify_quick`). Clear a lead's `enrichment_status` cell to enrich it again.

---

## 3. Track Google rankings in Google Sheets and send change alerts using APIWallet

**File:** `03-seo-rank-tracker-google-sheets-apiwallet.json`

Check Google organic positions for a keyword list every day with DataForSEO through APIWallet, log the history in Google Sheets, and email a summary when rankings move.

### What it does

1. Starts manually or on a daily schedule (07:00 by default).
2. Reads the `Keywords` tab and keeps rows that have a keyword and a target domain.
3. Loops over the keywords and requests live Google organic results from DataForSEO at `POST https://apiwallet.dev/v1/seo/dataforseo`.
4. Finds the target domain in the organic results (subdomains count) and compares the position with `last_position`.
5. Updates the keyword row and appends the check to the `History` tab.
6. After the last keyword, emails one Gmail summary for keywords that moved by at least the alert threshold, entered or left the checked results, or failed.

The first run records a baseline and does not send change alerts. Position is the organic rank, so ads and other SERP features are not counted as positions.

### Required credentials

- **Header Auth** credential `APIWallet API key` (`Authorization`: `Bearer oa_live_...`), selected in **Get Google SERP (APIWallet DataForSEO)**
- **Google Sheets OAuth2** on the Google Sheets nodes
- **Gmail OAuth2** on **Send ranking change alert (Gmail)**

### Setup

1. Create the APIWallet Header Auth credential and select it in the DataForSEO node.
2. Connect Google Sheets OAuth2 and replace `YOUR_GOOGLE_SHEET_ID`.
3. Create a `Keywords` tab with headers `keyword`, `target_domain`, `location_code`, `language_code`, `device`, `last_position`, `previous_position`, `change`, `ranking_url`, `last_checked`, `status`. Leave location, language, and device empty to use the defaults (2826 = United Kingdom, `en`, desktop).
4. Create a `History` tab with headers `checked_at`, `keyword`, `target_domain`, `position`, `ranking_url`, `location_code`, `device`, `status`.
5. Connect Gmail and replace `alerts@example.com` with the address that should receive alerts.
6. Run it once manually to record the baseline, then activate the schedule.

In **Rank tracker settings** you can change `results_depth` (10 to 100), `alert_threshold`, `max_keywords_per_run`, or the default location. You can also set `location_code`, `language_code`, or `device` per keyword in the sheet.
