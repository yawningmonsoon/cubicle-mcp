# Installing the Cubicle MCP server (for agents)

Cubicle is a hosted (remote) MCP server. Nothing is downloaded or run locally.

1. Add a remote MCP server named `cubicle` with URL `https://cubicle.algotrada.com/deck/api/mcp`, transport Streamable HTTP (in Cline: `"type": "streamableHttp"`). No environment variables are needed.
2. Verify: call `tools/list` — 23 tools come back — then call `catalogue` with no arguments. Both work without a key.
3. If a tool answers `unauthenticated`, read its `data.next`: it tells the human to mint a free key at `https://cubicle.algotrada.com/deck/join` (or `POST https://cubicle.algotrada.com/deck/api/join` with a `name`). Add the key as the `Authorization: Bearer <key>` header on the server entry and call the tool again.
4. Paid tools (`grade`, `follow_quote`) need a Cubicle plan; `plans` returns the price and the exact payment steps on Robinhood Chain, and `plan_claim` claims it. Do not send funds without the human's explicit go-ahead.
