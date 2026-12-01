---
name: billing-ar-ap
description: Manage customer invoicing, collections, factoring, carrier settlements, POD document reviews, pay holds, aging reports, and QuickBooks sync in ARK TMS.
---

# Billing, Receivables & Payables Playbook

Use this playbook for accounts receivable (invoicing, packets, collections, deposits, factoring), accounts payable (POD review, pay holds, carrier settlements, ACH/checks), and QuickBooks reconciliation.

## 1. Accounts Receivable (Customer Invoicing & Collections)

1. List open customer receivables with `ark_list_customer_payments`, deposit groups with `ark_list_customer_deposit_groups`, and overdue balances with `ark_list_aging_rows`.
2. Check remit options and billing terms with `ark_resolve_billing_ready_remit_options`, `ark_list_invoice_remit_profiles`, `ark_list_payment_terms`, and `ark_list_factoring_agreements`.
3. Stage delivered loads for billing with `ark_mark_customer_receivables_ready` and generate invoices with `ark_generate_customer_invoice`.
4. **Always preview before sending:**
   - Single packet: `ark_prepare_customer_invoice_packet` / `ark_create_customer_invoice_packet_preview` → confirm → `ark_send_customer_invoices`.
   - Batch invoicing: `ark_prepare_customer_invoice_batch` → confirm → `ark_send_customer_invoice_batch` (track with `ark_get_customer_invoice_batch_status`).
   - Collections & email retries: `ark_prepare_collection_reminder_batch` → confirm → `ark_send_collection_reminder_batch`; `ark_prepare_billing_email_retry` → confirm → `ark_retry_billing_email_delivery`.
5. For post-invoice adjustments, preview first with `ark_preview_ar_invoice_revision` before calling `ark_accept_ar_invoice_revision` (pass the exact `fingerprint` from the preview along with a `requestKey` and `reason`), and preview with `ark_preview_billing_financial_action` before `ark_issue_billing_credit`, `ark_issue_billing_supplement`, `ark_write_off_billing_balance`, or `ark_reopen_billing_obligation`.
6. For factoring, preview with `ark_preview_factoring_activity` / `ark_prepare_factoring_activity` before `ark_record_factoring_activity`.
7. Record incoming customer funds with `ark_record_customer_payments` or `ark_record_customer_deposit_group`.

## 2. Accounts Payable (PODs, Pay Holds & Carrier Settlements)

1. Triage document and pay bottlenecks using `ark_list_pod_review_queue`, `ark_list_pay_holds`, and `ark_list_carrier_payments`.
2. Inspect carrier paperwork with `ark_get_billing_document`, classify/analyze with `ark_classify_billing_document` / `ark_analyze_billing_document`, and record review outcomes with `ark_review_billing_document` or `ark_update_pod_review_status`.
3. Resolve cleared holds via `ark_resolve_pay_holds` and verify payee destinations via `ark_list_payment_destinations` and `ark_review_carrier_payment_details`.
4. Stage payables with `ark_mark_carrier_payments_ready` (and reconcile carrier invoice totals with `ark_apply_carrier_invoice_dispatch_pay` when needed).
5. Inspect settlement runs via `ark_list_carrier_settlements` and `ark_get_carrier_settlement`.
6. **Confirm amounts, payees, and payment method before executing money movement:** `ark_generate_carrier_ach_file`, `ark_issue_carrier_payment_check`, or `ark_record_carrier_payments`.

## 3. Accounting & QuickBooks Sync

- Check integration health with `ark_get_quickbooks_status` and inspect failed sync items with `ark_list_quickbooks_sync_jobs`.
- Retry individual failed sync jobs with `ark_retry_quickbooks_sync_job` after confirming the underlying mapping or data issue is resolved.

## Guardrails

- Money movement, credits, write-offs, factoring submissions, and customer billing emails require explicit user confirmation with exact invoice/load numbers, counterparty names, recipient emails, and dollar amounts.
- If a financial write tool is unavailable on the current session, inform the user that the action requires elevated billing/money-movement OAuth scopes and matching ARK permissions.
