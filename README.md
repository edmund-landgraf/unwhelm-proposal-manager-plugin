# Unwhelm Proposal Manager plugin

Grok Build / Cursor plugin for the Unwhelm Proposal Manager. It connects proposal agents to the hosted Unwhelm MCP server and adds two focused skills for RFP-to-proposal work and review-to-acceptance workflows.

## What is included

- `.cursor-plugin/plugin.json` — Grok Build plugin manifest.
- `mcp.json` — Streamable HTTP connection to `https://mcp.unwhelm.net/mcp`.
- `skills/rfp-to-proposal/` — bounded RFP ingestion, requirement extraction, compliance mapping, and proposal authoring guidance.
- `skills/proposal-review-and-acceptance/` — readiness, commercial policy, review, export, and acceptance gates.
- `logo.svg` and `LICENSE`.

## Authentication

The production MCP endpoint accepts a bearer token in the `Authorization` header. Its protected-resource metadata advertises `https://unwhelm.net` as the authorization server and supports header bearer authentication. Grok Build / Cursor should therefore use its normal remote-MCP OAuth discovery and sign-in flow when connecting this plugin.

No token, OAuth client secret, or credential is stored in this repository. If a host requires a manually supplied bearer token instead of OAuth, configure that host locally; do not add the value to `mcp.json` or commit it. A future rebrand should change the endpoint and identity metadata together, while keeping tenant-specific credentials outside the repository.

## Verified Unwhelm tools

The skills reference only tools verified in `unwh-mcp/src/createServer.ts`:

- Discovery: `search`, `fetch`, `unw_list_tools`, `unw_get_service_info`
- Proposal setup: `unw_create_proposal`, `unw_list_proposals`, `unw_ingest_rfp`, `unw_fetch_proposal_document`, `unw_analyze_rfp_requirements`, `unw_extract_rfp_requirements`, `unw_add_proposal_section`, `unw_add_requirement_evidence`, `unw_create_compliance_matrix`, `unw_agree_part`
- Review and validation: `unw_validate_proposal_readiness`, `unw_validate_commercial_policy`, `unw_submit_proposal_for_review`, `unw_list_review_feedback`, `unw_add_review_comment`, `unw_add_review_flag`
- Export and acceptance: `unw_apply_export_template`, `unw_verify_proposal_readback`, `unw_preview_commitment`, `unw_accept_proposal`

The live server may expose additional tools, and scope-based filtering can hide tools from a token. Use `unw_list_tools` to inspect the connected server rather than assuming a tool is available.

## Install locally

1. Open the plugin directory in Grok Build / Cursor, or install it from its public Git repository after publication.
2. Enable the `unwhelm` MCP server.
3. Complete the OAuth sign-in prompt if the host presents one.
4. Start a new agent chat and ask it to use the Unwhelm Proposal Manager.

## Testing

After installing the local plugin and completing OAuth sign-in, try these prompts in a new agent chat:

1. `Use rfp-to-proposal to turn the attached RFP into a requirements trace, suggest the right proposal sections, and ask me before saving anything to Unwhelm.`
2. `Use proposal-review-and-acceptance to check proposal <proposal-id> for readiness and commercial policy, show me what is missing, and do not submit, export, or accept it without my explicit confirmation.`

OAuth sign-in is handled by the host's remote-MCP connection flow. The server publishes protected-resource metadata that points to `https://unwhelm.net` as the authorization server; the host completes sign-in and supplies the resulting bearer token in the MCP `Authorization` header. No password, token, or OAuth secret belongs in this repository.

## Rebranding for Orbit

Keep the workflow skills modular. A future Orbit clone should update the manifest identity, logo, README language, and MCP endpoint, then re-verify the Orbit server's authentication and tool catalogue before changing any tool references.

## Source verification

This package was built against the local Unwhelm MCP implementation and configuration:

- `unwh-mcp/src/http.ts`
- `unwh-mcp/src/createServer.ts`
- `.env.example`

The endpoint and OAuth metadata should be rechecked whenever the production deployment changes.
