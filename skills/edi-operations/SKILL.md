---
name: edi-operations
description: Triage incoming EDI 204 load tenders, accept or decline tenders, convert accepted tenders into loads, send EDI 214 shipment status updates, and manage trading partner connections in ARK TMS.
---

# EDI Operations Playbook

Use this playbook when handling incoming EDI 204 tenders, transmitting EDI 214 status updates, or reviewing trading partner connections.

## 1. Triage Incoming EDI 204 Tenders

1. List active tenders with `ark_list_edi_tenders` (omit `status` for the active queue of `received` and unlinked `accepted` tenders, or filter by `status: "received" | "accepted" | "rejected"`) and partner setups with `ark_list_edi_partner_connections`.
2. Summarize each pending tender clearly: trading partner, shipment/reference number, lane, pickup/delivery appointment windows and time zones, accepted equipment/requirements, mapped products (quantities, packaging, weights, stop assignments), tender notes/pay, and tendered rate.
3. Check for duplicate loads with `ark_search_loads` before accepting or building a load.
4. **Cancelled tender check:** When a partner cancels an EDI tender, the linked broker load remains in place, but cancelled tenders cannot be accepted or rejected (`ark_respond_to_edi_tender` returns `409 edi_tender_decision_conflict`) or used for EDI 214 status updates or EDI 210 invoicing. Check cancelled tender history in the ARK UI before booking or updating an open EDI load so carriers are not dispatched on a cancelled tender without customer confirmation.

## 2. Respond (EDI 990) & Build Loads

- **Confirm with the user before calling `ark_respond_to_edi_tender`** — specify tender ID, partner, lane, dates, rate, and `rejectReasonCode` (if declining). Check `outboundDispatchQueued` / `tenderResponseSkipped` in the response.
- Once accepted, create the ARK load with `ark_build_load_from_edi_tender` (resolve structured blockers via `customerId`, `teamId`, or `manualCustomerRate`), then verify stops, products, equipment, and rates with `ark_get_load`.
- **ARK UI-only EDI linking:** Link & Accept against an existing load (requires a visible load for the **same customer**, not deleted, and not linked to another active tender), reviewed full-load overrides, and relinking an already-accepted tender to a different load stay in the ARK UI (not available over MCP).

## 3. Send EDI 214 Status Updates

- Confirm the linked tender is still active and verify stop appointments, actual arrival/departure times (`inTime`/`outTime`), and live ETAs via `ark_get_load` (`sections.stops`; pass `include: ["stops", "tracking", "notes"]` if also checking tracking or notes). Record missing actuals with `ark_record_load_stop_event` first.
- **Confirm the status code, stop, timestamp, and load number before calling `ark_send_edi_status_update`.**

## 4. Partner Onboarding Requests

- Use `ark_list_edi_partner_connections` to check whether a shipper is already connected.
- To request a new EDI partner, gather partner name, ISA/GS identifiers (if known), transaction sets needed (`204`/`990`/`214`/`210`), and technical contact details, then confirm before calling `ark_request_edi_partner_connection`.

## Guardrails

- Never auto-accept or auto-decline an EDI 204 tender or transmit an EDI 214 update without explicit user confirmation.
- Double-check appointment dates, time zones, mapped products/equipment, and tendered linehaul/accessorial rates before accepting.
- Never book a carrier onto an EDI load whose tender has been cancelled without confirming with the customer first.
