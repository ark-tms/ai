---
name: broker-ops
description: Run daily freight brokerage operations in ARK TMS — orient on workspace context, triage work queues and alerts, search across entities, and pull operational or aging reports.
---

# Broker Operations Playbook

Use this playbook when a user asks for a daily briefing, open exceptions, cross-entity lookup, or operational reporting in ARK TMS.

## 1. Orient First

- Call `ark_get_current_context` at the start of a session whenever the user's organization, visible teams, active permissions, or granted scopes are not yet known (pass `include: ["teams", "integrations", "preferences"]` when you also need team names, active integration status, or user preferences).
- If a requested action is unavailable because of permissions or OAuth scope presets (for example, an Operations session asked to run an Admin or money-movement action), explain clearly which capability is not enabled on the current connection instead of retrying blindly.

## 2. Daily Triage Workflow

1. Call `ark_get_work_queue` first for open load counts (total and `byStatus` breakdown for `Available`, `Pending`, and `Dispatched`) plus visible EDI tender counts.
2. Call `ark_list_notifications` to check unread operational alerts (mark items read with `ark_mark_notifications_read` only when the user asks).
3. Check compliance and settlement bottlenecks with `ark_list_pod_review_queue` and `ark_list_pay_holds`.
4. Group findings by urgency:
   - Loads missing carrier assignment or approaching pickup/delivery windows
   - Active tracking or delivery exceptions
   - Pending POD reviews or open pay holds blocking billing
   - Aging receivables or payables needing follow-up

## 3. Fast Cross-Entity Search

- Use `ark_search` when the user gives a partial reference number, company name, load number, or contact and you are not sure which entity type it belongs to.
- Narrow directly to `ark_search_loads` (supports load numbers, `customerReferenceNumber`, `purchaseOrderNumber`, and `billOfLading`; filter by `status` with a focused `limit` such as 25–50 rather than pulling 100 unfiltered rows) and `ark_get_load` (returns active dispatch carrier/driver/dispatcher/equipment details plus ordered stops with facility/receiver details, scheduled appointments, actuals, and live ETAs in `sections.stops`; pass `include` for extra sections such as `["tracking", "notes", "files", "bids", "billing_documents", "billing_readiness", "vendor_expenses", "notification_settings"]`, with `notes` available before and after dispatch).
- Use `ark_search_customer_contacts` to look up customer contacts directly by name, email, or phone, `ark_get_customer` for full customer profile linkages (address, contacts, teams, reps, managers, insurance, and billing context when permitted), and `ark_get_carrier` for full carrier profile linkages (addresses, dispatchers, drivers, payment terms, factoring, and ARK insurance/authority).
- Use `ark_search_docs` when the user asks how a specific ARK workflow or policy behaves.

## 4. Operational & Financial Reporting

- Use `ark_get_report` for standard brokerage reports (loads, revenue, margin, carrier, customer, and operational summaries).
- Use `ark_list_aging_rows` for AR/AP aging snapshots and overdue balance breakdowns.
- Use `ark_get_tracking_usage` for tracking volume and provider consumption.
- Use `ark_query_audit_log` and `ark_get_audit_event` when investigating who changed a load, quote, carrier, or billing record and when.

## 5. User Permissions (Admin Sessions)

- When an org admin asks to inspect or update a teammate's permissions, look up the user with `ark_search_users`, read their current permissions with `ark_get_user_settings` (`section: "permissions"`), confirm the exact delta, and then call `ark_update_user_permissions`.
- **`enabledPermissionIds` is a full replacement list, not a patch** — always start from the user's current enabled permission IDs so existing permissions are not accidentally wiped.

## Guardrails

- Present concise, scannable tables with load numbers, customer names, carrier names, amounts, and next recommended action.
- Never extrapolate missing rates, stop times, or statuses—quote only values returned by ARK tools.
- Ask for explicit confirmation before modifying records, sending external messages, or dismissing notifications.
