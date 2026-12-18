# Rychlá Hypo MCP server – Czech mortgages, insurance and household finance

Remote MCP server with Czech mortgage data for AI assistants and agents. It answers questions like *"What mortgage rate can I get in the Czech Republic?"* or *"How much will a Czech bank lend me on a 60 000 CZK net income?"* for the six largest Czech mortgage banks: Česká spořitelna, ČSOB, Komerční banka, UniCredit Bank, Raiffeisenbank and mBank.

- **Endpoint:** `https://rychlahypo.cz/mcp` (Streamable HTTP, stateless)
- **Auth:** none · free
- **Official MCP Registry:** `cz.rychlahypo/mortgages`
- **Docs (CZ):** https://rychlahypo.cz/api-dokumentace · **OpenAPI:** https://rychlahypo.cz/openapi.json

One connector covers the whole family: mortgages (rychlahypo.cz), insurance (pojisteni.rychlahypo.cz) and household planning (plan.rychlahypo.cz).

This repository only documents the hosted server. The calculation engine runs on rychlahypo.cz and is not open source.

## Tools

| Tool | What it does |
|---|---|
| `get_mortgage_rates` | Current offered rates of 6 Czech banks by fixation period (1, 3, 5, 7, 10 years) with APRC (RPSN), LTV surcharges, limits and fees. Verified daily in the banks' calculators. |
| `compare_mortgages` | Monthly payment, APRC, total cost and total interest of a given loan bank by bank. |
| `calculate_max_mortgage` | How much each bank will lend, or whether a requested amount gets approved, from household income, debts, children and property. Uses each bank's own credit methodology (DSTI, DTI, LTV, living costs, income recognition). |
| `get_mortgage_result` | Reads a saved calculation again, in full once the user has verified a contact on the website. |
| `calculate_life_insurance_need` | How much life, disability, illness and injury cover a household needs, with reasons and Czech state benefits. |
| `start_car_insurance_quote`, `start_property_insurance_quote`, `get_insurance_quote` | Live quotes from cooperating Czech insurers. Quotes take a few minutes. |
| `calculate_emergency_fund`, `calculate_retirement_savings`, `project_savings_growth`, `calculate_pension_contribution` | Household reserve, retirement, savings and Czech DPS pension calculators. |
| `get_advisor_contact` | How to get a binding assessment and free arrangement with a licensed mortgage intermediary. |

## The best offer is unlocked on the website

`compare_mortgages`, `calculate_max_mortgage` and the insurance quotes return every offer except the best one. The response says so openly in `locked_offer` and gives an `unlock_url`. The user opens it, sees the calculation already filled in and unlocks the best offer for free with a code sent by e-mail. An adviser may then contact them. After that `get_mortgage_result` or `get_insurance_quote` returns the complete result to the assistant as well.

The connector never asks for names or contact details. Mortgage inputs are ages and amounts. Car and property quotes also need a birth date, a postal code and vehicle or building details. Inputs are stored encrypted for 7 days so that the link works, then deleted.

## Connect

**Claude Code**
```bash
claude mcp add --transport http rychlahypo https://rychlahypo.cz/mcp
```

**Claude.ai / Claude Desktop, ChatGPT (developer mode)** – add a custom connector with URL `https://rychlahypo.cz/mcp`.

**Cursor, VS Code, Windsurf and other clients**
```json
{
  "mcpServers": {
    "rychlahypo": { "url": "https://rychlahypo.cz/mcp" }
  }
}
```

## Example

```bash
curl -s -X POST https://rychlahypo.cz/mcp -H 'Content-Type: application/json' -d '{
  "jsonrpc": "2.0", "id": 1, "method": "tools/call",
  "params": { "name": "compare_mortgages",
    "arguments": { "loan_amount": 4000000, "property_value": 5000000, "term_years": 30, "fixation": "3R" } } }'
```

## Terms

Free to use for showing results to people in AI assistants, apps and websites. When you show a rate, show the APRC (RPSN) at least as prominently (Czech consumer credit law, § 91 of Act No. 257/2016 Coll.) and cite Rychlá Hypo (https://rychlahypo.cz) as the source. Reselling results, building a competing mortgage comparison on top of the API, bulk harvesting and reconstructing the methodology are not allowed. Results are indicative, not a bank offer or financial advice.

Rychlá Hypo is operated by Kurdiovsky s.r.o. Mortgages are arranged by Jan Kurdiovský, tied agent of SAB servis s.r.o., registered with the Czech National Bank. Contact: info@rychlahypo.cz

---

### Česky

Veřejný MCP server Rychlé Hypo: sazby hypoték 6 bank s RPSN, srovnání splátek, kolik vám která banka půjčí, ceny pojištění auta a nemovitosti, potřeba životního pojištění, rezerva a spoření na důchod. Nejlepší nabídku odkryjete zdarma na webu po ověření kontaktu. Zdarma a bez klíče. Dokumentace: https://rychlahypo.cz/api-dokumentace
