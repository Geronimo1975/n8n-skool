---
name: sanitize-workflow
description: Clean an n8n workflow JSON for safe sharing — removes credential IDs, replaces hardcoded secrets with placeholders, strips instance-specific data, and normalizes webhook IDs.
user_invocable: true
---

# Sanitize Workflow for Sharing

Clean an n8n workflow JSON so it can be safely shared in the Skool community without leaking credentials or instance-specific data.

## What Gets Cleaned

| Field | Action |
|-------|--------|
| `credentials.*.id` | Replace with `"YOUR_CREDENTIAL_ID"` |
| `credentials.*.name` | Keep name, remove ID |
| Hardcoded API keys in parameters | Replace with `<SERVICE_API_KEY>` |
| Hardcoded tokens (Bearer, Authorization) | Replace with `<YOUR_TOKEN>` |
| Webhook IDs | Replace with generic UUID |
| Google Sheets URLs with real doc IDs | Replace doc ID with `YOUR_SPREADSHEET_ID` |
| Email addresses | Replace with `your@email.com` |
| Instance-specific URLs | Replace domain with `your-n8n-instance.com` |

## Steps

1. **Read the workflow JSON** provided by the user
2. **Deep scan** all node parameters for sensitive patterns:
   - API key patterns: `sk-`, `key_`, `token_`, `Bearer `, `ghp_`, `eyJ`
   - URLs with credentials in query params
   - Google Sheets/Drive document IDs
   - Hardcoded email addresses
   - n8n instance-specific webhook URLs
3. **Replace** each sensitive value with appropriate placeholder
4. **Preserve** workflow logic, node connections, and positions
5. **Write** the sanitized JSON to the same location (or new file if user prefers)
6. **Report** what was sanitized:

```
## Sanitization Report

### Credentials Cleaned: X
- Node "Get Cars" — Google Sheets OAuth ID removed
- Node "AI Agent" — OpenAI API credential ID removed

### Secrets Replaced: X
- Node "HTTP Request" — Authorization header → <YOUR_TOKEN>
- Node "Webhook" — URL contains instance domain → replaced

### URLs Cleaned: X
- Google Sheets URL → doc ID replaced with YOUR_SPREADSHEET_ID

### Safe to Share: YES/NO
```

## Important

- Always create a backup before sanitizing: copy original to `<name>.original.json`
- Never modify the `.env` file
- Ask user confirmation before overwriting the original JSON
