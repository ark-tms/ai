---
name: spot-quoting
description: Manage spot quotes, inspect quote KPIs and lane benchmarks, publish load board postings, evaluate carrier bids, send customer quotes, and convert awarded quotes into loads in ARK TMS.
---

# Spot Quoting & Load Board Playbook

Use this playbook when pricing spot opportunities, soliciting and comparing carrier bids, posting to load boards, sending customer quotes, analyzing quote conversion, or building loads from awarded quotes.

## 1. Price, Create & Analyze Spot Quotes

1. List quotes with `ark_list_spot_quotes` (cursor-paginated, `compact: true` by default — carrier bids return in a sibling `data.bids[]` array matched by `spotLoadId` when `includeBids: true` or `fields` includes `bids.*`, not nested on `spotQuotes[]`) and inspect full details with `ark_get_spot_quote` (pass `include: ["market_rates"]` only when external market rates are asked and connected).
2. Pull spot-quote ZIP-pair benchmarks via `ark_get_lane_insights` before setting buy/sell targets; use `ark_get_lane` (see the `lanes` skill) for brokered lane history, org/FMCSA carrier sourcing, empty nearby trucks, or live external market rates.
3. Create or refine quotes with `ark_create_spot_quote`, `ark_update_spot_quote`, `ark_recalculate_spot_quote_miles`, and `ark_set_spot_quote_watch`. Pass every acceptable equipment type in `equipmentTypes`, trailer length in `equipmentLengthFt` (feet), and structured `requirements` (full replace on update).
4. Review funnel KPIs, period `series`, `topLanes`, `topCustomers`, `topUsers`, `declineReasons`, and response-time medians with `ark_get_spot_quote_report`.

## 2. Source Carrier Capacity & Bids

- Preview load-board postings with `ark_get_load_board_posting_preview` and inspect posting state/rate limits with `ark_list_load_board_postings` (note: this tracks posting state only and does not return external Highway TFX offers).
- **Confirm before publishing or removing external postings** (`ark_publish_load_board_postings`, `ark_remove_load_board_postings`) or emailing carrier invitations (`ark_send_spot_quote_invitations`).
- Record and maintain spot-quote carrier bids via `ark_create_spot_quote_bid`, `ark_update_spot_quote_bid`, and `ark_set_spot_quote_bid_hold` — capture the carrier's offered `equipmentType` when known (it carries into dispatch after award; omit when unknown).
- For existing loads, review bids across loads in one call with `ark_list_load_bids` (or single-load `ark_get_load` with `include: ["bids"]`), and record or reject manual offers with `ark_create_manual_load_bid` / `ark_reject_load_bid`.

## 3. Compare Bids, Quote Customer & Award

- Present carrier bids side-by-side with lane mileage (mark missing mileage unknown — never substitute historical averages or deadhead), carrier buy, customer sell, gross margin ($ and % = `100 × (sell − buy) / sell`), and equipment/availability notes.
- **Confirm recipient and sell price before calling `ark_send_spot_quote_customer_quote`.**
- Record customer decisions with `ark_accept_spot_quote_customer_quote` or `ark_reject_spot_quote_customer_quote`.
- **Confirm with the user before calling `ark_award_spot_quote_bid`, `ark_reject_spot_quote_bid`, `ark_cancel_spot_quote`, or `ark_update_spot_quote_status` (lost/reopen).**
- Once awarded, convert the quote into a live load with `ark_build_load_from_spot_quote`.

## Guardrails

- Always show buy rate, sell rate, gross margin ($ and %), and lane mileage when recommending a quote or bid award; preserve **FreightWaves® SONAR®** attribution when citing live SONAR rates.
- Never publish to a load board, invite carriers, send a customer quote, or award a bid without explicit user confirmation.
