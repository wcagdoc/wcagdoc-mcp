# WCAGDoc Studio MCP Manifest Package (`com.wcagdoc/wcagdoc`)

MIT-licensed, **zero-dependency pure manifest package** distributing the remote Streamable HTTP MCP server for **WCAGDoc Studio** (`https://wcagdoc.com/mcp`, v3.7.0) across four AI distribution channels simultaneously:

| Channel | Manifest File | Target Ecosystem |
| --- | --- | --- |
| Official MCP Registry | [`server.json`](./server.json) | `com.wcagdoc/wcagdoc` (`streamable-http`) |
| Claude Code Marketplace | [`.claude-plugin/plugin.json`](./.claude-plugin/plugin.json), [`.claude-plugin/marketplace.json`](./.claude-plugin/marketplace.json) | Claude Code CLI & Plugin Marketplace |
| Gemini CLI Extensions | [`gemini-extension.json`](./gemini-extension.json) | Gemini CLI (`httpUrl` + `WCAGDOC_API_KEY`) |
| Glama MCP Directory | [`glama.json`](./glama.json) | Glama verification & volatile-RAM ZDR metadata |
| Agent Auto-Install Guide | [`llms-install.md`](./llms-install.md) | Claude Desktop, Claude Code, Cursor, Windsurf, VS Code, Gemini CLI |

This package contains **zero backend secrets**, **zero third-party runtime dependencies**, and **zero AGPL code** (`HC-01`).

## The 8 MCP Tools

| Tool | Purpose | Mutating |
| --- | --- | --- |
| `xray_diagnose_pdf` | Run a free, immediate-shred 4-Gate Fake-Green PDF diagnostic (auto-samples first 15 pages on >15p PDFs). | No |
| `remediate_pdf` | Submit a PDF for 4-Gate PDF/UA-1 & WCAG 2.2 AA remediation under `EU_BFSG_EAA_2025`, `FR_RGAA_4_1`, `US_ADA_TITLE_II_2026`, `PAC_2026_STRICT`, or `HIGHER_ED_LMS_FAST`. | Yes |
| `get_job_status` | Poll job status (`QUEUED`, `PERCEIVING`, `COMPILING`, `DRAFT_READY`, `BLOCKED_FIREWALL`, `FAILED`, `SHREDDED`) and 4-Gate telemetry. | No |
| `export_lms_html` | Export a clean WCAG 2.2 AA HTML5 fragment (`<article class="p4a-lms-doc">`) for Canvas, Blackboard, or Moodle. | No |
| `batch_submit` | Submit multiple PDFs as an atomic batch with deterministic `Idempotency-Key` protection. | Yes |
| `batch_status` | Poll batch status and per-item 4-Gate summaries for `bundle.zip` and `summary.csv`. | No |
| `shred_job_zdr` | Immediately overwrite, fsync, unlink, and RAM-evict ephemeral volatile-RAM `tmpfs` files (0 Bytes stored) and return a signed HMAC-SHA256 `p4a-zdr-shred-v1` receipt. | Destructive |
| `get_account_balance` | Inspect `plan_id`, `total_available_pages`, credit `buckets`, `overage`, `effective_available_with_overage`, and `sandbox_test_mode`. | No |

## Zero-Credit Sandbox Testing (`p4a_test_`) vs Production (`p4a_live_`)

Set `WCAGDOC_API_KEY` in your local environment or MCP client configuration:

- **`p4a_test_...` (CI & Agent Sandbox Key):** Activates `sandbox_test_mode: true` on `get_account_balance` and exercises the full MCP tool pipeline without deducting live page credits. Ideal for automated agent evaluation, CI pipelines, and integration smoke tests.
- **`p4a_live_...` (Production Organization Key):** Debits your organization's page credits on Track 1 Machine-Verified Draft release.

## Volatile-RAM Zero-Data-Retention & Residency Model (`HC-02`)

- **Hosted Cloud Infrastructure:** Traffic is fronted by **Cloudflare Global Edge (TLS 1.3)** with transient document compute on **US-West Cloud Compute** in volatile RAM `tmpfs` only (**0 Bytes stored on disk**, `<= 30 min` cryptographic overwrite-shred, internal-only `internal: true` worker network, zero third-party LLM egress, and zero arbitrary outbound MCP webhooks).
- **Cross-Border & Data-Residency Responsibility:** Hosted Cloud is scoped for **public and non-restricted documents**; the Customer bears sole responsibility for cross-border transfer and data-residency compliance (our GDPR Art. 28 DPA includes EU SCCs & UK IDTA fallback). Organizations with strict domestic or EU/UK-only data-residency mandates should deploy **Self-Hosted Customer-VPC Docker**.
- **Cryptographic Shred Proof:** Call `shred_job_zdr` immediately after downloading remediated artifacts to obtain a tamper-evident **HMAC-SHA256 `p4a-zdr-shred-v1`** cryptographic destruction receipt for GDPR/ISO compliance logs.

## Track 2 Human Attestation Legal Boundary (`HC-03`)

WCAGDoc Studio enforces a strict two-track legal separation:

- **Track 1 — Machine-Verified Draft (`DRAFT_READY` / `MACHINE_VERIFIED_DRAFT`):** Produced automatically by the 4-Gate engine and accessible via MCP, REST API, and SDKs.
- **Track 2 — Human-Attested Compliant (`ATTESTED_READY` / `HUMAN_ATTESTED_COMPLIANT`):** Requires a verified human accessibility specialist to review semantic Matterhorn checkpoints (such as alt-text accuracy, logical heading hierarchy, and reading order) and cryptographically sign with TOCTOU SHA-256 locks.

**AI agents and automated MCP workflows NEVER sign Track 2 legal attestations.** There is intentionally no `attest` tool exposed on the MCP server.

## Quick Setup

See [`llms-install.md`](./llms-install.md) for copy-paste configuration blocks for Claude Desktop, Claude Code, Cursor, Windsurf, VS Code, and Gemini CLI, or visit [https://wcagdoc.com/api/v1/docs](https://wcagdoc.com/api/v1/docs).

## Glama MCP Directory

[![WCAGDoc Studio MCP server](https://glama.ai/mcp/servers/Re-Min/wcagdoc-mcp/badges/card.svg)](https://glama.ai/mcp/servers/Re-Min/wcagdoc-mcp)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-wcagdoc-wcagdoc-mcp-d31806f3/badge.svg)](https://www.tensorblock.co/mcp/servers/github-wcagdoc-wcagdoc-mcp-d31806f3)


Inspect all 8 tools, view quality metadata, or test the remote Streamable HTTP server online via [Glama MCP Directory](https://glama.ai/mcp/servers/Re-Min/wcagdoc-mcp).
