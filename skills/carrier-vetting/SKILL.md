---
name: carrier-vetting
description: Vet carriers by DOT/MC number, review safety records, lane history, freight modes, and compliance documents, manage unified carrier onboarding invitations, and coordinate onboarding approvals in ARK TMS.
---

# Carrier Vetting & Onboarding Playbook

Use this playbook when qualifying a carrier before dispatch, checking compliance or safety records, managing freight modes, sending an onboarding invite, or approving/rejecting onboarding packets.

## 1. Search, Vetting & Activity

1. Look up existing carriers with `ark_search_carriers` (name, DOT, MC, SCAC, `modes`, or `active`; pass `active: false` with `include: ["safety"]` to audit inactive or pending carriers) and search public FMCSA records with `ark_search_fmcsa_carriers` (by name, USDOT, or MC/MX/FF docket).
2. Fetch profile and vetting details with `ark_get_carrier` — returns freight `modes`, addresses, dispatchers, drivers, payment terms, factoring company (`factoringCompanyId` → `ark_search_factoring_companies`), lifecycle state (`needsReview`, `onboardingSource`, `activeStateOwner`, `activeStateReason`), and ARK insurance/authority. Pass `include` for `risk_card`, `authority`, `insurance`, `onboarding` (defaults to `detail: "summary"`; use `sectionOptions.onboarding` for `detail: "full"` or specific `parts`), `review_metrics`, `reviews`, `files`, `verified_dispatch_emails` (when MyCarrierPortal is enabled), and `lane_history`.
3. Use `ark_get_carrier_activity` for ARK profile/status/compliance/onboarding change history, and `ark_list_carrier_safety_records` (`dataset: "inspections" | "crashes" | "fleet" | "history"`) for FMCSA records.
4. Download stored compliance files via `ark_get_carrier_file_download_url`; upload carrier files via `ark_upload_carrier_file` (1-step base64 up to 2.5 MiB) or, for larger files with HTTP/shell upload access, `ark_prepare_carrier_file_upload` → HTTP `PUT` to `signedUrl` → `ark_finalize_carrier_file_upload`.
5. Summarize risk indicators clearly: authority status, insurance coverage/expiration, safety rating or out-of-service indicators, active/DNU state, and internal review history.

## 2. Unified Carrier Onboarding & Invites

- Review open invites with `ark_list_carrier_invites`.
- Always preview first with `ark_preview_carrier_onboarding` — it routes through the org's active integration (Highway, RMIS, MyCarrierPortal, or ARK self-service) and checks DNU and already-onboarded state (also call `ark_get_rmis_registration_steps` when RMIS needs registration step selection).
- If the carrier is already onboarded in an external provider, refresh via `ark_sync_carrier_provider_profile`; otherwise send the invite with `ark_invite_carrier_onboarding` (manage pending self-service invites with `ark_resend_carrier_invite` / `ark_cancel_carrier_invite`; import contacts via `ark_import_carrier_onboarding_contact`).
- Self-service onboarding supports US, Canadian, and Mexican carriers via `domicileCountry` (`USA` | `CAN` | `MEX`) and `operatingCountries` — Canada-only and Mexico-only carriers do not require a USDOT number.

## 3. Profile Updates, Modes, Reviews & Approvals

- Create or update directory records via `ark_create_carrier` / `ark_update_carrier` (supports `modes`), update freight modes directly with `ark_set_carrier_modes` (**full replacement** — include existing modes when adding new ones), and log post-load feedback via `ark_create_carrier_review`.
- **`ark_update_carrier` cannot toggle `active` or `doNotUse`.** Use `ark_approve_carrier_onboarding` (requires `carriers:approve` and approver permissions; activates carriers pending onboarding review across self-service, Highway, RMIS, or MyCarrierPortal, and refuses `doNotUse`) or `ark_reject_carrier_onboarding` (self-service rejection -> marks `doNotUse`). For manual activation or DNU changes outside pending onboarding review, direct the user to Edit Carrier in the ARK UI.

## Guardrails

- Never recommend dispatching a carrier flagged `doNotUse`, inactive, or missing verified authority/insurance without calling out the risk prominently.
- Always present the complete safety and document summary before asking the user to approve or reject onboarding.
- Always confirm before emailing onboarding invitations, approving or rejecting onboarding, or modifying factoring/payment details.
