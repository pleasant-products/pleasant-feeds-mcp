# Pleasant Feeds — Hosted U.S. Public-Record MCP Servers (16 Verticals)

Sixteen live **Streamable HTTP Model Context Protocol (MCP)** endpoints serve normalized U.S. federal, state, and municipal commercial filings plus deterministic LTL freight auditing. **Zero API key is required** for public proof search, territory coverage, and simulator tools. Pass `Authorization: Bearer pf_live_...` (or `rg_live_...` on `bolaudit.com`) for full unmasked JSON, raw federal metadata, printable Tear Sheets, and domain analyzers.

Operated by **Pleasant Products LLC** (`1500 N Grant St #11412, Denver, CO 80203`). Every vertical enforces a strict 50-state entity-only privacy posture, including the California SB 362 / DROP zero-PII firewall.

## Live Hosted MCP Endpoints (16 Verticals)

Every endpoint below exposes Streamable HTTP MCP at `/mcp` and a registry manifest at `/mcp/server.json`.

| Vertical | Hosted MCP Endpoint | Registry Manifest | Public Sources | Coverage |
|---|---|---|---|---|
| **IPSA Desk** | `https://ipsadesk.com/mcp` | `https://ipsadesk.com/mcp/server.json` | USPTO ODP PASDL/PASYR Liens, PTMNFEE2 Cliffs, PTAB IPR | Nationwide federal. |
| **RCRA Feed** | `https://rcrafeed.com/mcp` | `https://rcrafeed.com/mcp/server.json` | EPA HWIP e-Manifest, RCRAInfo 8700-12, 3008(a) SNC | 51 U.S. jurisdictions. |
| **HUC8 Map** | `https://huc8map.com/mcp` | `https://huc8map.com/mcp/server.json` | USACE RRS Section 404/DEVMBA joined to EPA RIBITS Layers 2, 4, 6, 9, 10 | 37+ U.S. states. |
| **Care Facility Feed** | `https://carefacilityfeed.com/mcp` | `https://carefacilityfeed.com/mcp/server.json` | CMS SNF/HHA/Hospice, F755–F761, PBJ, 11 State Portals | 46+ U.S. states. |
| **Fleet 39** | `https://fleet39.com/mcp` | `https://fleet39.com/mcp/server.json` | Federal Register 14 CFR Part 39 ADs/NPRMs, EASA SP, PMA | Nationwide and EU. |
| **Part 2A** | `https://part2a.com/mcp` | `https://part2a.com/mcp/server.json` | SEC and State Form ADV XML plus full Part 2A Brochure PDF diffs | 50 U.S. states. |
| **Air 7460** | `https://air7460.com/mcp` | `https://air7460.com/mcp/server.json` | FAA OE/AAA 7460-1 rolling index, VA DEQ, EPA ECHO Air | 50 states plus DC. |
| **HUD Desk** | `https://huddesk.com/mcp` | `https://huddesk.com/mcp/server.json` | HUD NSPIRE, FHA BF90, LIHTC, Assisted HAP | 51 U.S. jurisdictions. |
| **MSHA Desk** | `https://mshadesk.com/mcp` | `https://mshadesk.com/mcp/server.json` | Six MSHA weekly bulk tables including Part 60 Silica `PersonalHealthSamples` | 48 U.S. states. |
| **BOL Audit** | `https://bolaudit.com/mcp` | `https://bolaudit.com/mcp/server.json` | Deterministic NMFC Docket 2025-1, DOE EIA Diesel FSC, 3PL batch triage | Nationwide LTL. |
| **New Clinic Feed** | `https://newclinicfeed.com/mcp` | `https://newclinicfeed.com/mcp/server.json` | CMS NPPES NPI-2, PECOS, CLIA, NY/CA/CT outpatient portals | 50 U.S. states. |
| **Seasonal Hire Feed** | `https://seasonalhirefeed.com/mcp` | `https://seasonalhirefeed.com/mcp/server.json` | U.S. DOL FLAG H-2A and H-2B direct employers | 47 U.S. states. |
| **Building Asset Feed** | `https://buildingassetfeed.com/mcp` | `https://buildingassetfeed.com/mcp/server.json` | EPA UST Table 4, ASTSWMO Trust Funds, NY DEC Spills, TX TCEQ PST & NOVs | 50 U.S. states. |
| **Site Plan Feed** | `https://siteplanfeed.com/mcp` | `https://siteplanfeed.com/mcp/server.json` | 42 Legistar Planning Boards plus NPDES Construction Stormwater NOIs | 23 U.S. states. |
| **New Storefront Feed** | `https://newstorefrontfeed.com/mcp` | `https://newstorefrontfeed.com/mcp/server.json` | TX Comptroller and major metro commercial premises licenses | 10+ U.S. states. |
| **Operating Raise Feed** | `https://operatingraisefeed.com/mcp` | `https://operatingraisefeed.com/mcp/server.json` | SEC EDGAR Form D operating companies with pooled funds stripped | Nationwide. |

## Tools Exposed by Pleasant Feeds Endpoints

Each of the 15 Pleasant Feeds endpoints exposes five structured tools.

1. `list_recent_filings` — List newest normalized filings by 2-letter U.S. state code or category (`public_proof` returns 3 unmasked rows; `paid_bearer` returns up to 50 full rows plus `extra_data`).
2. `search_filings` — Search live commercial public-record filings by keyword (`query`) and optional `state`.
3. `get_coverage_summary` — Return live record counts, active states, official sources, and pricing plans.
4. `get_record_dossier` *(Paid Bearer)* — Retrieve structured federal metadata, official source links, and a printable Tear Sheet URL.
5. `run_vertical_analysis` — Run each vertical's domain analyzer over MCP (SNF distress/PBJ, HUD Dual-Desk, MSHA silica/hardware, HUC8 ILF/deserts, RCRA H-code arbitrage, Part 2A redlines, Fleet 39 costs/EASA, Air 7460 lighting/hyperscale, IPSA collateral).

**BOL Audit (`https://bolaudit.com/mcp`) Tools:** `simulate_nmfc_2025_cliff`, `audit_ltl_invoice`, and `triage_3pl_batch`.

## Quick Start (Claude Desktop / Cursor / Windsurf / n8n / Clay)

Copy `examples/claude_desktop_config.json` to load all 16 live endpoints at once. Omit `headers` for zero-auth public proof queries.

```json
{
  "mcpServers": {
    "hud-desk": { "url": "https://huddesk.com/mcp" },
    "bol-audit": { "url": "https://bolaudit.com/mcp" }
  }
}
```

Pass `Authorization: Bearer pf_live_YOUR_KEY` (or `rg_live_YOUR_KEY` for `bolaudit.com`) inside a server's `headers` block for paid Bearer access. Use `server.py` as a zero-dependency stdio bridge (`PLEASANT_MCP_URL=https://huddesk.com/mcp python3 server.py`), or run `examples/query_mcp.py huddesk TX`.

## Automations & Data Provenance

Every domain publishes machine-readable specs and connects to standard automation runners.

- **OpenAPI 3.1 Specs:** Download live public schemas directly from `https://<domain>/openapi-public.json` across all 16 endpoints.
- **n8n Community Node:** [`n8n-nodes-pleasant-feeds`](https://www.npmjs.com/package/n8n-nodes-pleasant-feeds).
- **Apify Store Actor:** [`llfeed/pleasant-public-record-feeds`](https://apify.com/llfeed/pleasant-public-record-feeds) for scheduled batch extraction and webhook delivery.
- **LLM Discovery:** `https://<domain>/llms.txt`.

All records originate from official U.S. federal, state, and municipal commercial public registries. Code examples are MIT-licensed by Pleasant Products LLC.
