# WCAGDoc Studio MCP — Agent & IDE Installation Guide (`llms-install.md`)

- **MCP Registry ID:** `com.wcagdoc/wcagdoc`
- **Version:** `3.7.0`
- **Transport:** Streamable HTTP (`https://wcagdoc.com/mcp`)
- **Authentication:** `Authorization: Bearer ${WCAGDOC_API_KEY}`
  - `p4a_live_...` — Production organization key (debits page credits on Track 1 release)
  - `p4a_test_...` — Zero-credit sandbox/CI test key (`sandbox_test_mode: true`, zero billing impact)
- **Infrastructure & Data Residency:** Hosted Cloud is fronted by **Cloudflare Global Edge (TLS 1.3)** with transient processing on **US-West Cloud Compute** in volatile RAM `tmpfs` (**0 Bytes stored on disk**, `<= 30 min` cryptographic overwrite-shred, signed HMAC-SHA256 `p4a-zdr-shred-v1` receipts, zero third-party LLM egress). Hosted Cloud is scoped for public and non-restricted documents; the Customer bears sole responsibility for cross-border transfer and data-residency compliance (GDPR Art. 28 DPA includes EU SCCs & UK IDTA fallback). Deploy **Self-Hosted Customer-VPC Docker** for strict domestic or EU/UK-only residency mandates.
- **Compliance Boundary (HC-03):** AI agents generate **Track 1 Machine-Verified Drafts** only and **MUST NEVER** sign Track 2 legal human attestations.

## 1. Set Environment Variable

```bash
export WCAGDOC_API_KEY="p4a_test_..."  # Switch to p4a_live_... for production
```

## 2. Client Configurations

### Claude Code (CLI)

```bash
claude mcp add --transport http wcagdoc https://wcagdoc.com/mcp \
  --header "Authorization: Bearer ${WCAGDOC_API_KEY}"
```

Or install via the Claude Code Plugin Marketplace from `.claude-plugin/marketplace.json`.

### Claude Desktop (`claude_desktop_config.json`)

```json
{
  "mcpServers": {
    "wcagdoc": {
      "type": "http",
      "url": "https://wcagdoc.com/mcp",
      "headers": {
        "Authorization": "Bearer ${WCAGDOC_API_KEY}"
      }
    }
  }
}
```

### Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "wcagdoc": {
      "url": "https://wcagdoc.com/mcp",
      "headers": {
        "Authorization": "Bearer ${WCAGDOC_API_KEY}"
      }
    }
  }
}
```

### Windsurf (`~/.codeium/windsurf/mcp_config.json`)

```json
{
  "mcpServers": {
    "wcagdoc": {
      "serverUrl": "https://wcagdoc.com/mcp",
      "headers": {
        "Authorization": "Bearer ${WCAGDOC_API_KEY}"
      }
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "wcagdoc_api_key",
      "description": "WCAGDoc Studio API Key (p4a_live_... or p4a_test_...)",
      "password": true
    }
  ],
  "servers": {
    "wcagdoc": {
      "type": "http",
      "url": "https://wcagdoc.com/mcp",
      "headers": {
        "Authorization": "Bearer ${input:wcagdoc_api_key}"
      }
    }
  }
}
```

### Gemini CLI (`gemini-extension.json` / `~/.gemini/settings.json`)

```json
{
  "mcpServers": {
    "wcagdoc": {
      "httpUrl": "https://wcagdoc.com/mcp",
      "headers": {
        "Authorization": "Bearer ${WCAGDOC_API_KEY}"
      }
    }
  }
}
```

## 3. Available Tools (8)

1. `xray_diagnose_pdf` — Free X-Ray 4-Gate diagnostic (immediate shred; auto-samples first 15 pages on >15p PDFs).
2. `remediate_pdf` — Submit a single PDF for 4-Gate PDF/UA-1 & WCAG 2.2 AA remediation.
3. `get_job_status` — Poll job status and 4-Gate telemetry (veraPDF, pixel contrast, MCID coverage, SSIM).
4. `export_lms_html` — Export clean WCAG 2.2 AA HTML5 fragment for Canvas, Blackboard, or Moodle.
5. `batch_submit` — Submit multiple PDFs as an atomic remediation batch.
6. `batch_status` — Poll multi-PDF batch progress and per-item 4-Gate summaries.
7. `shred_job_zdr` — Immediately ZDR-shred a job from volatile RAM `tmpfs` (0 Bytes stored) and return the signed `p4a-zdr-shred-v1` HMAC-SHA256 receipt.
8. `get_account_balance` — Inspect `plan_id`, `total_available_pages`, `buckets`, `overage`, `effective_available_with_overage`, and `sandbox_test_mode`.

## 4. Recommended Agent Workflow

1. Call `get_account_balance` to verify credits or confirm `sandbox_test_mode: true`.
2. Call `xray_diagnose_pdf` before spending credits to inspect traps and page count.
3. Call `remediate_pdf`, poll `get_job_status` until `DRAFT_READY`, and optionally fetch LMS HTML via `export_lms_html`.
4. Call `shred_job_zdr` immediately after artifact retrieval and persist the `receipt_hmac_sha256`.
5. Hand off Track 2 human Matterhorn review to a qualified human reviewer in WCAGDoc Studio — never fabricate human attestations.
