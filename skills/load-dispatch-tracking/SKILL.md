---
name: load-dispatch-tracking
description: Create and update loads, assign carriers, issue rate confirmations, manage live GPS/ELD tracking, and handle dispatch exceptions in ARK TMS.
---

# Load Dispatch & Tracking Playbook

Use this playbook when creating loads, covering freight with carriers, sending rate confirmations, updating stop arrivals/departures, or troubleshooting live tracking.

## 1. Lookup & Load Creation

- Search existing loads with `ark_search_loads` and inspect load details with `ark_get_load` — `ark_get_load` always returns `activeDispatch` (carrier name, driver, dispatcher, truck/trailer) and ordered stops (scheduled appointments, actual arrival/departure times, live ETAs, and facility/receiver details) in `sections.stops`, and accepts `include` for additional sections (`["tracking", "tracking_session", "notes", "files", "bids", "vendor_expenses", "notification_settings", "billing_documents", "billing_readiness"]`).
- Before creating loads with `ark_create_loads`, look up existing customers (`ark_search_customers`) and facilities (`ark_search_locations`) so IDs match cleanly instead of creating duplicates.
- Map customer reference numbers to `customerReferenceNumber`, PO numbers to `purchaseOrderNumber`, BOL numbers to `billOfLading`, and reefer ranges to `temperatureMin` / `temperatureMax`.
- Use `ark_update_load`, `ark_update_load_stop`, `ark_save_load_route_segments`, and `ark_recalculate_load_miles` for schedule or routing changes.
  - When updating stop schedules via `ark_update_load_stop`, pass `schedule` with `expectedVersion`, `mutationId`, and `commands` (such as `set-fcfs` or `set-appointment`) — do **not** send legacy `schedulingType`.
- Attach load documents (such as tenders, BOLs, PODs, lumper receipts, or rate confirmations) with `ark_upload_load_file` (1-step base64 upload up to 2.5 MiB), or for larger files when HTTP/shell upload access is available, run `ark_prepare_load_file_upload` → HTTP `PUT` to `signedUrl` → `ark_finalize_load_file_upload`. Customer billing document types (`Load Tender`, `Rate Approval`, `Invoice`, `Remittance`) also require `receivables:write`. Inspect stored load files with `ark_get_load_file_download_url`.

## 2. Carrier Assignment & Rate Confirmations

1. Verify the carrier with `ark_search_carriers` before dispatching (confirm active status and not marked do-not-use).
2. Confirm pickup and delivery schedule dates are set on the load stops first — missing stop dates block carrier assignment. If the load has no customer rate yet, flag that and offer to set `customerPay` via `ark_update_load` so gross margin is visible.
3. **Confirm key details with the user before calling `ark_assign_carrier`** (carrier, dispatcher email, `dispatchPay`, stop windows, and gross margin), or adjust active dispatch details with `ark_update_dispatch`.
4. Inspect linehaul and accessorial totals with `ark_get_dispatch_charge_snapshot` (and manage third-party vendor expenses with `ark_upsert_load_vendor_expenses` when applicable).
5. Generate the PDF with `ark_generate_rate_confirmation` (and `ark_generate_bill_of_lading` if needed), or let `ark_send_rate_confirmation` generate and send it in one step by omitting `fileId`.
6. **Confirm with the user before calling `ark_send_rate_confirmation`** — summarize carrier name, dispatch email, rate total, pickup/delivery dates, equipment, and delivery mode first.
   - Omit `esign` for normal dispatches: active ARK dispatches default to e-sign (`true`) and Highway deliveries use the organization's configured Highway mode. Pass `esign: false` only when the user explicitly asks for a PDF-only / non-signature copy; cancelled/TONU dispatches and revisions of already-accepted rate confirmations automatically send as PDF attachments.
   - `brokerEmail` in the send response is the broker `Reply-To` contact, **not** a CC recipient (e-sign links are never CC'd to the broker for security; signed copies follow organization notification settings).
   - For Highway-enabled orgs, if a send returns `409 highway_ratecon_update_required` or `409 ratecon_replacement_required`, retry with `updateTarget` or `replaceTarget` copied from `details`.

## 3. Live Tracking & Stop Events

- For **internal ARK Tracking**, check readiness first with `ark_check_tracking_availability` (requires `dispatchId`; this checks internal ARK Tracking only, not MacroPoint or TruckerTools).
  - If the driver does not yet have an active ARK Tracking app account, look up the driver via `ark_search_people` (`type: "driver"`) and — after explicit broker confirmation of driver SMS consent — invite them with `ark_invite_driver_app` (`driverId`, `consentConfirmed: true`, `consentMethod`).
- Start, adjust, or stop automated tracking via `ark_start_tracking` (`dispatchId` is required for `internal` ARK Tracking; `trackStartDateTime` is required for MacroPoint), `ark_update_tracking`, and `ark_stop_tracking`.
- Resolve driver phone/ELD conflicts with `ark_resolve_tracking_driver_conflict`, or record check-call coordinates with `ark_add_manual_dispatch_location`.
- Share per-load tracking with `ark_create_tracking_link`, and **confirm recipients before calling `ark_send_tracking_link_email` or `ark_send_load_location_notification`**.
- For a reusable customer-wide tracking portal link, check `ark_get_customer_tracking_link` first, create one with `ark_create_customer_tracking_link`, and confirm with the user before rotating (`ark_rotate_customer_tracking_link`) or revoking (`ark_revoke_customer_tracking_link`) an active link.
- Record arrivals/departures with `ark_record_load_stop_event` and mark completion with `ark_mark_load_delivered`.

## 4. Exceptions & Holds

- Log broker context on any load (before or after dispatch) with `ark_add_load_note` and coordinate concurrent edits with `ark_set_load_lock`.
- Handle breakdowns or fall-offs cleanly using `ark_repower_load`, `ark_mark_dispatch_tonu`, or `ark_cancel_dispatch`.
- Place a billing hold when an exception blocks carrier pay using `ark_create_pay_hold`.
- Use `ark_override_load_status` only when explicitly instructed by the user.

## Guardrails

- Always confirm with the user before sending external emails (`ark_send_rate_confirmation`, `ark_send_tracking_link_email`, `ark_send_load_location_notification`), rotating or revoking a customer tracking link, canceling a dispatch, marking TONU, or overriding status.
- Show key load identifiers (load number, `customerReferenceNumber`, origin/destination, and rate) in every confirmation summary.
