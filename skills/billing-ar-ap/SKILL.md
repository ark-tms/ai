---
name: billing-ar-ap
description: Manage customer invoicing, payment fees, partial receipts, collections, connected factoring providers, carrier settlements, POD reviews, pay holds, aging/cash-flow reports, and QuickBooks sync or payment linking in ARK TMS.
---

# Billing, Receivables & Payables Playbook

Use this playbook for accounts receivable (invoicing, packets, collections, receipts, factoring), accounts payable (POD review, pay holds, carrier settlements, ACH/checks), and QuickBooks reconciliation.

## 1. Accounts Receivable (Invoicing, Fees & Receipts)

1. Triage open AR with `ark_get_aging_report` (`detailLimit: 0` for org-wide totals), `ark_list_aging_rows` (row detail), `ark_list_customer_payments` (`overdueOnly: true` for past-due, batch `loadIds`), `ark_list_customer_deposit_groups`, `ark_get_cash_flow_report`, and `ark_get_billing_changes_report` (`timing: "after_invoicing"` for post-invoice rate/margin audits).
2. Check remit options and terms with `ark_resolve_billing_ready_remit_options`, `ark_list_invoice_remit_profiles`, `ark_list_payment_terms`, and `ark_list_factoring_agreements`. Stage delivered loads with `ark_mark_customer_receivables_ready` and generate invoices with `ark_generate_customer_invoice`.
3. **Always preview before sending** (carrier rate confirmations and `Signed Document` files can never be included in customer billing packets):
   - Single packet: `ark_prepare_customer_invoice_packet` / `ark_create_customer_invoice_packet_preview` → confirm → `ark_send_customer_invoices`.
   - Batch invoicing: `ark_prepare_customer_invoice_batch` → confirm → `ark_send_customer_invoice_batch` (track with `ark_get_customer_invoice_batch_status`).
   - Collections & email retries: `ark_prepare_collection_reminder_batch` → confirm → `ark_send_collection_reminder_batch`; `ark_prepare_billing_email_retry` → confirm → `ark_retry_billing_email_delivery`.
4. Preview post-invoice adjustments with `ark_preview_ar_invoice_revision` before `ark_accept_ar_invoice_revision` (`fingerprint`, `requestKey`, `reason`), and `ark_preview_billing_financial_action` before `ark_issue_billing_credit`, `ark_issue_billing_supplement`, `ark_write_off_billing_balance`, or `ark_reopen_billing_obligation`.
5. **Receipts & payment fees:** Configure customer payment-agent defaults via `ark_update_customer` (`paymentFeePerInvoice`, `paymentFeePercent`). Full-balance `ark_record_customer_payments` auto-splits cash (`paymentAmount`) and expected fee (`paymentFee`, counting any negative `Fee` charge to avoid double deduction); pass `paymentAmounts` for partial receipts (no fee added on partial entries; custom/waived fee overrides stay in Billing's Record receipt UI). Use `ark_record_customer_deposit_group` to record a customer deposit with its receipt allocations.
6. For manual factoring (without a connected provider), preview with `ark_preview_factoring_activity` / `ark_prepare_factoring_activity` before `ark_record_factoring_activity`.

## 2. Connected Factoring Providers (e.g., Denim)

*(Distinct from carrier factoring companies and manual factoring; these tools appear only when connected.)*

1. Inspect and manage connections/parties with `ark_list_factoring_provider_connections`, `ark_update_factoring_provider_connection`, `ark_list_factoring_provider_parties`, and `ark_match_factoring_provider_party` (creating a new customer with credit underwriting stays in Settings/Billing or REST).
2. Always preview with `ark_preview_factoring_provider_send` before confirming `ark_send_to_factoring_provider` (passing preview `fingerprint`s), or switch Ready invoices to direct billing via `ark_bill_factored_receivables_directly`.
3. Track sent exchanges, money records, and payout reviews with `ark_list_factoring_provider_funding`; act on exchanges with `ark_manage_factoring_provider_exchange` and confirm/dismiss/reverse money records with `ark_resolve_factoring_provider_fact`.

## 3. Accounts Payable (PODs, Pay Holds & Carrier Settlements)

1. Triage bottlenecks with `ark_list_pod_review_queue`, `ark_list_pay_holds`, and `ark_list_carrier_payments` (`overdueOnly: true`, batch `loadIds`).
2. **Never pay carrier bills held by a factoring provider (`factoringProvider.heldByProvider: true`) in ARK** until settled by the provider or returned to ARK via `ark_manage_factoring_provider_exchange`.
3. Inspect and review paperwork with `ark_get_billing_document`, `ark_classify_billing_document`, `ark_analyze_billing_document`, `ark_review_billing_document`, and `ark_update_pod_review_status`. Note `ark_review_billing_document` and `ark_analyze_billing_document` require `receivables:write` for customer documents and `payables:write` for carrier documents.
4. Resolve cleared holds via `ark_resolve_pay_holds`, verify payees via `ark_list_payment_destinations` / `ark_review_carrier_payment_details`, stage payables via `ark_mark_carrier_payments_ready` (and `ark_apply_carrier_invoice_dispatch_pay` when reconciling carrier invoices), and inspect runs via `ark_list_carrier_settlements` / `ark_get_carrier_settlement`.
5. **Confirm amounts, payees, and payment method before executing money movement:** `ark_generate_carrier_ach_file`, `ark_issue_carrier_payment_check`, or `ark_record_carrier_payments`.

## 4. Accounting & QuickBooks Sync

- Check health with `ark_get_quickbooks_status` and inspect failed jobs with `ark_list_quickbooks_sync_jobs` (pass `includeItems: true` for per-item errors and `affectedRecords`). Retry ordinary retryable jobs with `ark_retry_quickbooks_sync_job`.
- **Link a receipt to an existing QuickBooks payment** (when QuickBooks already shows the invoices paid):
  1. Confirm QuickBooks shows a **$0 balance** on every covered invoice before recording in ARK (otherwise syncing creates a second payment in QuickBooks).
  2. If not yet recorded in ARK, record all invoices covered by that QuickBooks payment in **one** `ark_record_customer_payments` call (using `paymentAmounts` for partial ones).
  3. Find the failed sync job via `ark_list_quickbooks_sync_jobs({ includeItems: true })`, preview candidates with `ark_preview_quickbooks_payment_link` (only `blocker: null` is linkable), then confirm and call `ark_link_quickbooks_payment` (**irreversible** — never delete the QuickBooks payment or blind-retry).
- Keep QuickBooks **Automatically apply credits** OFF when using customer payment fees so QuickBooks does not auto-apply fee credit memos against other invoices.

## Guardrails

- Money movement, credits, write-offs, factoring submissions, QuickBooks payment links, and customer billing emails require explicit user confirmation with exact invoice/load numbers, counterparty names, recipient emails, and dollar amounts.
- If a financial write tool is unavailable on the current session, inform the user that the action requires elevated billing/money-movement OAuth scopes and matching ARK permissions.
