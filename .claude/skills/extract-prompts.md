---
name: extract-prompts
description: Extract all AI prompts, system messages, and expression templates from an n8n workflow JSON. Useful for reviewing, documenting, or optimizing the AI logic in a template.
user_invocable: true
---

# Extract AI Prompts from Workflow

Parse an n8n workflow JSON and extract all AI-related content for review and documentation.

## What Gets Extracted

1. **AI Agent nodes** — System prompts, user prompts, tool descriptions
2. **Code nodes** — Any prompt strings or template literals
3. **HTTP Request nodes** — JSON bodies containing prompt fields
4. **Sticky Notes** — Documentation and prompt references
5. **Set/Edit Fields nodes** — Values containing `{{ }}` expressions with prompt text
6. **Function nodes** — String templates used for AI calls

## Steps

1. **Read the workflow JSON** specified by the user
2. **Scan all nodes** for AI-related content:
   - Node types: `@n8n/n8n-nodes-langchain.agent`, `@n8n/n8n-nodes-langchain.chainLlm`, `lmChatOpenAi`, `lmChatAnthropic`
   - Parameters: `text`, `promptType`, `systemMessage`, `messages`, `jsonBody`
   - Sticky notes with prompt documentation
3. **Extract and format** each prompt with:
   - Source node name and type
   - Prompt role (system/user/tool)
   - The full prompt text
   - Any n8n expressions used (`{{ $json.* }}`)
4. **Output** in structured format

## Output Format

```markdown
# Prompts: <Workflow Name>

## Node: <Node Name> (AI Agent)

### System Prompt
<extracted system prompt>

### User Prompt Template
<extracted user prompt with expressions highlighted>

### Variables Used
- `{{ $json.fieldName }}` — <inferred purpose>

---

## Node: <Node Name> (HTTP Request to OpenAI)

### Request Body Prompt
<extracted prompt from JSON body>

---
```

## Use Cases

- **Prompt review** — Check all AI prompts before publishing template
- **Prompt optimization** — Identify prompts that could be improved
- **Documentation** — Auto-generate prompt.md from workflow
- **Consistency** — Ensure similar templates use consistent prompt patterns
