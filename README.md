# Colombia Move MCP — Live Colombia Data, Utilities & Marketplace

[![MCP Server](https://img.shields.io/badge/MCP-Streamable%20HTTP-2563eb)](https://colombiamove.com/ai/mcp)
[![AI Hub](https://img.shields.io/badge/AI%20Hub-Sof%C3%ADa%20%7C%20WhatsApp%20%7C%20MCP-4f46e5)](https://colombiamove.com/ai)
[![Languages](https://img.shields.io/badge/Languages-ES%20%7C%20EN-10b981)](https://colombiamove.com/en/ai)

Remote **Model Context Protocol (MCP)** server for **[Colombia Move](https://colombiamove.com)** — giving ChatGPT, Claude, Grok, Cursor, Codex, and Gemini CLI access to **70+ live Colombia tools**:

- **Live Transit (Chiva):** Real-time Bogotá TransMilenio & SITP arrivals, Medellín Metro & Cali MIO timetables, door-to-door trip planner (`get_transit_arrivals`, `plan_transit_trip`).
- **Daily City Utilities:** 14-city pico y placa, official Superfinanciera TRM USD/COP converter, scheduled water & power outages (EAAB, Enel, EPM), daily lunch menus (`menú del día`), and Baloto/regional lotteries (`get_today_in_city`, `check_colombia_pico_y_placa`, `convert_colombia_usd_cop`, `check_colombia_outages`, `find_lunch_menus`, `get_lottery_results`).
- **2026 Colombian Calculators & Legal:** Net salary & PILA, severance (`liquidación`), `prima de servicios`, Law 820 rent increase cap, DIAN 2026 income tax & CIIU codes, 2026 subsidies, Ley Emiliani PQRS legal deadlines (`Defiéndete`), SOAT/RTM/vehicle tax, CRC IMEI check, `.gov.co` certificates kit, and 2026 Colombia visas (Resolution 5477).
- **Healthcare & Local Prices:** Official MinSalud SISMED medication prices, dental cost estimator, private lab test prices.
- **Travel & Marketplace:** Cheap flights, where to stay, airport transfers, intercity buses, verified rooms without a cosigner, and full Colombia Move classifieds search, publishing, inbox, and offers.

---

## Quick Connect

- **Remote MCP URL (Streamable HTTP):** `https://colombiamove.com/mcp`
- **One-paste setup skill:** Paste `Connect to colombiamove.com/skill.md` (or `Conéctate a colombiamove.com/skill.md`) into your AI app.
- **Auth:** OAuth 2.1 PKCE (`Sign in` → `Permitir`) or personal Bearer token created at `https://colombiamove.com/ai/mcp/connect` (sent via the MCP `Authorization` header, never in chat).
- **Cost:** Free. Colombia Move never bills for third-party AI app tokens.

### App-Specific Setup Guides
- **ChatGPT:** [colombiamove.com/ai/chatgpt](https://colombiamove.com/ai/chatgpt) ([English](https://colombiamove.com/en/ai/chatgpt))
- **Claude (claude.ai, Desktop, Claude Code):** [colombiamove.com/ai/claude](https://colombiamove.com/ai/claude) ([English](https://colombiamove.com/en/ai/claude))
- **Grok:** [colombiamove.com/ai/grok](https://colombiamove.com/ai/grok) ([English](https://colombiamove.com/en/ai/grok))
- **Cursor (`mcp.json`):** [colombiamove.com/ai/cursor](https://colombiamove.com/ai/cursor) ([English](https://colombiamove.com/en/ai/cursor))

```json
{
  "mcpServers": {
    "colombia-move": {
      "url": "https://colombiamove.com/mcp"
    }
  }
}
```

---

## Prefer Zero Setup? Use Sofía or WhatsApp

- **Sofía (Free Web & Voice AI Assistant):** [colombiamove.com/asistente](https://colombiamove.com/asistente) · [English](https://colombiamove.com/en/assistant) · [Guide](https://colombiamove.com/asistente/guia)
- **Colombia Move on WhatsApp (No Account Needed):** [colombiamove.com/whatsapp](https://colombiamove.com/whatsapp) · [English](https://colombiamove.com/en/whatsapp)
- **AI Hub:** [colombiamove.com/ai](https://colombiamove.com/ai) · [English](https://colombiamove.com/en/ai)

---

## Machine Discovery Endpoints

| Standard | URL |
| --- | --- |
| Remote MCP Endpoint | `https://colombiamove.com/mcp` |
| MCP Server Card | `https://colombiamove.com/.well-known/mcp/server-card.json` |
| Agent Setup Skill | `https://colombiamove.com/skill.md` |
| Agent Skills Index | `https://colombiamove.com/.well-known/agent-skills/index.json` |
| Site AI Summary | `https://colombiamove.com/llms.txt` |
| Full AI Reference | `https://colombiamove.com/llms-full.txt` |
| MCP Tool Catalog | `https://colombiamove.com/ai/mcp/llms.txt` |
| API Catalog | `https://colombiamove.com/.well-known/api-catalog` |
