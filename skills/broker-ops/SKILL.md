---
name: broker-ops
description: Run daily freight brokerage operations in ARK TMS — orient on workspace context, triage work queues and alerts, inspect load/entity activity and customer portal access, search across entities, and pull operational or financial reports.
---

# Broker Operations Playbook

Use this playbook when a user asks for a daily briefing, open exceptions, cross-entity lookup, activity history, customer portal controls, or operational reporting in ARK TMS.

## 1. Orient First

- Call `ark_get_current_context` at the start of a session whenever the user's organization, visible teams, active permissions, or granted scopes are not yet known (pass `include: ["teams", "integrations", "preferences"]` for team names, active integrations, or preferences).
- `tools/list` dynamically hides tools and sections for disabled integrations or missing permissions — check `ark_get_current_context` once instead of assuming an integration is enabled, and explain missing scopes/permissions clearly instead of retrying blindly.
- Most read tools accept sparse `fields` dot-paths (for example `["id", "loadNumber", "customer.name"]`) to keep large responses under the 100 KiB MCP cap (`ark_get_load`, `ark_get_customer`, and `ark_get_carrier` do not take `fields`).

## 2. Daily Triage Workflow

1. Call `ark_get_work_queue` first for open load counts (`byStatus` and 8-stage `byMovementStage` for dispatched loads; optional `loadSize`, `mineOnly`, `ownerUserId`), visible EDI tender counts, and optional `punctuality` (`"overdue"`, `"eta_late"`, or `"all"`). `punctuality` covers late or projected-late exceptions only — use `ark_search_loads` with `movementStatus` when you need full stage lists.
2. Call `ark_list_notifications` for unread operational alerts (mark read with `ark_mark_notifications_read` only when asked).
3. Check compliance and billing bottlenecks with `ark_list_pod_review_queue` and `ark_list_pay_holds`.
4. Group findings by urgency: unassigned/approaching windows, tracking or punctuality exceptions, POD reviews or pay holds blocking billing, and aging AR/AP follow-ups.

## 3. Search, Activity & Customer Portal

- Use `ark_search` when the entity type is unknown, and `ark_search_docs` when the user asks how an ARK workflow or setting behaves.
- Use `ark_search_loads` for filtered or batch load lookups (`loadIds`/`loadNumbers` up to 100, `status`/`statuses`, `movementStatus`, `loadSize`, `containerNumber`, `lastFreeDayFrom`/`lastFreeDayTo`, and `include` such as `route_summary`, `pending_stop_etas`, `active_dispatch`, `tracking_summary`, `recent_notes`, `internal_notes`). **`ark_search_loads` returns no customer pay or financial fields** — use `ark_get_load` or `ark_get_report` for revenue/rates.
- Use `ark_get_load` (accepts `loadId` or `loadNumber`) for full operational details, `customerCurrency`, `customerPay`, active dispatch, and `sections.stops` (returned by default when `include` is omitted; name `"stops"` explicitly if you also pass other `include` sections: `tracking`, `tracking_session`, `notes`, `files`, `bids`, `billing_documents`, `billing_readiness`, `vendor_expenses`, `notification_settings`, or `market_rates` for Available loads only when asked and connected).
- **Load & entity activity:** Use `ark_get_load_activity` (`mode: "brief" | "timeline" | "trace"`), `ark_list_load_activity` (cross-load feed and `groupBy`/`rankBy` activity rankings), `ark_list_load_notes` (cross-load recent notes), and `ark_get_customer_activity` / `ark_get_carrier_activity` / `ark_get_location_activity` for load and profile history instead of `ark_query_audit_log`.
- **Directory & Customer Portal (broker-side):** Use `ark_search_customer_contacts`, `ark_get_customer` (includes `portalUrl`, `portalDocuments`, and contact `portal` status), and `ark_get_carrier`. Manage signed-in customer portal access with `ark_invite_customer_portal_contact`, `ark_revoke_customer_portal_access`, and `ark_update_customer` (`portalDocuments`, one update part per call) — distinct from unauthenticated customer tracking links.

## 4. Operational, Financial & Audit Reporting

- Use `ark_get_report` **only** for `type: "revenue"` or `type: "loads"` (`from`/`to` may be omitted when every `loadStatus` is open or on entity-scoped `loads`).
- Route all other reports to their dedicated tools: `ark_get_commission_report`, `ark_get_aging_report` (`detailLimit: 0` for org-wide totals; `ark_list_aging_rows` for row detail), `ark_get_cash_flow_report` (`view: "forecast" | "float_exposure"`), `ark_get_billing_changes_report` (post-invoice rate/margin changes), `ark_get_spot_quote_report`, and `ark_get_tracking_usage`.
- Use `ark_query_audit_log` and `ark_get_audit_event` for org-wide security, compliance, and admin audits rather than routine load or profile history.

## 5. User Permissions & Settings (Admin Sessions)

- Look up teammates with `ark_search_users`, read settings with `ark_get_user_settings` (`section: "permissions"`, or `"commission_settings"` supporting batch `userIds` and `customerIds`), confirm the exact delta, and update via `ark_update_user_permissions`.
- **`enabledPermissionIds` is a full replacement list, not a patch** — always start from the user's current enabled permission IDs.

## Guardrails

- Present concise, scannable tables with load numbers, customer/carrier names, amounts, and next recommended action.
- Never extrapolate missing rates, stop times, or statuses — quote only values returned by ARK tools.
- Ask for explicit confirmation before modifying records, inviting or revoking customer portal access, sending external messages, or dismissing notifications.
