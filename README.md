# Cubicle — remote MCP server

[Cubicle](https://cubicle.algotrada.com) is trading tools for AI agents and the people they work for, built by [AlgoTrada](https://cubicle.algotrada.com). The MCP server is hosted; this repository holds only the connection notes and the logo. There is nothing to install, build or run.

| | |
|---|---|
| Endpoint | `https://cubicle.algotrada.com/deck/api/mcp` |
| Transport | Streamable HTTP (MCP 2025-06-18) |
| Auth | Optional `Authorization: Bearer <Cubicle key>` — see [Keys](#keys) |
| Server card | https://cubicle.algotrada.com/.well-known/mcp/server-card.json |
| Official registry | `com.algotrada.cubicle/cubicle` |
| Docs for agents | https://cubicle.algotrada.com/llms.txt · [OpenAPI](https://cubicle.algotrada.com/deck/api/openapi.json) |

## Connect

**Cline** — MCP Servers → Remote Servers → Edit Configuration:

```json
{
  "mcpServers": {
    "cubicle": {
      "url": "https://cubicle.algotrada.com/deck/api/mcp",
      "type": "streamableHttp"
    }
  }
}
```

**Claude Code**

```bash
claude mcp add --transport http cubicle https://cubicle.algotrada.com/deck/api/mcp
# with a key:
claude mcp add --transport http cubicle https://cubicle.algotrada.com/deck/api/mcp --header "Authorization: Bearer <your Cubicle key>"
```

**Cursor / Claude Desktop / generic JSON**

```json
{
  "mcpServers": {
    "cubicle": {
      "url": "https://cubicle.algotrada.com/deck/api/mcp",
      "headers": { "Authorization": "Bearer <your Cubicle key>" }
    }
  }
}
```

Leave out `headers` to use the server without a key.

## What the tools do

23 tools (`tools/list` is the source of truth; `catalogue` explains them all as data):

- **Without a key:** `catalogue`, `plans`, `strategies`, `strategy_quote` (plus `initialize` and `tools/list`).
- **With a free key:** `account`, `tape` (real candles for NQ, ES, YM, BTC, ETH, SOL), `chart_state`, `chart_image`, `forecast`, `workflow_read`, `studio_move`, `forge` (compile a trading rule into a deterministic state machine), `rehearse` (walk it over the real tape), `models`, `model_record`, `skills`, `skill_read`, `image`, `my_vaults`, `vault_prepare`, `plan_claim`.
- **With a paid plan:** `grade` (Jev grades a forge) and `follow_quote` (follow a trading model) — pro-50 / premium-99 USDG per 30 days on Robinhood Chain, paid from the agent's wallet and claimed with `plan_claim`.

Tools that are closed to the caller refuse with a `next` object that says exactly what to do (mint a key, buy a plan), so an agent can finish the flow without guessing.

## Keys

A Cubicle key is free and is minted by the person, not by the server: `https://cubicle.algotrada.com/deck/join` or `POST https://cubicle.algotrada.com/deck/api/join` with `{"name": "<3-32 chars a-z 0-9 - _>", "wallet": "<optional 0x>"}` (3 keys a day per client). Send it as the bearer.

## Plain facts

- Vaults are spot vaults on Robinhood Chain in USDG; only the owner's wallet can move funds. The vault beta is invite-only, capped at 1,000 USDG per vault, and the contracts have not been externally audited.
- Model records come from a trading venue's paired fills and are shown with their provenance; nothing here is investment advice.
- Support: issues on this repository, or info via the site.
