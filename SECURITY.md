# Security Policy

## Scope

This repository contains only public plugin manifests, remote MCP endpoint configuration (`https://arktms.com/mcp`), and Markdown skill playbooks. It contains no server code, no authentication secrets, and no customer or tenant data.

## Authentication & Authorization Model

- All connections to `https://arktms.com/mcp` authenticate over HTTPS using OAuth 2.1 with PKCE (or a user-scoped Bearer token configured privately in your local client).
- Every tool call is authorized server-side against the signed-in user's live ARK TMS organization, team visibility, user permissions, granted OAuth scopes, and organization MCP policy.
- Never commit API tokens, OAuth tokens, private keys, or organization-specific credentials into a fork or local copy of this repository.

## Reporting a Vulnerability

If you discover a security issue in this plugin, its skills, or the ARK TMS MCP server:

1. **Do not open a public GitHub issue.**
2. Report the issue privately via [GitHub Security Advisories](https://github.com/ark-tms/ai/security/advisories/new).
3. Include reproduction steps, affected files or endpoints, and potential impact.

We acknowledge security reports promptly and coordinate remediation before public disclosure.
