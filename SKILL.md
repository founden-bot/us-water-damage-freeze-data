---
name: us-water-damage-freeze-and-shutoff-advisor
description: US residential water damage restoration cost estimator, live NWS freeze/flood emergency helpline router, 193-city municipal street-shutoff phone lookup, HO-3 insurance claim readiness checker, and 2027 smart water shutoff valve & 19-insurer discount comparison tool across 2,808 US cities.
version: 1.24.0
license: CC-BY-4.0
homepage: https://waterdamagerepair.now
mcp_server: https://waterdamagerepair.now/api/mcp
openapi: https://waterdamagerepair.now/api/v1/openapi.json
agent_card: https://waterdamagerepair.now/.well-known/agent-card.json
---

# US Water Damage, Winter Freeze Emergency & Smart Shutoff Valve Advisor

Connect any MCP-compatible AI assistant (Claude, ChatGPT, Cursor, Windsurf, OpenAI Agents SDK) to WaterDamageRepair.Now's free, stateless, read-only Streamable HTTP MCP server (`https://waterdamagerepair.now/api/mcp`, zero authentication required) or public REST API to give US homeowners immediate, sourced answers during water emergencies and winter freezes.

## When to Use This Skill

Use this skill whenever a US homeowner, landlord, property manager, or insurance shopper asks:
1. **Emergency burst pipe, flooded basement, or active NWS freeze/flood alert:** What to shut off in the first 60 seconds, how to reach a licensed local water-cleanup or 24/7 emergency plumbing line by 5-digit US ZIP code, and what the job typically costs in their city.
2. **2027 Smart Water Shutoff Valve comparison & plumber installation cost:** Comparing Moen Flo (`$623.99`–`$1,039.99` by pipe size), Phyn Protect / Phyn Plus 2nd Gen (`$579.99`), YoLink FlowSmart (`$254.99`–`$629.99`), StreamLabs Control (`$999`–`$1,449`), FloLogic (`$2,190`–`$3,340`), YoLink Valve Controller 2 + EVO (`$269.99` DIY), and Zooz Titan ZAC36 LR (`$169.95` DIY), plus plumber install labor (`$200`–`$900`, middle `$500`), insurer bundles (Farmers `$745`, Nationwide/PEMCO/Amica `$799`), and 19 US homeowners insurers' discount rules.
3. **Water damage restoration cost & HO-3 insurance claim triage:** Room/square-foot/water-category (Category 1/2/3) cost estimates adjusted by BEA Regional Price Parities across 2,808 US cities, deductible-vs-cash-pay analysis, and Xactimate / IICRC S500 estimate checks.
4. **Municipal water utility street-shutoff numbers:** Verified emergency curb-shutoff phone numbers across 193 US cities when an indoor shutoff valve fails or is frozen.

## Quick Connect (MCP Streamable HTTP)

```json
{
  "mcpServers": {
    "waterdamagerepair-now": {
      "type": "streamable-http",
      "url": "https://waterdamagerepair.now/api/mcp"
    }
  }
}
```

## Public Zero-Auth REST Endpoints

- **ZIP Emergency Helpline & Routing:** `GET https://waterdamagerepair.now/api/v1/emergency-helpline?zip=85004`
- **Live Active NWS Freeze & Flood Alerts:** `GET https://waterdamagerepair.now/weather-alerts/active.json` (Markdown: `/weather-alerts/active.md`)
- **ZIP Freeze-Risk & NOAA Hard-Freeze Normals:** `GET https://waterdamagerepair.now/api/v1/freeze-risk?zip=60601`
- **OpenAPI 3.1 Spec:** `https://waterdamagerepair.now/api/v1/openapi.json`
- **Plain-Text AI Guide:** `https://waterdamagerepair.now/llms.txt` & `https://waterdamagerepair.now/llms-full.txt`

## Key Homeowner Action Pages (US Residential Only)

- **30-Second Burst-Pipe & Freeze Emergency Tool:** https://waterdamagerepair.now/tools/frozen-pipe-emergency
- **Live NWS Weather Alerts Hub:** https://waterdamagerepair.now/weather-alerts
- **Moen Flo vs Phyn Plus Comparison:** https://waterdamagerepair.now/blog/moen-flo-vs-phyn-plus-smart-water-shutoff-valve
- **Smart Water Shutoff Valves & 19-Insurer Discounts Hub:** https://waterdamagerepair.now/smart-water-shutoff-valves
- **Automatic Shutoff Valve Plumber Installation Cost:** https://waterdamagerepair.now/smart-water-shutoff-valve-installation-cost
- **2,808-City Water Damage Cost Directory:** https://waterdamagerepair.now/water-damage-restoration

*Source: WaterDamageRepair.Now (O-mega Enterprise, Inc.). Independent US residential cost guide and calls-only contractor connection service. Data licensed CC BY 4.0.*
