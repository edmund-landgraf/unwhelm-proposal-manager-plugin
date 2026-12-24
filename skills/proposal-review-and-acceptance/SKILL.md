---
name: proposal-review-and-acceptance
description: Prepare an Unwhelm proposal for staff review, validate commercial policy, export the approved document, and accept it only after explicit authorization. Use when a proposal is nearing submission, approval, export, or contract creation.
---

# Proposal review and acceptance

Treat review, export, and acceptance as separate gates. Read the current state before each gate and make the externally consequential step explicit.

## Review gate

1. Read the proposal and its sections with the verified Unwhelm read tools, then call `unw_validate_proposal_readiness` with `proposalId`.
2. Call `unw_validate_commercial_policy` with `proposalId` and, when supplied by the operator, `pricingModelId`, `minimumMarginPercent`, and `maximumDiscountPercent`. This checks policy; it does not approve the price.
3. If the client has questions or unresolved scope, use `unw_add_review_comment` with `proposalId`, `body`, `type`, and optional `visibility`, `targetKind`, `targetId`, or `parentId`. Use `unw_add_review_flag` only for a real unbounded item.
4. Submit with `unw_submit_proposal_for_review` using `proposalId`. Use `unw_list_review_feedback` to inspect comments, flags, stages, and the approval chain.

## Export gate

1. Confirm the proposal is approved and locked before exporting.
2. Use `unw_apply_export_template` with `action`, `proposalId`, `templateId`, and `format` for an application. `format` is `pdf` or `docx`.
3. Template creation or approval is staff-only. The verified optional fields are `name`, `companyName`, `productName`, `website`, `headerText`, `legalFooter`, and `fontFamily`; supported fonts are `source-sans`, `georgia`, and `calibri`.
4. Call `unw_verify_proposal_readback` with `proposalId` after material writes or export preparation. Report the returned download path rather than pretending the file was inlined.

## Acceptance gate

1. Call `unw_preview_commitment` with `proposalId` and show the contract and first-invoice preview.
2. Ask for explicit authorization before calling `unw_accept_proposal` with `proposalId` and optional `terms`.
3. Explain that acceptance creates a contract and first invoice according to the proposal snapshot and catalog rule. Repeating acceptance is idempotent, but do not use that as a substitute for confirmation.

## Guardrails

- `unw_validate_commercial_policy` is a check, not price approval.
- `unw_validate_proposal_readiness` is a readiness check, not staff approval.
- `unw_accept_proposal` is a commit action. Never call it from an implied request or a draft conversation.
- Use only tool names exposed by the connected server. If the server version differs, call `unw_list_tools` and adapt to its live definitions.
