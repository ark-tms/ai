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
- Send `Authorization: Bearer <token>` using an ARK API key. Once an org admin enables API access in Settings, **any user in the organization** can create personal API keys limited to their own permissions and visible teams.
- Store tokens in a secret manager or server-side environment variable (`ARK_API_TOKEN`) — never in browser bundles, mobile apps, or source control.
- Start setup or diagnostics with `GET /api/v1/me` to inspect effective scopes, user permissions, visible teams, and available operations. A documented route still returns `401` (`WWW-Authenticate: Bearer`) on bad/expired tokens or `403` (`missing_scope`, `missing_permission`, `team_access_denied`) when access is insufficient.

### 2. Required Idempotency on External Writes

- External write routes (`POST`, `PUT`, `PATCH`, `DELETE` where specified in OpenAPI) require an `Idempotency-Key` header (`1–200` chars, e.g. a UUID or deterministic operation key).
- Reuse the same `Idempotency-Key` **only** when retrying the exact same request body after a network error or timeout. Sending a different body with a previously used key returns `409`.

### 3. Canonical Payload Conventions

- **Countries:** Always send ISO alpha-3 country codes (`USA`, `CAN`, `MEX`). Convert alpha-2 inputs (`US`, `CA`, `MX`) at your ingestion boundary.
- **Stop schedules:** REST uses canonical `schedule.commands` / `scheduleChanges` (`set-fcfs`, `set-appointment`, etc.) with `expectedVersion`, `mutationId`, and optional IANA `sourceTimezone` (unlike MCP's flat `schedule` object).
- **Equipment & Drayage/Intermodal:** Loads and spot quotes accept `equipmentTypes`, `equipmentLengthFt`, and `requirements` (plus Drayage/Intermodal `size`, `containerNumber`, `chassisNumber`, `lastFreeDay` on loads).
- **Carrier onboarding:** Prefer unified `POST /api/v1/carriers/onboarding/preview` and `POST /api/v1/carriers/onboarding/invite` across Highway, RMIS, MyCarrierPortal, and self-service.
- **Rate confirmations:** `esign` defaults to `true` (or the org's Highway content mode when sent through Highway); pass `esign: false` only for a non-sign PDF attachment. `brokerEmail` is metadata/`Reply-To`, not a CC recipient.
- **Load board previews & user permissions:** Preview before publishing (`GET /api/v1/load-board/postings/preview` → `POST /api/v1/load-board/postings` with `draftOverridesByLoadId`; never assume a hardcoded default provider). `enabledPermissionIds` replaces the full permission set — read and merge first.

### 4. Responses, Error Recovery & Conflict Handling

- Every JSON response uses the standard envelope (`ok`, `api_version`, `request_id`, `data` or `error`) plus `X-ARK-Request-Id` — always log `request_id`. Check `X-ARK-Warning` on `200` responses (flags ignored query parameters such as `?query=` on `GET /api/v1/carriers`).
- **Queued deliveries (`202`) & partial batch imports (`200`):** Invoice send endpoints can return HTTP `202` when queued (`deliveryStatus: "queued"`, `sentAt: null`, `attemptId`) — check delivery status rather than resending. Batch imports can return `200` with partial success (`failedCount`, `backendErrorCount`, per-row `committed` and `retry`) — resubmit only unsaved rows with a fresh `Idempotency-Key`.
- **Structured error recovery:** Read `error.code`, `error.source` (`caller`/`ark`/`provider`/`unknown`), `error.committed` (`true`/`false`/`null`), and `error.retry` (`correct_request`, `retry_later`, `same_key`, `new_key`, `reconcile`). On an unconfirmed tracking stop (`committed: true`, `retry: "reconcile"`), verify the session at the provider and send the returned `recoveryId` with a fresh key only if still active.
- **Structured `409` conflicts & backoff:** Rate confirmation conflicts return `highway_ratecon_content_mode_mismatch` (retry with `details.esign`) or `highway_ratecon_update_required` / `ratecon_replacement_required` (`updateTarget` / `replaceTarget`); AR revisions require current `fingerprint` and `requestKey`. Honor `Retry-After` on `429` and `503` (including `source: "provider"`), keeping the original `Idempotency-Key` on write retries.
