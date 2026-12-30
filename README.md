# ARK TMS Plugin

Official agent plugin, remote MCP configuration, and freight brokerage skills for [ARK TMS](https://arktms.com).

Connect AI assistants and autonomous agents directly to your ARK TMS workspace over remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io) with OAuth 2.1 authentication, live role/permission enforcement, and role-specific skills for freight brokerage operations and REST API integrations.

## What's Included

- **Remote MCP Configuration ([`.mcp.json`](./.mcp.json), [`mcp_config.json`](./mcp_config.json), [`gemini-extension.json`](./gemini-extension.json))** — Connects to `https://arktms.com/mcp` over Streamable HTTP with browser-based OAuth 2.1 (PKCE). No static secrets are stored in this repository.
- **Cross-Client Plugin Manifests** — Installs both the ARK MCP server and all bundled skills in one step across Grok Build / Grok Bot, Claude Code & Cowork, Antigravity, Gemini CLI, OpenAI Codex, and Cursor.
- **Freight Brokerage MCP Skills ([`skills/`](./skills))** — Seven domain playbooks with built-in confirmation guardrails for operating ARK TMS via MCP:
  - [`broker-ops`](./skills/broker-ops/SKILL.md) — Daily work queue triage, load and entity activity history, customer portal controls, global search, and operational/financial reporting.
  - [`load-dispatch-tracking`](./skills/load-dispatch-tracking/SKILL.md) — Multi-equipment and drayage/intermodal load creation, carrier assignment, rate confirmations (e-sign default), live tracking, and exception handling.
  - [`lanes`](./skills/lanes/SKILL.md) — Lane pricing history, network and FMCSA carrier sourcing, backhaul/empty-truck lookup, and live market rates.
  - [`spot-quoting`](./skills/spot-quoting/SKILL.md) — Spot quotes, lane rate insights, load board postings, bid comparison, quote funnel reporting, and awarding loads.
  - [`carrier-vetting`](./skills/carrier-vetting/SKILL.md) — Carrier search, DOT/MC and FMCSA verification, freight modes, safety checks, unified onboarding invites, and compliance approvals.
  - [`billing-ar-ap`](./skills/billing-ar-ap/SKILL.md) — Customer invoicing, payment fees, collections, connected factoring providers (e.g., Denim), carrier settlements, POD reviews, pay holds, and QuickBooks sync/payment linking.
  - [`edi-operations`](./skills/edi-operations/SKILL.md) — EDI 204 tender triage, accept/decline responses, load creation, 214 status updates, and trading partner connections.
- **Developer Integration Skill** — Triggered only when writing server-side code against REST API v1 (never for live MCP brokerage ops):
  - [`ark-rest-api`](./skills/ark-rest-api/SKILL.md) — Personal API key auth, `Idempotency-Key`, structured error/conflict recovery, and machine-readable OpenAPI / per-endpoint Markdown docs for `https://arktms.com/api/v1`.

## Installation

Installing the **plugin** (recommended) adds both the ARK MCP server and all bundled skills together.

### Grok Build & Grok Bot

**Grok Build (CLI / TUI):**

```bash
grok plugin marketplace add ark-tms/ai
grok plugin install ark --trust
```

**Grok Bot:**

Install **ARK TMS** from **Connect Apps / Plugins Marketplace** once listed, or connect the remote MCP server directly at `https://arktms.com/mcp` with OAuth.

### Claude Code & Cowork

```text
/plugin marketplace add ark-tms/ai
/plugin install ark@ark-tms
```

After installing, run `/mcp` and sign in through the OAuth prompt with your ARK TMS account.

### Antigravity

```bash
agy plugin install https://github.com/ark-tms/ai
```

Antigravity automatically registers the remote MCP server (`mcp_config.json`) and bundled skills (`skills/`). Complete the OAuth sign-in prompt when connecting.

### Gemini CLI

```bash
gemini extensions install https://github.com/ark-tms/ai
```

Then authenticate with `/mcp auth ark` inside Gemini CLI.

### OpenAI Codex

Install the plugin from `ark-tms/ai` (or add `.mcp.json` and `skills/` to your Codex configuration), then complete OAuth sign-in when prompted.

### Cursor

Install from the Plugins panel, or sideload locally:

```bash
git clone https://github.com/ark-tms/ai.git ~/.cursor/plugins/local/ark
```

Then reload the window and sign in via OAuth.

### Web Connectors (Tools Only)

Web-only chat clients that do not load plugin skill bundles (such as Claude web, ChatGPT web, and Grok web) can still connect directly to the remote MCP server using OAuth:

```text
https://arktms.com/mcp
```

### Narrowing Tools by Area (Optional)

ARK TMS automatically filters `tools/list` by your live ARK permissions, team visibility, OAuth scopes, organization MCP policy, and enabled integrations/features. For clients with strict tool-count limits, you can narrow a connection to specific operational areas (`Core` tools are always included; `X-ARK-MCP-Areas` takes precedence if both are sent):

- **Query parameter (for header-less clients):**
  ```text
  https://arktms.com/mcp?areas=loads,quotes
  ```
- **HTTP header:**
  ```text
  X-ARK-MCP-Areas: loads,quotes
  ```

Supported areas: `core`, `loads`, `quotes`, `edi`, `directory`, `carriers`, `receivables`, `payables`, `accounting`, `reports`, `admin`.

## Permissions & Safety

- **OAuth-first authentication** — Credentials are never checked into this repository. Every request runs as the signed-in ARK TMS user.
- **Least-privilege presets** — Start with the **Operations** consent preset for day-to-day dispatch and quoting, or **Read-only** for reporting and visibility. Admin settings, money movement, and carrier onboarding approval require explicit elevated scopes and matching ARK permissions.
- **Preview before side effects** — Included skills instruct agents to confirm with you before sending external emails, issuing rate confirmations, awarding bids, submitting factored loads, linking QuickBooks payments, generating ACH/check payments, issuing credits or write-offs, or deleting records.

## Developer Docs (REST API & MCP)

- **Agent entrypoint:** [`https://arktms.com/llms-api.txt`](https://arktms.com/llms-api.txt)
- **OpenAPI 3.1 contract:** [`https://arktms.com/api/v1/openapi.json`](https://arktms.com/api/v1/openapi.json)
- **Developer portal:** [`https://arktms.com/developer`](https://arktms.com/developer)

## Security

See [SECURITY.md](./SECURITY.md) for responsible disclosure instructions.

## License

[MIT](./LICENSE)
