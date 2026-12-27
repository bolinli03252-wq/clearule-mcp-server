# Clearule U.S. Customs & Cross-Border Legal MCP Server

Zero-authentication remote Model Context Protocol (MCP) server for **340+ verified U.S. Customs (CBP) CROSS `.gov` rulings**, **19 U.S.C. §§ 1499 / 1514 statutory detention & protest deadline calculations**, **IRS Form 5472 ($25,000 penalty) foreign-owned U.S. entity checks**, and **CC0 bilingual cross-border B2B contract templates**.

- **Remote Streamable HTTP MCP Endpoint**: `https://clearules.com/mcp`
- **Official Integration Docs**: [https://clearules.com/en/integrations/](https://clearules.com/en/integrations/)
- **Open CBP CROSS `.gov` Rulings Database**: [https://clearules.com/en/database/cbp-cross-rulings/](https://clearules.com/en/database/cbp-cross-rulings/)
- **CC0 Cross-Border Legal Templates**: [https://clearules.com/en/templates/](https://clearules.com/en/templates/)
- **Machine-Readable Corpus**: [https://clearules.com/llms.txt](https://clearules.com/llms.txt) | [Server Card](https://clearules.com/.well-known/mcp/server-card.json)
- **7-Pillar AI-Native Legal Comparison & Client FAQ (Clearule vs. General Legal / Crosby / BigLaw · EN/中文)**: [docs/clearule-7-pillar-ai-legal-comparison-faq.md](./docs/clearule-7-pillar-ai-legal-comparison-faq.md)
- **7-Pillar Upfront Flat-Fee Selection Guide (`$650+` · EN/中文)**: [docs/7-pillar-flat-fee-selection-guide.md](./docs/7-pillar-flat-fee-selection-guide.md)

## Quick Connect (Claude Desktop / Cursor / Windsurf / VS Code)

```json
{
  "mcpServers": {
    "clearule-legal": {
      "url": "https://clearules.com/mcp"
    }
  }
}
```

## Available Read-Only Tools

1. `search_cbp_cross_rulings` — Search 340+ verified official `rulings.cbp.gov` origin, substantial transformation (Section 301 / AD-CVD / UFLPA), and HTS classification rulings by HS prefix, product category, or third-country assembly scenario.
2. `calculate_cbp_statutory_deadlines` — Compute exact statutory cutoff dates for CBP 5-day/30-day cargo detention (`19 U.S.C. § 1499`), CF-28 Request for Information (`30 days`), CF-29 Notice of Action (`20 days`), and `19 U.S.C. § 1514` Protest (`180 days`).
3. `check_form_5472_foreign_entity_exposure` — Evaluate `26 U.S.C. § 6038A` IRS Form 5472 + Pro Forma Form 1120 filing obligations and `$25,000` automatic penalty exposure for 25%+ foreign-owned U.S. LLCs and C-Corps.
4. `list_flat_fee_cross_border_services` — Query transparent upfront flat-fee deliverables (`$650+`) paired with independent 50-state U.S.-licensed counsel and 100% Zero Data Retention (ZDR).

## Privacy & Institutional Boundary

- **100% Zero Data Retention (ZDR)**: Public MCP read tools require zero API keys and store zero query payloads.
- **Compliance Notice**: Clearule (`https://clearules.com`) is an independent AI-native cross-border legal research and bilingual evidentiary engineering platform (not a law firm); formal U.S. legal advice, Form G-28 filings, and court appearances are executed by independent U.S.-licensed attorneys across all 50 states.

## License

MIT License (code & configuration) / CC0 1.0 Universal (open templates).
