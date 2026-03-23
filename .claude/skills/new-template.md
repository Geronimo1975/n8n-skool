---
name: new-template
description: Scaffold a new n8n workflow template folder with proper structure — creates the directory, starter check.md, and optionally a prompt.md for AI-driven workflows.
user_invocable: true
---

# Create New n8n Template

Scaffold a new template in the n8n_skool library with proper structure and documentation.

## Inputs

Ask the user for:
1. **Template name** — Display name for the folder (e.g., "Instagram DM Responder")
2. **Brief description** — One-line description of what the workflow does
3. **Category** — AI Video | Voice Agent | Lead Gen | Messaging | RAG/AI | Email | Social Media | Utility
4. **Required services** — Which APIs/services does this workflow need? (e.g., OpenAI, Google Sheets, WhatsApp)
5. **Has AI prompts?** — Does the workflow use AI agents/LLMs with custom prompts?

## Steps

1. **Create folder** at `/Users/sudo_ai/n8n_skool/<Template_Name>/`

2. **Generate check.md** with this structure:
```markdown
# <Template Name>

<Brief description>

## Category
<Category>

## Requirements

For this Template you need the following API Keys:

- **<Service 1>** — [How to get API key](link)
- **<Service 2>** — [How to get API key](link)

## Setup

1. Import the workflow JSON into your n8n instance
2. Configure credentials for: <list services>
3. Update placeholder values: <list placeholders>
4. Test with sample data
5. Enable trigger when ready

## Key Nodes

<!-- Document important node configurations here -->

## Notes

Full Template inside the community -> skool.com/ai-space
```

3. **Generate prompt.md** (if AI prompts needed):
```markdown
# AI Prompts for <Template Name>

## System Prompt

<placeholder for system prompt>

## User Prompt Template

<placeholder with n8n expression variables>
```

4. **Remind the user** to:
   - Build the workflow in n8n
   - Export the JSON and place it in the folder
   - Update check.md with actual node configurations and prompts

## After Creation

Print the folder structure and remind about next steps.
