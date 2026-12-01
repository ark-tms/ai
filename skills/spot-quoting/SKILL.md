---
name: spot-quoting
description: Manage spot quotes, inspect historical lane rate insights, publish load board postings, evaluate carrier bids, send customer quotes, and convert awarded quotes into loads in ARK TMS.
---

# Spot Quoting & Load Board Playbook

Use this playbook when pricing lanes, soliciting carrier bids, posting to load boards, sending customer quotes, or building loads from awarded spot quotes.

## 1. Price & Create the Spot Quote

1. Review open opportunities with `ark_list_spot_quotes` and full quote details with `ark_get_spot_quote`.
2. Pull historical rate benchmarks for the origin/destination lane using `ark_get_lane_insights` before recommending buy or sell targets.
3. Create or refine the quote using `ark_create_spot_quote`, `ark_update_spot_quote`, `ark_recalculate_spot_quote_miles`, and `ark_set_spot_quote_watch`.

## 2. Source Carrier Capacity & Bids

- Preview load board postings first with `ark_get_load_board_posting_preview` and inspect active postings with `ark_list_load_board_postings`.
- **Confirm before publishing or removing external postings** (`ark_publish_load_board_postings`, `ark_remove_load_board_postings`) or emailing carrier invitations (`ark_send_spot_quote_invitations`).
- Record and maintain incoming carrier quotes with `ark_create_spot_quote_bid`, `ark_update_spot_quote_bid`, and `ark_set_spot_quote_bid_hold` (or `ark_create_manual_load_bid` / `ark_reject_load_bid` on existing loads).

## 3. Compare Bids, Quote Customer & Award

- Present carrier bids side-by-side with carrier name, total bid, rate per mile, transit/availability notes, and gross margin against the target customer rate.
- **Confirm recipient and sell price before calling `ark_send_spot_quote_customer_quote`.**
- Record customer decisions using `ark_accept_spot_quote_customer_quote` or `ark_reject_spot_quote_customer_quote`.
- **Confirm with the user before calling `ark_award_spot_quote_bid`, `ark_reject_spot_quote_bid`, `ark_cancel_spot_quote`, or `ark_update_spot_quote_status` (lost/reopen).**
- Once awarded, convert the quote cleanly into a live load with `ark_build_load_from_spot_quote`.

## Guardrails

- Always show buy rate, sell rate, gross margin ($ and %), and lane mileage when recommending a quote or bid award.
- Never publish to a load board, invite carriers, send a customer quote, or award a bid without explicit user confirmation.
