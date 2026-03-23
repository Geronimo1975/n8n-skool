---
name: audit-workflow
description: Audit an n8n workflow JSON template for quality, security, and completeness. Checks for hardcoded credentials, missing error handling, placeholder compliance, and check.md coverage.
user_invocable: true
---

# Audit n8n Workflow Template

Analyze an n8n workflow JSON file and its companion check.md for production readiness.

## Steps

1. **Read the workflow JSON** — Parse all nodes, connections, and credentials
2. **Security scan** — Flag any hardcoded API keys, tokens, or secrets in node parameters (not using `<PLACEHOLDER>` format)
3. **Credential check** — Verify all credential references use n8n credential IDs (not inline values)
4. **Error handling** — Check if critical nodes (HTTP Request, Code, webhooks) have error output connections
5. **Node naming** — Flag nodes with default names like "HTTP Request1" or "Code2"
6. **Expression validation** — Check for deprecated expressions (`$items()`, `$node["name"]`)
7. **check.md validation** — Verify the companion check.md exists and covers:
   - Required API keys/services listed
   - Setup instructions present
   - Key prompts/system messages documented
8. **Output a report** with:
   - Pass/Fail status per check
   - Security issues (CRITICAL)
   - Improvement suggestions (RECOMMENDED)
   - Missing documentation (WARNING)

## Report Format

```
## Workflow Audit: <name>

### Security
- [ ] No hardcoded credentials
- [ ] Placeholders use <NAME> format
- [ ] Webhook authentication configured

### Quality
- [ ] All nodes have descriptive names
- [ ] Error outputs on HTTP/Code nodes
- [ ] Modern expression syntax used

### Documentation (check.md)
- [ ] Exists
- [ ] API keys listed
- [ ] Setup instructions present
- [ ] Prompts documented

### Score: X/10
```
