---
name: ark-rest-api
description: Build, modify, or debug server-side code, scripts, and integrations against the ARK TMS REST API v1 (/api/v1). Use ONLY when writing or reviewing application code that calls https://arktms.com/api/v1 directly — never when operating a live ARK TMS workspace through MCP tools (use the freight brokerage MCP skills instead).
---

# ARK TMS REST API v1 Integration Guide

Use this skill **only** when writing, reviewing, or debugging code, backend services, or automation scripts that integrate with `https://arktms.com/api/v1`. If the user wants you to inspect or act on their live ARK TMS workspace right now and ARK MCP tools are available, use the `ark_*` MCP tools and brokerage skills instead of writing REST calls.

## Canonical Machine-Readable Docs

Always check the live contract rather than guessing paths, fields, or error codes:

- **Developer agent index:** `https://arktms.com/llms-api.txt`
- **Auth, scopes, idempotency, and rate limits:** `https://arktms.com/llms-guides/authentication.txt`
- **OpenAPI 3.1 contract:** `https://arktms.com/api/v1/openapi.json`
- **Single-endpoint Markdown (preferred for focused lookups):** `https://arktms.com/developer/api/<slug>.md` or send `Accept: text/markdown` to `https://arktms.com/developer/api/<slug>`
- **Full API reference (Markdown):** `https://arktms.com/developer/api.md`

## Core Integration Rules

### 1. Base URL & Authentication

- Base URL: `https://arktms.com/api/v1`
- Send `Authorization: Bearer <token>` using a restricted ARK API key created by a tenant admin under **Developer access** (organization API access must be enabled).
- Store tokens in a secret manager or server-side environment variable (`ARK_API_TOKEN`) — never in browser bundles, mobile apps, or source control.
- Start integration setup or diagnostics with `GET /api/v1/me` to inspect the token's effective scopes, user permissions, visible teams, and available operations. A documented route still returns `missing_scope`, `missing_permission`, or `team_access_denied` if the key or actor lacks access.

### 2. Required Idempotency on External Writes

- External write routes (`POST`, `PUT`, `PATCH`, `DELETE` where specified in OpenAPI) require an `Idempotency-Key` header (`1–200` chars, e.g. a UUID or deterministic operation key).
- Reuse the same `Idempotency-Key` **only** when retrying the exact same request body after a network error or timeout. Sending a different body with a previously used key returns `409`.

### 3. Canonical Payload Conventions

- **Countries:** Always send ISO alpha-3 country codes (`USA`, `CAN`, `MEX`). Convert alpha-2 inputs (`US`, `CA`, `MX`) at your ingestion boundary.
- **Stop schedules:** Use canonical `schedule.commands` (`set-fcfs`, `set-appointment`, etc.) with `expectedVersion` and `mutationId` instead of deprecated legacy scheduling fields.
- **Rate confirmations:** `esign` defaults to `true` when omitted; pass `esign: false` only when intentionally sending a non-sign PDF attachment. Note `brokerEmail` is metadata/`Reply-To`, not a CC recipient.
- **Load board previews:** Preview before publishing (`GET /api/v1/load-board/postings/preview` → `POST /api/v1/load-board/postings` with `draftOverridesByLoadId`). Do not assume a hardcoded default provider when `provider` is omitted.
- **User permissions:** `enabledPermissionIds` updates replace the full permission set; read current permissions first and merge before patching.

### 4. Error Handling & Conflict Recovery

- Every JSON response uses the standard envelope (`ok`, `data` or `error`, plus `requestId`). Always log `requestId` for debugging and support escalations.
- Handle structured `409` responses explicitly rather than blind-retrying:
  - Rate confirmation conflicts (`highway_ratecon_update_required`, `ratecon_replacement_required`): copy the returned `updateTarget` / `replaceTarget` into the follow-up request.
  - AR invoice revisions: pass the current `fingerprint` and `requestKey`.
- Respect rate-limit responses (`429`) and `503` upstream provider errors with exponential backoff and the original `Idempotency-Key` on write retries.
