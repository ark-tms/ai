---
name: lanes
description: Analyze freight lane pricing and history, source network and FMCSA carriers, find trucks empty nearby for backhauls or reloads, and check live market rates in ARK TMS.
---

# Freight Lanes & Market Rates Playbook

Use this playbook when pricing freight lanes, sourcing carriers for a lane or area, identifying backhauls/reloads from nearby emptying trucks, vetting FMCSA prospects, or looking up live external market rates.

## 1. Lane Pricing & History

- Start with `ark_get_lane`: pass `loadId` when sourcing for an existing load (auto-fills origin, destination, every accepted `equipmentTypes`, currency, and inferred freight `modes`), or pass `origin`, `destination`, `equipmentTypes`, and optional `modes`, `radiusMiles` (`50`/`100`/`150`), `months` (`3`/`6`/`12`), and `currency`.
- Two-end lookups return `priceSummary` (median pay, 33rd–67th range, $/mi, last paid, team revenue/margin), `ranThisLane` carriers, DNU-free `outreachEmails`, and `recentLoads`.
- **One-end searches:** Passing only `origin` or only `destination` searches carriers and recent loads around that area (plus `empty_trucks` when `origin` and `pickupAt` are given), with **no** `priceSummary`, `ranThisLane`, or `market_rates` — never quote a lane price from one end alone.
- Use `ark_get_lane` for brokered load history, org/FMCSA carrier sourcing, empty trucks, and live external market rates; reserve `ark_get_lane_insights` for spot-quote-only ZIP benchmarks and mobile-app drivers.

## 2. Network Carriers, FMCSA Prospects & Carrier History

- Request `include: ["network_carriers", "new_carriers"]` on `ark_get_lane` in the same call (`network_carriers` returns nearby org carriers plus active non-DNU carriers matching `modes` even with zero prior loads, excluding `ranThisLane`).
- **FMCSA equipment caveat:** `new_carriers` filters by equipment **only** on Reefer-only searches. For any other equipment type or mix, explicitly disclose that FMCSA prospects are not trailer-filtered and deep-vet only shortlisted carriers via `ark_get_lane_new_carrier` (check `registeredCargo`, `haulsFor`, live authority, insurance, OOS rate, top shippers, and inspections) or `ark_search_fmcsa_carriers`.
- Review an existing org carrier's past lanes with `ark_get_carrier` (`include: ["lane_history"]`).

## 3. Trucks Empty Nearby (Backhauls & Reloads)

- Pass `include: ["empty_trucks"]` on `ark_get_lane` with an Available `loadId`, or `origin` plus pickup-local `sectionOptions.empty_trucks.pickupAt` (e.g. `2026-12-17T08:00`). Candidates are trucks emptying within 100 miles and 72 hours before pickup opening (`modes` and `months` do not apply).
- Lead with backhauls (`isBackhaul: true`, ending within 100 miles of estimated home) before reloads, and state truck timing accurately:
  - Only `emptySource: "checked_out"` is actually empty. Any other `emptyAt` is an **expected** empty time (never "confirmed", even when `emptyConfirmed: true`) and already includes an hour to unload once the truck arrives and is taken at delivery.
  - When `emptyConfirmed: false` (`emptyAt` passed with no check-in or the delivery time is unconfirmed), say which and advise calling the carrier to confirm availability.

## 4. Live External Market Rates

- Omit `market_rates` unless the user explicitly asks for external market rates (integration-gated and billable). Supported on `ark_get_lane` (`include: ["market_rates"]`), Available loads via `ark_get_load` (`include: ["market_rates"]`), and spot quotes via `ark_get_spot_quote` (`include: ["market_rates"]`).
- Single-equipment providers (Triumph, Truckstop, DAT) price one type: on multi-equipment lanes pass `sectionOptions.market_rates.rateEquipmentType` and state which type was priced.
- Preserve **FreightWaves® SONAR®** attribution (including `®`), flag cached/stale timestamps, and disclose approximate equipment proxies (only `Dry Van`, `Reefer`, and `Flatbed` match exact; step decks/RGNs/open-decks proxy to `FLATBED`, other vans/straight trucks/`Power Only` to `VAN`, `Straight Truck Reefer` to `REEFER`, multi-equipment to the first type).

## Guardrails

- Never fan out `ark_get_lane_new_carrier` across an entire prospect list — deep-vet shortlisted carriers only, and preview onboarding before inviting.
- Never omit Do Not Use / Inactive warnings or include Do Not Use carriers in outreach lists.
- Always advise confirming live truck availability directly with the carrier before promising a backhaul or reload.
