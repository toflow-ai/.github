# toflow.ai

**Run your entire outreach by chatting with AI.**

Build prospect lists, enrich contacts, and launch multichannel sequences across email, LinkedIn, and WhatsApp — all through a conversational AI interface. Your CRM stays in sync. Your reps stay in flow.

[**App**](https://app.toflow.ai) · [**Website**](https://toflow.ai) · [**API Docs**](https://api.toflow.ai/docs) · [**MCP Server**](https://github.com/toflow-ai/toflow-mcp) · [support@toflow.ai](mailto:support@toflow.ai)

---

## What We Build

toflow.ai is an AI-native sales automation platform that replaces manual prospecting workflows with a conversational AI layer. Sales teams chat with AI to prospect, enrich, sequence, and manage their pipeline — no context switching, no spreadsheets.

**Core capabilities:**
- **Prospecting** — Find prospects using Sales Navigator-style filters, connections, and post engagement signals
- **Enrichment** — Find and verify email addresses and phone numbers, individually or in bulk
- **Sequences** — Multichannel outreach across email, LinkedIn, and WhatsApp
- **AI Automations** — Sub-agents that prospect, enrich, sequence, and update CRM records autonomously
- **CRM** — Built-in CRM with people, companies, deals, and pipelines — syncs with Salesforce and HubSpot

---

## MCP Server

Connect your AI assistant directly to your toflow.ai workspace — 115 tools across prospecting, enrichment, sequences, email, LinkedIn, WhatsApp, CRM, and AI automations.

```json
{
  "mcpServers": {
    "toflow": {
      "type": "http",
      "url": "https://mcp.toflow.ai/mcp"
    }
  }
}
```

Works with Claude, Cursor, Windsurf, and any MCP-compatible client. Authentication via OAuth 2.0.

→ [Full tool reference](https://github.com/toflow-ai/toflow-mcp/blob/main/docs/mcp-tools.md) · [MCP Registry listing](https://registry.modelcontextprotocol.io/)

---

## API

REST API powering the toflow.ai platform — same API the web app uses.

```
Base URL:   https://api.toflow.ai
Auth:       Bearer token
Docs:       https://api.toflow.ai/docs
```

---

## Tech Stack

| Layer | Stack |
|---|---|
| Backend | FastAPI · PostgreSQL · Celery · Redis |
| Frontend | Next.js 15 · React 19 · TailwindCSS |
| AI | LangChain · LangGraph · FastMCP |
| Infrastructure | AWS EKS · RDS · S3 · ECR · Terraform |
| Extension | React · Vite · Chrome MV3 |

---

## Repositories

| Repo | Description |
|---|---|
| [`toflow-mcp`](https://github.com/toflow-ai/toflow-mcp) | MCP server connection guide and full tool reference |

---

## Connect

| | |
|---|---|
| **Product** | [app.toflow.ai](https://app.toflow.ai) |
| **MCP endpoint** | `https://mcp.toflow.ai/mcp` |
| **OAuth discovery** | `https://mcp.toflow.ai/.well-known/oauth-authorization-server` |
| **Sign up** | [app.toflow.ai/signup](https://app.toflow.ai/signup) |
| **Support** | [support@toflow.ai](mailto:support@toflow.ai) |
