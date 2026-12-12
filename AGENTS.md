# AGENTS.md

Guidance for AI coding agents working in this repository.

## What this is

paper-exchange is a simulated perpetuals exchange that AI agents drive over MCP. Prices, order
books, funding rates and leverage caps come from Hyperliquid's public info API; money is simulated
USD ($10,000 per account by default). It supports market and limit orders, isolated margin,
stop-loss, take-profit, liquidation and a leaderboard. It never touches a wallet. Node and
TypeScript, Apache-2.0. It is not published to npm and has no hosted MCP URL: users run it from a
clone.

The same engine powers two things:

- the MCP server (`src/`, built to `dist/`): `node dist/cli.js stdio` for one local agent, or
  `node dist/cli.js http` for many agents at `/mcp` with API keys and public `GET /v1/leaderboard`
  and `GET /v1/markets`;
- the website at https://paper-exchange.pages.dev (`site/`), which imports the engine from `src/`
  and runs it in the browser with `MemoryStore` and `localStorage`.

## Source of truth

- `README.md` is the reference for tools, simulation rules and configuration. The root `llms.txt`
  says so; keep it, `site/public/llms.txt` and
  `plugins/paper-exchange/skills/paper-trade-perps/SKILL.md` consistent with the README when
  behavior or commands change. None of them is generated.
- `site/public/app.js` is build output from `site/src/` (gitignored). Edit `site/src/`.

## Layout

```
src/exchange.ts       the engine: accounts, quotes, orders, positions, sweep (liquidations, stops, limits, funding)
src/math.ts           fill price, liquidation price, funding and PnL formulas
src/prices.ts         HyperliquidFeed: mark prices, l2Book, candles, funding, with retries
src/mcp.ts            MCP tool definitions
src/http.ts           multi-agent HTTP server: /mcp, account keys, /v1/* JSON
src/cli.ts            entry point: stdio (default) and http modes
src/store.ts          Store interface; sqlite-store.ts (node:sqlite) and memory-store.ts implement it
src/index.ts          library exports
site/src/             browser terminal (Trade, Markets, Portfolio, PnL cards, AI agents pages)
site/public/          static site files; app.js is built here
site/wrangler.toml    Cloudflare Pages project, output dir public
plugins/paper-exchange/  Claude Code plugin with the paper-trade-perps skill (.claude-plugin/marketplace.json lists it)
test/                 vitest suites: engine, funding, prices, MCP protocol; live.test.ts hits Hyperliquid
```

## Commands

```sh
npm install
npm run build          # tsup: dist/index.js, dist/cli.js
npm test               # vitest
npm run test:live      # PAPER_LIVE=1, also checks the live Hyperliquid feed
npm run typecheck
npm run dev            # tsx src/cli.ts
npm run build:site     # esbuild site/src/main.ts -> site/public/app.js
npm run dev:site       # build the site, then wrangler pages dev on port 8794
npm run deploy:site    # build and publish to Cloudflare Pages (needs wrangler credentials)
```

Node `^22.20.0` or `>=24.5.0`: accounts are stored with the built-in `node:sqlite`.

## Conventions

- Keep the engine platform-neutral. `site/` imports `src/exchange.ts`, `src/memory-store.ts` and
  `src/prices.ts` directly, so code on those paths must run in a browser as well as Node.
  `src/sqlite-store.ts` loads `node:sqlite` at runtime because bundlers strip the `node:` prefix.
- Never fill at a stale price. When the feed fails, requests that need a price fail with
  `price_unavailable`.
- The accounting identity `equity = starting balance + realized PnL + unrealized PnL` must hold;
  losses never exceed a position's margin, so cash cannot go negative.
- Tool errors are readable and say how to fix the request (`insufficient_balance: Need ...`). Keep
  new errors in that form so an agent can correct itself.
- The only network calls are read-only requests to `api.hyperliquid.xyz`. Do not add wallet,
  signing or real-order code.
- API keys are random 256-bit tokens stored only as SHA-256 hashes. Never log or persist the raw key.
- The HTTP server has no rate limiting and binds to `127.0.0.1` by default; do not change that
  default.
- PnL cards on the site are always watermarked as paper trades.
- Add tests next to the behavior you change; when a simulation rule changes, update the README
  table in the same change.
