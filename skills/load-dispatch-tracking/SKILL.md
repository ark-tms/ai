---
name: load-dispatch-tracking
description: Create and update loads, assign carriers, issue rate confirmations, manage live GPS/ELD tracking, and handle dispatch exceptions in ARK TMS.
---

# Load Dispatch & Tracking Playbook

Use this playbook when creating loads, covering freight with carriers, sending rate confirmations, updating stop arrivals/departures, or troubleshooting live tracking.

## 1. Lookup & Load Creation

- Search loads with `ark_search_loads` and inspect details with `ark_get_load` (accepts `loadId` or `loadNumber`). `ark_get_load` returns `activeDispatch`, `customerCurrency`, `customerPay`, and ordered `sections.stops` by default when `include` is omitted — when passing an explicit `include`, name `"stops"` if needed alongside `tracking`, `tracking_session`, `notes`, `files`, `bids`, `vendor_expenses`, `notification_settings`, `billing_documents`, `billing_readiness`, or `market_rates` (Available loads only when connected; use `ark_get_lane` for Dispatched/Delivered loads).
- Before `ark_create_loads`, search existing customers (`ark_search_customers`) and facilities (`ark_search_locations`). For missing facilities, pass inline `newLocation` on stops (requires `directory:write` and `name` plus `address`/`city`/`state` or `latitude`/`longitude` for auto-geocoding and timezone, or `city`/`state` + `timezoneId`; `zip` is optional on MCP) so ARK atomically reuses or creates them — never invent stop times from facility shipping/receiving hours.
- **Shipper/3PL tender party rule:** When the brokerage itself (or its DBA) appears as Carrier/Vendor on a shipper or 3PL rate confirmation, the issuing party is the customer, the payable total is `customerPay` (primary freight named `"Rate"`, never `"Linehaul"`), and the file type is `Load Tender` (not `Rate Confirmation`, which is outbound to a dispatched carrier).
- Map `customerReferenceNumber`, `purchaseOrderNumber`, `billOfLading`, `temperatureMin`/`temperatureMax` (°F together for refrigerated loads), `equipmentTypes` (every acceptable type), `equipmentLengthFt` (feet), `requirements` (full replace on update), and Drayage/Intermodal `size` with `containerNumber` (per row in batch), `chassisNumber`, and `lastFreeDay` (`YYYY-MM-DD`; never infer from pickup date).
- Edit loads and routing via `ark_update_load` (`customerPay` and `requirements` replace saved lists — read existing lines first), `ark_update_load_stop`, `ark_save_load_route_segments`, and `ark_recalculate_load_miles`.
  - For stop schedules on MCP, pass a flat `schedule` (`mode: "requested" | "appointment" | "appointment_requested" | "fcfs"`, `date`/`endDate`, `startTime`/`endTime`, `sourceTimezone`, `reason`). Use `mode: "clear"` and `expectedVersion` (from `stop.schedule.version`) only when updating existing stops (`ark_update_load` / `ark_update_load_stop`), never on `ark_create_loads`. Never send REST-only `schedule.commands`/`mutationId` or mix with legacy `schedulingType`/`arrivalTime`; pass printed clock times with IANA `sourceTimezone` without pre-converting.
- Attach load files with `ark_upload_load_file` (1-step base64 ≤2.5 MiB) or `ark_prepare_load_file_upload` → HTTP `PUT` to `signedUrl` → `ark_finalize_load_file_upload`. Customer billing types (`Invoice`, `Remittance`) also require `receivables:write` (`Load Tender` and `Rate Approval` work with `loads:write`). Download via `ark_get_load_file_download_url`; show or hide one file in the signed-in customer portal via `ark_set_load_file_customer_visibility` (separate from unauthenticated customer tracking links).

## 2. Carrier Assignment & Rate Confirmations

1. Verify the carrier with `ark_search_carriers` before dispatching (active and not marked do-not-use).
2. Confirm pickup and delivery dates are set on stops (missing dates block assignment). Always flag missing or blank `customerPay` **before** confirming dispatch or sending/resending a rate confirmation — gross margin cannot be verified without it; never assume `$0` (offer `ark_update_load` to set it).
3. **Confirm key details before calling `ark_assign_carrier`** (carrier, dispatcher email, `dispatchPay`, `equipmentType` when the load accepts multiple types, stop windows, and gross margin), or adjust via `ark_update_dispatch` (replacing the carrier on an active dispatch automatically clears `chassisNumber` unless re-sent).
4. Inspect charges with `ark_get_dispatch_charge_snapshot` and manage third-party costs with `ark_upsert_load_vendor_expenses`.
5. Generate PDFs with `ark_generate_rate_confirmation` (and `ark_generate_bill_of_lading` if needed), or omit `fileId` on `ark_send_rate_confirmation` to generate and send in one step.
6. **Confirm before calling `ark_send_rate_confirmation`** — summarize carrier, dispatch email, rate total, pickup/delivery dates, equipment, and delivery mode.
   - Omit `esign` for active dispatches (defaults to e-sign `true` on ARK and org mode on Highway); pass `esign: false` only when explicitly asked for a PDF-only copy. Cancelled/TONU dispatches and revisions of accepted rate confirmations always send as PDF attachments. `brokerEmail` is `Reply-To`, not a CC recipient.
   - On Highway HTTP `409`, inspect the exact error code before retrying (never assume update vs replace): retry `highway_ratecon_content_mode_mismatch` with `details.esign`, `highway_ratecon_update_required` with `updateTarget` (`details.updateTarget`), or `ratecon_replacement_required` with `replaceTarget` (`details.replaceTarget`).

## 3. Live Tracking & Stop Events

- For **internal ARK Tracking**, check readiness first with `ark_check_tracking_availability` (`dispatchId`; internal only). If the driver lacks an app account, find them via `ark_search_people` (`type: "driver"`) and — after explicit broker confirmation of driver SMS consent — invite with `ark_invite_driver_app` (`driverId`, `consentConfirmed: true`, `consentMethod`).
- Start, adjust, or stop tracking via `ark_start_tracking` (`dispatchId` required for `internal`; `trackStartDateTime` for MacroPoint), `ark_update_tracking`, and `ark_stop_tracking`. If `ark_stop_tracking` returns `committed: true` and `retry: "reconcile"`, check the exact session at the provider and, if still active with a returned `recoveryId`, submit a new stop with a fresh idempotency key plus `provider`, `trackingId`, and `recoveryId` (never target a replacement session).
- Read latest location from `ark_get_load` (`include: ["tracking"]`) or batch `ark_search_loads` (`include: ["tracking_summary"]`, `latestLocation`), and inspect full GPS ping history with `ark_list_load_locations`. Resolve conflicts via `ark_resolve_tracking_driver_conflict` or log check-calls via `ark_add_manual_dispatch_location`.
- Share per-load links via `ark_create_tracking_link` (confirm recipients before `ark_send_tracking_link_email` or `ark_send_load_location_notification`). For unauthenticated customer-wide tracking links, check `ark_get_customer_tracking_link`, create via `ark_create_customer_tracking_link`, and confirm before `ark_rotate_customer_tracking_link` or `ark_revoke_customer_tracking_link`.
- Dispatched movement statuses (`→ Origin`, `At Origin`, `→ Stop N`/`At Stop N`, `→ Destination`, `At Destination`, `Closeout`/`INCOMPLETE`) derive from current `sections.stops` `inTime`/`outTime` (which override historical stop activity). Record arrivals/departures with `ark_record_load_stop_event` and complete with `ark_mark_load_delivered`.

## 4. Exceptions & Holds

- Log broker context before or after dispatch with `ark_add_load_note` and coordinate concurrent edits with `ark_set_load_lock`.
- Handle fall-offs or breakdowns with `ark_repower_load`, `ark_mark_dispatch_tonu`, or `ark_cancel_dispatch`; pause carrier pay with `ark_create_pay_hold`; use `ark_override_load_status` only when explicitly instructed.

## Guardrails

- Always confirm with the user before sending external emails (`ark_send_rate_confirmation`, `ark_send_tracking_link_email`, `ark_send_load_location_notification`), rotating or revoking a customer tracking link, canceling a dispatch, repowering, marking TONU, or overriding status.
- Include load number, `customerReferenceNumber`, lane, carrier, and rate (or flag blank `customerPay`) in every dispatch/ratecon confirmation summary.
