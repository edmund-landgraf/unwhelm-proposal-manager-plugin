---
name: rfp-to-proposal
description: Turn an RFP or source document into a bounded Unwhelm proposal with traceable requirements, sections, pricing, and client agreements. Use when creating or updating a proposal from an RFP, questionnaire, or discovery conversation.
---

# RFP to proposal

Use the Unwhelm MCP tools to move from source material to an explicit, reviewable proposal. Keep the conversation as the working draft until the client agrees to save a proposal.

## Workflow

1. If there is no saved proposal, collect title, engagement kind, scope, timeline, and pricing. Ask for agreement before calling `unw_create_proposal`.
2. If an RFP file or text is available, call `unw_ingest_rfp` with `proposalId`, `fileName`, `mimeType` when known, and `content`. For a public HTTPS document, `unw_fetch_proposal_document` accepts `proposalId`, `filename`, and `sourceUrl`.
3. Call `unw_analyze_rfp_requirements` with `proposalId` and either `sourceDocumentId` or `content`. Treat its output as proposed analysis; it does not approve anything.
4. Persist confirmed requirements with `unw_extract_rfp_requirements` using `proposalId`, optional `sourceDocumentId`, and `requirements`. Each requirement can contain `text`, `requirementType`, `sourceReference`, `mandatory`, `confidence`, `ownerId`, and `dueAt`.
5. Add library sections with `unw_add_proposal_section` using `proposalId` and `nodeKey`. Do not put price or hours in a narrative section.
6. Use `unw_add_requirement_evidence` and `unw_create_compliance_matrix` to connect requirements to sections and evidence. A mapping is not a human sign-off.
7. Draft or update narrative with the verified proposal editing tools. Use `unw_agree_part` with `proposalId`, `nodeKey`, and optional `state` (`agreed`, `drafted`, or `open`) only when the client has actually settled that part.
8. Before handoff, call `unw_validate_proposal_readiness` with `proposalId`. Resolve missing requirements, blocked tasks, pricing approval, or go/no-go issues before submission.
9. Submit with `unw_submit_proposal_for_review` using `proposalId`. After any write, call `unw_verify_proposal_readback` with `proposalId` when the workflow needs a consistency check.

## Guardrails

- Never invent tool names or fields. If a needed operation is not available, say so and use `unw_list_tools` to inspect the live catalogue.
- Never call `unw_create_proposal` before the client agrees to save it in Unwhelm.
- Never claim that analysis, a compliance mapping, or a readiness check is approval.
- Do not set price or hours through `unw_agree_part` or narrative section text.
- Keep source references and requirement wording intact so a reviewer can trace claims back to the RFP.
