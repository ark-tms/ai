---
name: carrier-vetting
description: Vet carriers by DOT/MC number, review safety records and compliance documents, manage carrier onboarding invitations, and coordinate onboarding approvals in ARK TMS.
---

# Carrier Vetting & Onboarding Playbook

Use this playbook when qualifying a carrier before dispatch, checking compliance or safety records, sending an onboarding invite, or approving/rejecting onboarding packets.

## 1. Search & Vetting Checks

1. Look up the carrier with `ark_search_carriers` (using company name, `dotNumber`, `mcNumber`, or SCAC).
2. Fetch profile and vetting details with `ark_get_carrier` — by default it returns full ARK profile linkages (primary and billing addresses, dispatchers, drivers, payment terms, factoring company, and ARK insurance/authority); pass `include` for external compliance and vetting sections (for example `include: ["risk_card", "authority", "insurance", "onboarding", "review_metrics", "verified_dispatch_emails"]`; also supports `reviews` and `files`).
3. Check whether the carrier is active, flagged do-not-use, or linked to a factoring company (`factoringCompanyId` — look up factoring profiles via `ark_search_factoring_companies`).
4. Pull FMCSA safety and history records using `ark_list_carrier_safety_records` with the required `dataset` parameter (`"inspections"`, `"crashes"`, `"fleet"`, or `"history"`). Inspect stored compliance files with `ark_get_carrier_file_download_url`, and upload carrier documents with `ark_upload_carrier_file` (1-step base64 upload up to 2.5 MiB) or, for larger files when HTTP/shell upload access is available, `ark_prepare_carrier_file_upload` → HTTP `PUT` to `signedUrl` → `ark_finalize_carrier_file_upload`.
5. Summarize key risk indicators clearly: authority status, insurance coverage/expiration, safety rating or out-of-service indicators, and internal review history.

## 2. Carrier Onboarding & Invites

- Review open invites with `ark_list_carrier_invites`.
- Preview before sending:
  - Direct ARK invite: `ark_preview_carrier_invite` before `ark_create_carrier_invite` (or `ark_resend_carrier_invite` / `ark_cancel_carrier_invite`).
  - Provider-backed onboarding (such as RMIS/Highway): `ark_preview_carrier_provider_onboarding` and `ark_get_rmis_registration_steps` before `ark_invite_carrier_provider_onboarding`.
- Refresh external compliance data with `ark_sync_carrier_provider_profile` or import contacts via `ark_import_carrier_onboarding_contact`.

## 3. Profile Updates, Reviews & Approval Decisions

- Add or update carrier directory records via `ark_create_carrier` / `ark_update_carrier` and log post-load feedback via `ark_create_carrier_review`.
- **Approving or rejecting carrier onboarding (`ark_approve_carrier_onboarding`, `ark_reject_carrier_onboarding`) requires elevated permissions/scopes and explicit user confirmation.** Always present the complete safety and document summary before asking the user to approve or reject.

## Guardrails

- Never recommend dispatching a carrier flagged `doNotUse`, inactive, or missing verified authority/insurance without calling out the risk prominently.
- Always confirm before emailing onboarding invitations, approving or rejecting onboarding, or modifying factoring/payment details.
