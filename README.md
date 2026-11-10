# GetAccountED — South African accounting and tax (MCP server)

[![mcptry](https://mcptry.com/badge/za.co.getaccounted/sa-tax)](https://mcptry.com/servers/za.co.getaccounted/sa-tax)

Free SARS tax tools for any AI assistant, plus your own GetAccountED books after sign-in.

**Server URL (Streamable HTTP):** `https://getaccounted.co.za/api/mcp/tax`
**Registry name:** `za.co.getaccounted/sa-tax` · [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=za.co.getaccounted)
**Docs:** https://getaccounted.co.za/ai.html · **Terms:** https://getaccounted.co.za/terms.html#ai-tools

This repository holds the public listing files for the server (`server.json`, client examples). The server itself is a hosted service by GetKonnektED; its source is not published here.

## Free tax tools (no sign-in)

| Tool | What it does |
|---|---|
| `sa_paye_calculate` | PAYE, UIF, SDL and net pay from the SARS tables |
| `sa_vat_calculate` | VAT inclusive / exclusive amounts |
| `sa_vat_classify` | Standard-rated, zero-rated or exempt, and whether input VAT can be claimed |
| `sa_tax_calendar` | SARS due dates with public holidays |
| `sa_validate_reference` | SA ID, income tax, VAT, employer reference and company number checks |
| `sa_tax_rates` | Rates and thresholds by tax year |

Every result cites its SARS table or Act section. Results are a guide, not a SARS ruling or tax advice.

## Your books (OAuth sign-in)

GetAccountED customers can connect their books: invoices, expenses, bank lines, P&L, balance sheet, trial balance, aged debtors and creditors, VAT201 and EMP201 drafts. Changes are always two-step (preview, then confirm). Nothing is submitted to SARS. Sign in with your GetAccountED login when the assistant asks.

## Try it

```json
{
  "mcpServers": {
    "getaccounted": { "url": "https://getaccounted.co.za/api/mcp/tax" }
  }
}
```
Optional for higher tax-tool allowances: `Authorization: Bearer gat_…` key from https://getaccounted.co.za/ai.html. See [`examples/`](examples/).

## Support
support@getkonnekted.com

Published by Konnektivity (Pty) Ltd t/a GetKonnektED, Sandton, South Africa.
