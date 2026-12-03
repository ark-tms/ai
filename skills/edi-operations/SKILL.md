---
name: edi-operations
description: Triage incoming EDI 204 load tenders, accept or decline tenders, convert accepted tenders into loads, send EDI 214 shipment status updates, and manage trading partner connections in ARK TMS.
---

# EDI Operations Playbook

Use this playbook when handling incoming EDI 204 tenders, transmitting EDI 214 status updates, or reviewing trading partner connections.

## 1. Triage Incoming EDI 204 Tenders

1. List open tenders with `ark_list_edi_tenders` and active partner setups with `ark_list_edi_partner_connections`.
2. Summarize each pending tender clearly: trading partner, shipment/reference number, origin and destination, pickup/delivery appointment windows, equipment requirements, weight/commodity, and tendered rate.
3. Check for duplicate loads with `ark_search_loads` before accepting or building a load.

## 2. Respond & Build Loads

- **Confirm with the user before calling `ark_respond_to_edi_tender`** (EDI 990 accept or decline) — specify tender ID, partner, lane, dates, rate, and decline reason (if declining).
- Once accepted, create the corresponding ARK load with `ark_build_load_from_edi_tender` and inspect the created load and its stops via `ark_get_load`.

## 3. Send EDI 214 Status Updates

- Verify the latest load stop appointments, actuals, and live ETAs via `ark_get_load` (stops are returned in `sections.stops`; pass `include: ["tracking", "notes"]` if you also need tracking session status or dispatch notes), and record missing stop arrival/departure times with `ark_record_load_stop_event` if needed.
- **Confirm the status code, stop, timestamp, and load number before calling `ark_send_edi_status_update`.**

## 4. Partner Onboarding Requests

- Use `ark_list_edi_partner_connections` to check whether a shipper is already connected.
- When the user wants to set up a new EDI partner, gather partner name, ISA/GS identifiers (if known), transaction sets needed (204/990/214/210), and technical contact details, then confirm before calling `ark_request_edi_partner_connection`.

## Guardrails

- Never auto-accept or auto-decline an EDI 204 tender or transmit an EDI 214 update without explicit user confirmation.
- Double-check appointment dates, time zones, and tendered linehaul/accessorial rates before accepting.
