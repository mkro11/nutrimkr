# NutriMkr — FDA 21 CFR Label, Prop 65 & CPG Compliance MCP Server

<p align="center">
  <img src="assets/nutrimkr-banner.png" alt="NutriMkr — Deterministic pre-print FDA label math and CPG compliance checks" width="720" />
</p>

<p align="center">
  <a href="https://glama.ai/mcp/connectors/com.nutrimkr/mcp"><img src="https://glama.ai/mcp/connectors/com.nutrimkr/mcp/badges/score.svg" alt="NutriMkr MCP connector" /></a>
</p>

**NutriMkr** gives AI agents deterministic FDA 21 CFR Nutrition and Supplement Facts panel validation, RACC serving-size rules, marketing claim and Big-9 allergen checks, California Prop 65 exposure math, and state/federal CPG compliance screening — over remote **Streamable HTTP MCP**, with **no account or API key required**.

Covers 21 CFR 101.9 Nutrition Facts and 101.12 RACC rules, 21 CFR 101.36 Supplement Facts panels, Principal Display Panel (PDP) net-quantity font-height geometry, FALCPA/FASTER 9 major allergens, OEHHA Prop 65 NSRL/MADL daily exposure math, federal/state synthetic dye and food-additive statutes, USDA Organic & Bioengineered disclosures, capsule/gummy fill & overage math, MoCRA/OTC cosmetic crossover, beverage bottle-bill / FSVP rules, and CMO quote normalization.

- **Website & Spec Directory:** https://nutrimkr.com/specs
- **Remote MCP Endpoint (`streamable-http`):** `https://mcp.nutrimkr.com/mcp`
- **MCP Server Card:** https://mcp.nutrimkr.com/.well-known/mcp.json
- **OpenAPI 3.1 Spec:** https://mcp.nutrimkr.com/openapi.json
- **LLM Guide (`llms.txt`):** https://nutrimkr.com/llms.txt

---

## Quick Setup

NutriMkr is a hosted remote MCP server — nothing to install locally and no API key needed.

### Claude Code (CLI)

```bash
claude mcp add --transport http nutrimkr https://mcp.nutrimkr.com/mcp
```

### Claude.ai & Claude Desktop (Remote Connector)

In **Settings -> Connectors -> Add Custom Connector**, enter:

- **Name:** `NutriMkr`
- **Remote MCP Server URL:** `https://mcp.nutrimkr.com/mcp`

*(Or in `claude_desktop_config.json` / Cursor `~/.cursor/mcp.json` / Windsurf `mcp_config.json`):*

```json
{
  "mcpServers": {
    "nutrimkr": {
      "url": "https://mcp.nutrimkr.com/mcp"
    }
  }
}
```

### VS Code / GitHub Copilot (`.vscode/mcp.json`)

```json
{
  "servers": {
    "nutrimkr": {
      "type": "http",
      "url": "https://mcp.nutrimkr.com/mcp"
    }
  }
}
```

### OpenAI Responses API / Agents SDK

```python
from openai import OpenAI

client = OpenAI()
resp = client.responses.create(
    model="gpt-5",
    tools=[
        {
            "type": "mcp",
            "server_label": "nutrimkr",
            "server_url": "https://mcp.nutrimkr.com/mcp",
            "require_approval": "never",
        }
    ],
    input="Validate a Nutrition Facts panel and check dual-column rules for a 355 mL carbonated beverage under 21 CFR 101.9 and 101.12.",
)
```

---

## Available Tools (17)

| Tool | Purpose |
|---|---|
| `validate_supplement_facts_101_36` | Audit a dietary supplement panel under 21 CFR 101.36 for dietary-ingredient ordering, proprietary-blend rules, DSHEA disclaimers, and formatting. |
| `validate_nutrition_facts_101_9` | Validate a conventional food panel under 21 CFR 101.9 and 101.12 RACC rules for nutrient rounding, %DV increments, and dual-column triggers. |
| `check_claims_and_allergens` | Screen food or supplement marketing claims (nutrient-content, 'Healthy', structure/function, disease phrases) and FDA Big-9 allergen declarations. |
| `calc_prop65_exposure` | Compute California Prop 65 daily oral exposure (mcg/day) from COA ppm results against codified OEHHA NSRL/MADL safe-harbor thresholds. |
| `classify_acidified_lacf` | Classify shelf-stable and refrigerated foods by pH and water activity under 21 CFR Part 114 (Acidified), Part 113 (LACF), and TCS rules. |
| `check_regulatory_deadlines` | Compute FDA filing deadlines and revenue cutoffs for NDI 75-day notices, 30-day structure/function notices, biennial facility renewals, and FSMA forms. |
| `normalize_cmo_copacker_quotes` | Normalize turnkey and toll-manufacturing supplement CMO or food co-packer quotes onto all-in landed cost per retail unit. |
| `search_suppliers` | Search the curated directory of CPG label platforms, ISO/IEC 17025 testing laboratories, regulatory filers, packaging printers, and CMOs. |
| `screen_label_geometry_and_format` | Calculate Principal Display Panel (PDP) area, available labeling area, 21 CFR 101.105 net-quantity font height tiers, and dual-unit formatting. |
| `screen_state_federal_patchwork` | Screen ingredients, color lakes, E-numbers, and CAS numbers against 21 CFR dye revocations and enacted US state food-additive statutes. |
| `calc_organic_and_be_disclosure` | Calculate dry-weight USDA Organic percentages under 7 CFR 205.302(b) and screen ingredients against the 14-crop USDA Bioengineered (BE) List. |
| `calc_formulation_fill_and_overage` | Model capsule tapped-density fill capacity, gummy payload ceilings, 21 CFR 101.9(g) analytical tolerances, active overage, and adult Upper Intake Levels. |
| `screen_marketplace_and_sport_gates` | Screen supplement ingredients and formats against FDA enforcement status, Amazon ISO 17025 COA/TIC policies, TikTok Shop rules, and the WADA Prohibited List. |
| `screen_mocra_and_otc_crossover` | Screen cosmetic claims against OTC monograph triggers, MoCRA small-business exemptions, and Section 605 adverse-event record retention rules. |
| `screen_bottle_bill_and_fsvp` | Screen beverages against 10 US state container-deposit (Bottle Bill) label-mark statutes and 21 CFR Part 1 Subpart L FSVP importer rules. |
| `route_cpg_jurisdiction` | Classify a CPG product across multi-agency federal regimes (FDA Food, FDA Supplement, USDA FSIS meat/poultry, TTB Alcohol, FTC/CPSC). |
| `report_spec_issue` | Flag a regulatory citation update, statutory threshold change, effective date, or broken partner URL for review. |

---

## Example Prompts

- *"Validate a Nutrition Facts panel for a 40g protein bar with 194 kcal, 6.8g fat, 2.3g sat fat, 185mg sodium, 17.4g carbs, 4.6g fiber, 1.8g added sugars, and 20.4g protein, and check whether a 'High Protein' claim is compliant."*
- *"Our cacao powder COA shows 0.18 ppm lead and 0.32 ppm cadmium at a 10g daily serving size. Calculate daily microgram exposure against California Prop 65 MADL limits."*
- *"Screen an ingredient list containing Red No. 3, Red No. 40, Yellow No. 5, potassium bromate, and titanium dioxide against federal and state food-additive laws."*
- *"Screen a pre-workout supplement containing creatine monohydrate, beta-alanine, 250mg caffeine, and BPC-157 against FDA status, Amazon TIC rules, and WADA."*
- *"Check minimum net-quantity font height and dual-unit formatting for a cylindrical 12 fl oz beverage can measuring 4.83 inches tall by 2.60 inches diameter."*

---

## Methodology, Privacy & Terms

- **Methodology & Sources:** All rounding rules, statutory thresholds, and CMO quote comparisons are deterministic and cite underlying CFR sections, agency guidance, or enacted state statutes. Labs and manufacturers cannot pay to alter compliance results. Informational tool only — not legal advice. See https://nutrimkr.com/methodology.
- **Input Privacy:** NutriMkr evaluates nutrient values, ingredient names, and package dimensions you pass in the request — proprietary batch manufacturing records and account credentials are never required.
- **Legal:** [Privacy Policy](https://nutrimkr.com/privacy) · [Terms of Service](https://nutrimkr.com/terms)

## License

Documentation and connector configuration files in this repository are released under the [MIT License](LICENSE).
