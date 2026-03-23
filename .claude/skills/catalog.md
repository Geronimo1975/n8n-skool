---
name: catalog
description: Generate or update the template catalog — scans all folders, reads workflow JSONs and check.md files, and produces a formatted inventory of all templates with metadata.
user_invocable: true
---

# Template Catalog Generator

Scan the entire n8n_skool directory and produce a comprehensive catalog of all templates.

## Steps

1. **Scan all directories** in `/Users/sudo_ai/n8n_skool/` (skip `.claude`, `.env`, `.DS_Store`)

2. **For each template folder**, extract:
   - Folder name
   - Workflow JSON file(s) — read `name` field from JSON
   - Number of nodes (count `nodes` array)
   - Trigger type (look for `*Trigger*` or `webhook` node types)
   - Key integrations (extract unique `type` values from nodes)
   - Has check.md? (yes/no)
   - Has prompt.md? (yes/no)

3. **Categorize** each template into:
   - AI Video
   - Voice Agent (VAPI)
   - Lead Generation
   - Messaging (WhatsApp/Telegram)
   - RAG / AI
   - Email
   - Social Media
   - Utility

4. **Output catalog** in this format:

```markdown
# n8n_skool Template Catalog
> Generated: <date>
> Total templates: <count>

## Summary
| Category | Count |
|----------|-------|
| AI Video | X |
| Voice Agent | X |
| ... | ... |

## Templates

### AI Video

#### <Template Name>
- **Workflows:** <list of JSON files>
- **Nodes:** <count>
- **Trigger:** <type>
- **Integrations:** <services>
- **Docs:** check.md <yes/no> | prompt.md <yes/no>

...
```

5. **Save catalog** to `/Users/sudo_ai/n8n_skool/CATALOG.md`

## Options

The user can request:
- `--json` — Output as JSON instead of Markdown
- `--category <name>` — Filter to specific category
- `--missing-docs` — Only show templates missing check.md
