# n8n Skills Reference

> All available Claude Code skills for n8n workflow automation.
> Instance: `https://n8n.get-hub.io` | 23 workflows (6 active)

---

## Skills Overview

| # | Skill | Purpose | Complexity |
|---|-------|---------|------------|
| 1 | [n8n](#1-n8n) | Master skill — workflows, custom nodes, deployment | 3/5 |
| 2 | [n8n-code-javascript](#2-n8n-code-javascript) | JavaScript in Code nodes | 2/5 |
| 3 | [n8n-conventions](#3-n8n-conventions) | TypeScript/Vue codebase conventions | 1/5 |
| 4 | [n8n-expression-syntax](#4-n8n-expression-syntax) | `{{ }}` expression syntax & validation | 2/5 |
| 5 | [n8n-mcp-tools-expert](#5-n8n-mcp-tools-expert) | MCP server tools for workflow management | 4/5 |
| 6 | [n8n-node-configuration](#6-n8n-node-configuration) | Operation-aware node configuration | 3/5 |
| 7 | [n8n-validation-expert](#7-n8n-validation-expert) | Validation errors interpretation & fixing | 3/5 |
| 8 | [n8n-workflow-patterns](#8-n8n-workflow-patterns) | Architectural patterns for workflows | 2/5 |

---

## Skill Dependency Map

```
                    ┌──────────────────┐
                    │      n8n         │  (Master Skill)
                    │  Full Platform   │
                    └────────┬─────────┘
                             │
          ┌──────────────────┼──────────────────┐
          │                  │                  │
  ┌───────▼───────┐  ┌──────▼───────┐  ┌───────▼──────┐
  │  n8n-workflow  │  │  n8n-mcp     │  │  n8n-node    │
  │  -patterns     │  │  -tools      │  │  -config     │
  │  (Architecture)│  │  -expert     │  │  (Properties)│
  └───────┬───────┘  │  (API/Tools)  │  └───────┬──────┘
          │          └──────┬───────┘          │
          │                 │                  │
  ┌───────▼────────────────▼──────────────────▼──────┐
  │                                                   │
  │  ┌─────────────┐  ┌─────────────┐  ┌───────────┐ │
  │  │ n8n-code    │  │ n8n-express │  │ n8n-valid  │ │
  │  │ -javascript │  │ -ion-syntax │  │ -ation     │ │
  │  │ (Code Node) │  │ ({{ $json }}│  │ -expert    │ │
  │  └─────────────┘  └─────────────┘  └───────────┘ │
  │                                                   │
  │            n8n-conventions (Codebase Rules)        │
  └───────────────────────────────────────────────────┘
```

---

## 1. n8n

**Invoke:** `/n8n`
**When to use:** Designing workflows, building custom nodes, deploying n8n, integrating APIs, creating AI agent workflows

### Covers

- **Platform Architecture** — Node.js engine, TypeScript, pnpm monorepo, execution models
- **Node Types** — Core (Code, Set, If, Switch, Merge), Triggers (Webhook, Schedule, Manual), Action (500+ integrations), AI (LangChain)
- **Data Flow** — `$json`, `$input`, `$node`, connection types, `[{json: {...}}]` format
- **Workflow Design** — Planning, implementation, testing methodology
- **Code Nodes** — JavaScript & Python execution, built-in APIs (Lodash, Luxon)
- **Custom Nodes** — TypeScript development, programmatic vs declarative, npm publishing
- **Integration Patterns** — HTTP Request, webhooks, databases, file operations
- **AI Agent Workflows** — LangChain, Gatekeeper, Iterative Agent, RAG patterns
- **Deployment** — Docker, npm, environment variables, queue mode, scaling
- **Best Practices** — Modularity, error resilience, performance, security

### Key References

| Topic | Source |
|-------|--------|
| Workflow structure | `[Trigger] → [Validation] → [Branch] → [Processing] → [Error Handler]` |
| Return format | `[{ json: { ... }, binary: { ... } }]` |
| Scaling thresholds | <100/day: SQLite 1-core, 100-1K: PostgreSQL 2-core, 1K-10K: 4-core, >10K: Queue mode |

### Files

```
~/.agents/skills/n8n/
  SKILL.md                      # Full skill content
  examples/
    n8n_custom_node.ts          # Custom node TypeScript examples
    n8n_deployment.yaml         # Docker Compose & env config
```

---

## 2. n8n-code-javascript

**Invoke:** `/n8n-code-javascript`
**When to use:** Writing JavaScript in Code nodes, using `$input`/`$json`/`$node` syntax, HTTP requests with `$helpers`, date operations with `DateTime`, troubleshooting Code node errors

### Covers

- **Mode Selection** — "Run Once for All Items" (95% of cases) vs "Run Once for Each Item"
- **Data Access** — `$input.all()`, `$input.first()`, `$input.item`, `$node["Name"]`
- **Webhook Data** — Data is under `$json.body` (NOT `$json` directly)
- **Return Format** — Must return `[{json: {...}}]` array
- **Built-in Functions** — `$helpers.httpRequest()`, `DateTime` (Luxon), `$jmespath()`
- **Common Patterns** — Multi-source aggregation, regex filtering, data enrichment, Top N, reporting
- **Error Prevention** — Top 5 mistakes: empty code, expression syntax confusion, incorrect return wrapper, missing null checks, webhook body nesting

### Critical Rules

```javascript
// ALWAYS return array of objects with json property
return [{ json: { field: value } }];

// Webhook data is NESTED
const email = $json.body.email;  // NOT $json.email

// No n8n expressions in Code nodes
const value = $input.first().json.field;  // NOT "{{ $json.field }}"
```

### Files

```
~/.agents/skills/n8n-code-javascript/
  SKILL.md                      # Main reference
  BUILTIN_FUNCTIONS.md          # $helpers, DateTime, $jmespath complete reference
  COMMON_PATTERNS.md            # 10 production-tested patterns
  DATA_ACCESS.md                # Comprehensive data access patterns
  ERROR_PATTERNS.md             # Top 5 errors with solutions
```

---

## 3. n8n-conventions

**Invoke:** `/n8n-conventions`
**When to use:** Contributing to n8n codebase, understanding TypeScript/Vue conventions, quick pattern reminders

### Covers

- **TypeScript** — Never `any` (use `unknown`), prefer `satisfies` over `as`, shared types in `@n8n/api-types`
- **Error Handling** — `UnexpectedError` from `n8n-workflow` (NOT deprecated `ApplicationError`)
- **Frontend** — Vue 3 Composition API, CSS variables, i18n, `data-testid`
- **Backend** — Controller → Service → Repository, DI via `@n8n/di`, config via `@n8n/config`, Zod schemas
- **Testing** — Vitest (unit), Playwright (E2E), mock external dependencies
- **Database** — SQLite/PostgreSQL only (app DB)
- **Commands** — `pnpm build`, `pnpm typecheck`, `pnpm lint`

### Key Packages

| Package | Purpose |
|---------|---------|
| `packages/cli` | Backend API |
| `packages/frontend/editor-ui` | Vue 3 frontend |
| `packages/@n8n/api-types` | Shared types |
| `packages/@n8n/db` | TypeORM entities |
| `packages/workflow` | Core interfaces |

### Files

```
~/.agents/skills/n8n-conventions/
  SKILL.md                      # Quick reference
```

---

## 4. n8n-expression-syntax

**Invoke:** `/n8n-expression-syntax`
**When to use:** Writing `{{ }}` expressions, accessing `$json`/`$node`/`$now`/`$env` variables, troubleshooting expression errors, working with webhook data

### Covers

- **Expression Format** — `{{expression}}` with double curly braces
- **Core Variables** — `$json`, `$node["Name"]`, `$now`, `$env`
- **Webhook Data** — ALWAYS under `.body`: `{{$json.body.name}}`
- **Common Patterns** — Nested fields, node references, combining variables, conditionals
- **Validation Rules** — Always use `{{ }}`, bracket notation for spaces, case-sensitive node names
- **Where NOT to use** — Code nodes (use direct JS), webhook paths, credential fields
- **Data Types** — Arrays, objects, strings, numbers, DateTime (Luxon)

### Quick Fixes Table

| Mistake | Fix |
|---------|-----|
| `$json.field` | `{{$json.field}}` |
| `{{$json.field name}}` | `{{$json['field name']}}` |
| `{{$node.HTTP Request}}` | `{{$node["HTTP Request"]}}` |
| `{{{$json.field}}}` | `{{$json.field}}` |
| `{{$json.name}}` (webhook) | `{{$json.body.name}}` |
| `'={{$json.email}}'` (Code) | `$json.email` |

### Files

```
~/.agents/skills/n8n-expression-syntax/
  SKILL.md                      # Main reference
  COMMON_MISTAKES.md            # Complete error catalog
  EXAMPLES.md                   # Real workflow examples
  README.md                     # Overview
```

---

## 5. n8n-mcp-tools-expert

**Invoke:** `/n8n-mcp-tools-expert`
**When to use:** Searching for nodes, validating configurations, managing workflows via API, deploying templates, using any n8n-mcp tool

### Covers

- **Tool Categories** — Node Discovery, Configuration Validation, Workflow Management, Template Library, Documentation
- **Tool Selection** — `search_nodes` → `get_node` → `validate_node` → `n8n_create_workflow` → `n8n_update_partial_workflow`
- **nodeType Formats** — `nodes-base.*` (search/validate) vs `n8n-nodes-base.*` (workflow tools)
- **Smart Parameters** — `branch="true"/"false"` for IF, `case=0` for Switch
- **Template System** — Search by keyword, node types, task type, metadata; deploy directly
- **Self-Help Tools** — `tools_documentation()`, `ai_agents_guide()`, `n8n_health_check()`

### Tool Performance

| Tool | Response Time | Payload |
|------|---------------|---------|
| `search_nodes` | <20ms | Small |
| `get_node` (standard) | <10ms | 1-2KB |
| `validate_node` (full) | <100ms | Medium |
| `n8n_create_workflow` | 100-500ms | Medium |
| `n8n_update_partial_workflow` | 50-200ms | Small |
| `n8n_deploy_template` | 200-500ms | Medium |

### API Requirement

| Always Available | Requires n8n API |
|------------------|------------------|
| `search_nodes`, `get_node` | `n8n_create_workflow` |
| `validate_node`, `validate_workflow` | `n8n_update_partial_workflow` |
| `search_templates`, `get_template` | `n8n_list_workflows`, `n8n_get_workflow` |
| `tools_documentation`, `ai_agents_guide` | `n8n_deploy_template`, `n8n_test_workflow` |

### Files

```
~/.agents/skills/n8n-mcp-tools-expert/
  SKILL.md                      # Main reference
  SEARCH_GUIDE.md               # Node discovery tools
  VALIDATION_GUIDE.md           # Configuration validation
  WORKFLOW_GUIDE.md             # Workflow management (17 operation types)
```

---

## 6. n8n-node-configuration

**Invoke:** `/n8n-node-configuration`
**When to use:** Configuring nodes, understanding property dependencies, determining required fields, choosing `get_node` detail levels, learning node configuration patterns

### Covers

- **Operation-Aware Configuration** — Resource + operation determine required fields
- **Property Dependencies** — `displayOptions` mechanism (fields appear/disappear based on other values)
- **Progressive Discovery** — `get_node(standard)` → `search_properties` → `get_node(full)`
- **Common Node Patterns** — Resource/Operation, HTTP-Based, Database, Conditional Logic
- **Operation-Specific Examples** — Slack (post/update/create), HTTP Request (GET/POST), IF (binary/unary)
- **Anti-Patterns** — Over-configuration, skipping validation, ignoring operation context

### Configuration Workflow

```
1. Identify node type + operation
2. get_node (standard detail — 95% sufficient)
3. Configure required fields
4. Validate configuration
5. If field unclear → search_properties mode
6. Add optional fields as needed
7. Validate again → Deploy
```

### Files

```
~/.agents/skills/n8n-node-configuration/
  SKILL.md                      # Main reference
  DEPENDENCIES.md               # Property dependencies & displayOptions deep dive
  OPERATION_PATTERNS.md         # Configuration patterns by node type
```

---

## 7. n8n-validation-expert

**Invoke:** `/n8n-validation-expert`
**When to use:** Encountering validation errors/warnings, understanding false positives, operator structure issues, validation profiles, the validation loop process

### Covers

- **Error Severity** — Errors (must fix), Warnings (should fix), Suggestions (optional)
- **Error Types** — `missing_required`, `invalid_value`, `type_mismatch`, `invalid_reference`, `invalid_expression`
- **Validation Loop** — Avg 2-3 iterations (23s thinking + 58s fixing per cycle)
- **Validation Profiles** — `minimal` (editing), `runtime` (recommended), `ai-friendly` (AI configs), `strict` (production)
- **Auto-Sanitization** — Fixes binary/unary operator structure, IF/Switch metadata (runs on every save)
- **False Positives** — Missing error handling, no retry logic, missing rate limiting, unbounded queries
- **Recovery Strategies** — Start fresh, binary search, clean stale connections, auto-fix

### Validation Profiles

| Profile | When to Use | Strictness |
|---------|-------------|------------|
| `minimal` | Quick edits | Low |
| `runtime` | Pre-deployment (recommended) | Medium |
| `ai-friendly` | AI-generated configs | Medium-Low |
| `strict` | Production critical workflows | High |

### Files

```
~/.agents/skills/n8n-validation-expert/
  SKILL.md                      # Main reference
  ERROR_CATALOG.md              # Complete error types with examples
  FALSE_POSITIVES.md            # When warnings are acceptable
```

---

## 8. n8n-workflow-patterns

**Invoke:** `/n8n-workflow-patterns`
**When to use:** Building new workflows, designing workflow structure, choosing patterns, planning architecture for webhooks, APIs, databases, AI agents, or scheduled tasks

### The 5 Core Patterns

| Pattern | Trigger | Use Case | Frequency |
|---------|---------|----------|-----------|
| **Webhook Processing** | Webhook | Form submissions, payment hooks, chat integrations | 35% |
| **HTTP API Integration** | Any | Data fetching, third-party sync, pipelines | 28% |
| **Database Operations** | Schedule | ETL, data sync, backup workflows | 22% |
| **AI Agent Workflow** | Webhook/Manual | Chatbots, content generation, analysis | Growing |
| **Scheduled Tasks** | Schedule | Reports, periodic fetching, maintenance | 15% |

### Data Flow Patterns

```
Linear:     Trigger → Transform → Action → End
Branching:  Trigger → IF → [True Path] / [False Path]
Parallel:   Trigger → [Branch 1] → Merge ← [Branch 2]
Loop:       Trigger → Split In Batches → Process → Loop
Error:      Main Flow → [Success] / [Error Trigger → Handler]
```

### Workflow Complexity Stats

- Simple (3-5 nodes): 42%
- Medium (6-10 nodes): 38%
- Complex (11+ nodes): 20%

### Files

```
~/.agents/skills/n8n-workflow-patterns/
  SKILL.md                      # Main reference
  webhook_processing.md         # Webhook patterns, data structure, responses
  http_api_integration.md       # REST APIs, auth, pagination, retries
  database_operations.md        # Queries, sync, transactions, batch
  ai_agent_workflow.md          # AI agents, tools, memory, LangChain
  scheduled_tasks.md            # Cron schedules, reports, maintenance
```

---

## Skill Selection Guide

### By Task

| Task | Primary Skill | Supporting Skills |
|------|---------------|-------------------|
| "Build a new workflow" | n8n-workflow-patterns | n8n-mcp-tools-expert, n8n-node-configuration |
| "Write Code node logic" | n8n-code-javascript | n8n-expression-syntax |
| "Fix validation error" | n8n-validation-expert | n8n-node-configuration |
| "Configure a node" | n8n-node-configuration | n8n-mcp-tools-expert |
| "Write an expression" | n8n-expression-syntax | — |
| "Search for nodes" | n8n-mcp-tools-expert | — |
| "Deploy a workflow" | n8n-mcp-tools-expert | n8n-validation-expert |
| "Build a custom node" | n8n | n8n-conventions |
| "Set up n8n server" | n8n | — |
| "Design AI agent workflow" | n8n-workflow-patterns | n8n-mcp-tools-expert, n8n |
| "Contribute to n8n codebase" | n8n-conventions | — |

### By Error

| Error | Skill |
|-------|-------|
| `Invalid JSON` / return format | n8n-code-javascript |
| `Cannot read property of undefined` | n8n-expression-syntax or n8n-code-javascript |
| `missing_required` / `invalid_value` | n8n-validation-expert |
| `Node not found` (nodeType format) | n8n-mcp-tools-expert |
| Webhook data access issues | n8n-expression-syntax |
| Property dependency confusion | n8n-node-configuration |

---

## Environment Configuration

From `.env`:

```
N8N_URL=https://n8n.get-hub.io
N8N_API_KEY=eyJ...  (JWT)
N8N_MCP_URL=https://n8n.get-hub.io/mcp-server/http
N8N_MCP_TOKEN=eyJ...  (JWT)
N8N_WEBHOOK_URL=https://n8n.get-hub.io/webhook/cold-email-events
```

---

## Quick Reference — Universal Rules

1. **Data format**: Always `[{ json: { ... } }]`
2. **Webhook data**: Always under `$json.body`, NOT `$json` directly
3. **Expressions**: `{{ }}` in node fields, direct JS in Code nodes — never mix
4. **nodeType formats**: `nodes-base.*` (search/validate) vs `n8n-nodes-base.*` (workflow CRUD)
5. **Validation**: Iterative — expect 2-3 cycles, use `runtime` profile
6. **Workflows**: Build iteratively (avg 56s between edits), never one-shot
7. **get_node**: Use `detail: "standard"` (default) — covers 95% of cases
8. **Node names**: Case-sensitive, use bracket notation for spaces
9. **Error handling**: Add error outputs to critical nodes, create Error Trigger workflows
10. **Credentials**: Store in n8n credential system, never hardcode

---

*Generated: 2026-03-18 | Skills source: `~/.agents/skills/n8n*`*
