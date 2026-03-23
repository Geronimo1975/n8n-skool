# n8n_skool — Skool Community Template Library

> n8n workflow templates for the AI Space Skool community (skool.com/ai-space)

## Project Overview

This is a collection of **production-ready n8n workflow templates** organized by use case. Each template is a standalone folder containing exported workflow JSON(s) and a `check.md` with setup instructions, API key requirements, and reference notes.

**n8n Instance:** `https://n8n.get-hub.io`
**Community:** `skool.com/ai-space`

## Directory Structure

```
n8n_skool/
  .env                          # API keys (NEVER commit — see Security)
  <Template_Name>/
    <workflow>.json              # n8n exported workflow (one or more)
    check.md                     # Setup guide: API keys, links, prompts, notes
    prompt.md                    # (optional) AI prompt templates used in workflow
```

## Template Categories

| Category | Templates |
|----------|-----------|
| **AI Video** | Glass_ASMR, Lofi_AI_Videos, Text-To-Video with VEO3, Sub - VEO3 Image-to-Video, Video_automation, Clipping_Automation |
| **Voice Agents (VAPI)** | VAPI Car Dealer, VAPI Qualifier, Receptionist |
| **Lead Generation** | Lead Scraper - General, Lead _ Qualifying + Enrichment, Lead Caller - TEMPLATE |
| **Messaging** | WhatsApp-Nutrition, Whatsapp_template, Invoice Automation _ Telegram |
| **RAG / AI** | RAG Pine TEMPLATE (Pinecone + Google Drive) |
| **Email** | Email_management (AI classifier + auto-responder) |
| **Social Media** | Social_Auto_Publish_Template.json, UGC Machine |
| **Utility** | Meal Analysis, Recept |

## Conventions

### Workflow JSON Files
- Exported directly from n8n (File > Export)
- Contain node configurations, connections, credentials references, and sticky notes
- Credential IDs are instance-specific — users must re-map credentials after import
- Placeholder values use `<PLACEHOLDER_NAME>` format (e.g., `<KLAP_APP_API_KEY>`)

### check.md Files
Every template folder MUST have a `check.md` containing:
1. **Brief description** of what the workflow does
2. **Required API keys/services** with setup links
3. **Google Sheets links** (if template uses Sheets as data source)
4. **Key node configurations** — prompts, system messages, expressions
5. **Embedded code snippets** (cURL examples, Code node logic)

### Naming
- Folder names match the template/product name (spaces allowed)
- JSON files match the workflow name in n8n
- Use underscores for programmatic names, spaces for display names

## n8n Expression Syntax (Quick Reference)

```javascript
// Current node output
{{ $json.fieldName }}

// Reference another node's output
{{ $('NodeName').item.json.field }}

// All items from input
{{ $input.all() }}

// Workflow static data (persistent counters)
$getWorkflowStaticData('global')
```

## Common Integrations Across Templates

| Service | Used In | Auth Type |
|---------|---------|-----------|
| **OpenAI / GPT** | Email, RAG, WhatsApp, Meal Analysis | API Key |
| **Google Sheets** | Lead Scraper, VAPI Car Dealer, Clipping | OAuth2 |
| **Pinecone** | RAG Pine TEMPLATE | API Key |
| **VAPI** | Car Dealer, Qualifier, Receptionist | Webhook |
| **WhatsApp Business** | WhatsApp-Nutrition, Whatsapp_template | OAuth2 + System User Token |
| **Blotato** | Clipping_Automation, Social_Auto_Publish | API Key |
| **Klap.app** | Clipping_Automation | API Key |
| **JSON2Video** | Video workflows | API Key |
| **Telegram** | Invoice Automation | Bot Token |
| **Google Veo3** | VEO3 templates | API Key |

## ESSENTIAL: Workflow Testing & Credential Verification

**Every workflow MUST be tested and have its credentials verified against the n8n cloud instance before being considered complete.**

### Mandatory Pre-Completion Checklist

1. **Test n8n API connectivity** — Verify the instance is reachable:
   ```bash
   source .env && curl -s -o /dev/null -w "%{http_code}" \
     -H "X-N8N-API-KEY: $N8N_API_KEY" "$N8N_URL/api/v1/workflows"
   ```
   Must return `200`. If not, stop and debug connectivity.

2. **Verify workflow exists on instance** — After creating/importing, confirm via API:
   ```bash
   source .env && curl -s -H "X-N8N-API-KEY: $N8N_API_KEY" \
     "$N8N_URL/api/v1/workflows/<WORKFLOW_ID>" | python3 -c \
     "import sys,json; w=json.load(sys.stdin); print(f'{w[\"name\"]} — Active: {w[\"active\"]}')"
   ```

3. **Test credential availability** — List credentials on instance and check required ones exist:
   ```bash
   source .env && curl -s -H "X-N8N-API-KEY: $N8N_API_KEY" \
     "$N8N_URL/api/v1/credentials" | python3 -c \
     "import sys,json; creds=json.load(sys.stdin).get('data',[]); \
     [print(f'  {c[\"type\"]}: {c[\"name\"]}') for c in creds]"
   ```
   All credentials referenced in the workflow JSON must appear in this list.

4. **Test workflow execution** — Trigger a test run and verify no errors:
   ```bash
   source .env && curl -s -X POST \
     -H "X-N8N-API-KEY: $N8N_API_KEY" \
     "$N8N_URL/api/v1/workflows/<WORKFLOW_ID>/run" | python3 -c \
     "import sys,json; r=json.load(sys.stdin); print(f'Status: {r.get(\"status\",\"unknown\")}')"
   ```

5. **Check recent executions for errors** — After test run, inspect execution history:
   ```bash
   source .env && curl -s -H "X-N8N-API-KEY: $N8N_API_KEY" \
     "$N8N_URL/api/v1/executions?workflowId=<WORKFLOW_ID>&limit=5" | python3 -c \
     "import sys,json; execs=json.load(sys.stdin).get('data',[]); \
     [print(f'  {e[\"id\"]}: {e[\"status\"]} ({e.get(\"stoppedAt\",\"running\")})') for e in execs]"
   ```
   All executions must show `success`. Any `error` or `crashed` status means the workflow is NOT ready.

### n8n Cloud Connection Details

```
Instance:     https://n8n.get-hub.io
API Key:      N8N_API_KEY from .env
MCP Server:   https://n8n.get-hub.io/mcp-server/http (N8N_MCP_TOKEN from .env)
Webhook Base: https://n8n.get-hub.io/webhook/
```

### When This Rule Applies

- Creating a new workflow template
- Modifying an existing workflow
- Importing a workflow JSON into the instance
- Updating credentials or API keys
- Before marking any workflow-related task as complete

**A workflow that has not been tested against the live n8n instance is NOT done.**

---

## Security Rules

- **NEVER commit `.env`** — it contains live API keys
- **NEVER hardcode credentials** in workflow JSON — use n8n credential references
- Placeholder format: `<SERVICE_API_KEY>` for documentation examples
- Rotate any keys that may have been exposed
- `.env` is for local development/reference only — production keys live in n8n's credential store

## Working With Templates

### Adding a New Template
1. Create folder with descriptive name
2. Export workflow JSON from n8n (Settings > Export)
3. Create `check.md` with setup instructions
4. Replace any hardcoded credentials with `<PLACEHOLDER>` format
5. Add optional `prompt.md` if workflow uses complex AI prompts

### Modifying Existing Templates
- Edit workflow in n8n UI, then re-export JSON
- Update `check.md` if API requirements change
- Keep JSON files as single source of truth (don't manually edit JSON unless necessary)

### Testing Templates
- Import into n8n via File > Import
- Re-map credentials to your instance
- Replace placeholder values
- Test with sample data before enabling triggers

## Code Style (for Code Nodes)

- Use `const`/`let`, never `var`
- Always validate input: `item.json.field ?? 'default'`
- Return proper n8n format: `[{ json: { ... } }]`
- Use Luxon for dates: `DateTime.now().toISO()`
- Prefer `$input.all()` over deprecated `$items()`
