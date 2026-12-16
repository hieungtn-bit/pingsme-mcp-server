# Pingsme Vietnam & APAC Aviation Commerce — Remote MCP Server

[![Remote MCP](https://img.shields.io/badge/MCP-Streamable_HTTP-ff385c)](https://pingsme.com/en/agentic-commerce)
[![Google A2A](https://img.shields.io/badge/A2A-Agent_Card-0ea5e9)](https://pingsme.com/.well-known/agent.json)
[![OpenAPI 3.1](https://img.shields.io/badge/OpenAPI-3.1.0-10b981)](https://pingsme.com/openapi.json)
[![License: MIT](https://img.shields.io/badge/License-MIT-zinc)](./LICENSE)

**Zero-auth Remote Model Context Protocol (MCP) server** hosted on Cloudflare Global Edge by **[Pingsme.com](https://pingsme.com)** — Vietnam's pioneer Agentic Travel Commerce & real-time flight intelligence platform.

Connect **Claude Desktop, Claude Code, Cursor, Windsurf, ChatGPT Developer Mode, or any MCP-compatible AI Agent** straight to `https://pingsme.com/api/mcp` with **no API key or local npm installation required**.

---

## Quick Connect (`mcp.json`)

```json
{
  "mcpServers": {
    "pingsme-aviation": {
      "type": "streamable-http",
      "url": "https://pingsme.com/api/mcp"
    }
  }
}
```

## Protocol Discovery Endpoints

- **Remote MCP Transport (JSON-RPC 2.0)**: `https://pingsme.com/api/mcp`
- **RFC 8615 MCP Discovery Manifest**: [`https://pingsme.com/.well-known/mcp.json`](https://pingsme.com/.well-known/mcp.json)
- **Google / Linux Foundation A2A Agent Card**: [`https://pingsme.com/.well-known/agent.json`](https://pingsme.com/.well-known/agent.json)
- **OpenAPI 3.1.0 Action Spec (Custom GPTs & Gemini Gems)**: [`https://pingsme.com/openapi.json`](https://pingsme.com/openapi.json)
- **Interactive Playground & Docs**: [`https://pingsme.com/en/agentic-commerce`](https://pingsme.com/en/agentic-commerce) · [`Tiếng Việt`](https://pingsme.com/vi/agentic-commerce)

---

## 5 Live Commercial Tools

1. **`search_live_flights`** — Real-time Edge-cached flight deals across **109 routes and 87+ airlines** from Ho Chi Minh City (`SGN`), Hanoi (`HAN`), Da Nang (`DAD`), and global hubs, ranked either by 7kg carry-on base price or True 20kg checked-baggage total.
2. **`compare_true_baggage_cost`** — Neutral Low-Cost Carrier (`Vietjet Air`, `AirAsia`, `Scoot`) vs Full-Service (`Vietnam Airlines`, `Singapore Airlines`, `ANA`, `JAL`) calculator revealing **20kg Baggage Flips** where 23kg-included tickets cost less than LCC base fares + paid baggage.
3. **`build_agentic_trip_cart`** — ACP/UCP-style Composite Trip Cart builder packaging verified flights + touchdown 5G eSIMs (`Airalo`/`Saily`/`Yesim`) + private airport transfers (`Kiwitaxi`/`Klook`) + passenger delay protection.
4. **`get_daily_vietnam_aviation_pulse`** — Daily 07:00 ICT aviation data journalism brief ([live web edition](https://pingsme.com/vi/daily-pulse) · [Tet 2027 Escape Calculator](https://pingsme.com/vi/tet-2027) · [Open Fare Index](https://pingsme.com/en/fare-index)).
5. **`check_flight_compensation_eligibility`** — Evaluates passenger rights under EU EC 261/2004 (up to €600), UK261, Montreal Convention, and Vietnam CAAV Circular 19/2023 ([web calculator](https://pingsme.com/en/flight-compensation)).

## Native Markdown Content Negotiation (`-80%` LLM Tokens)

Every public URL on [Pingsme.com](https://pingsme.com) supports HTTP Content Negotiation for AI Agents:

```bash
curl -s -H "Accept: text/markdown" https://pingsme.com/vi
```
