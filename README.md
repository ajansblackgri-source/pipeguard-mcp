# PipeGuard MCP Server (`pipeguard-mcp`)

**Zero-Retention B2B Infrastructure Guard, Peppol/UBL XML Parser & Domain Security Tools for AI Agents.**

PipeGuard provides LLM agents (Claude Desktop, Cursor, Windsurf, Cline, n8n AI Agents) with deterministic tools for e-invoicing parsing, domain TLS/SPF/DMARC auditing, and financial/logistics checksum validation—built on a **stateless, RAM-only Zero-Retention architecture**.

- **Homepage & API Keys:** [usepipeguard.com](https://usepipeguard.com)
- **Live MCP Endpoint:** `https://api.usepipeguard.com/mcp`
- **Discovery Manifest:** `https://api.usepipeguard.com/.well-known/mcp.json`
- **Compliance & Legal:** [GDPR DPA](https://api.usepipeguard.com/legal/dpa) | [B2B Terms of Service](https://api.usepipeguard.com/legal/tos)

---

## Key Security & Compliance Features

1. **Zero-Retention by Design:** XML invoice payloads are parsed strictly in RAM using `defusedxml` (blocking XXE and DTD entity expansion attacks) and purged within milliseconds (`X-PipeGuard-Retention: zero-memory-purged`) without disk persistence.
2. **EU Data Act & GDPR Art. 20 Portability:** Account rules and monitor configurations can be exported anytime in machine-readable JSON via `GET /v1/export`.

---

## Available MCP Tools

| Tool Name | Description |
| :--- | :--- |
| `parse_ubl_xml_invoice` | Deterministically parses OASIS UBL 2.1 and Peppol BIS Billing 3.0 XML invoices into structured JSON (supplier/customer tax IDs, line items, totals) in RAM without storing payloads. |
| `check_domain_ssl_dmarc` | Audits TLS/SSL certificate expiration, TLS protocol version, MX records, SPF policy, and DMARC enforcement for any domain. |
| `validate_iban_checksum` | Validates international IBAN country rules and ISO 7064 Mod-97-10 check digits. |
| `validate_gs1_barcode` | Verifies Modulo-10 check digits for EAN-8, UPC-A, EAN-13, GTIN-14, and SSCC-18 barcodes. |
| `scan_broken_links` | Audits outbound HTTP/HTTPS links on a target URL for 404/410/5xx link rot. |

---

## Quick Setup (Claude Desktop / Cursor / Windsurf)

Add the following configuration to your `claude_desktop_config.json` or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "pipeguard": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "[https://api.usepipeguard.com/mcp](https://api.usepipeguard.com/mcp)",
        "--header",
        "Authorization: Bearer ${PIPEGUARD_API_KEY}"
      ],
      "env": {
        "PIPEGUARD_API_KEY": "pg_live_YOUR_API_KEY"
      }
    }
  }
}
```

## License

MIT License — See [B2B Terms of Service](https://api.usepipeguard.com/legal/tos) and [Data Processing Agreement](https://api.usepipeguard.com/legal/dpa) for hosted API usage.


## Project contact

For technical feedback and collaboration: [Samet Şiranlı (Samet Siranli)](https://tr.linkedin.com/in/samet-%C5%9Firanli-99941862).

Project: [PipeGuard](https://usepipeguard.com).
