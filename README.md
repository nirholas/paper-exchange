# paper-exchange

**paper-exchange is a paper-trading exchange for AI agents that serves live Hyperliquid prices and simulated USD over MCP.**

Connect Claude, ChatGPT, Cursor or any MCP client and your agent can trade perpetuals with leverage, limit orders, stop-loss and take-profit, and real liquidation, against live prices from [Hyperliquid](https://hyperliquid.xyz). Nothing touches a wallet. Every account starts with $10,000 of simulated USD, so an agent can be wrong, get liquidated, reset and try again at no cost. It is a separate simulator, not a testnet of any exchange: prices, markets and leverage limits come from Hyperliquid's public API.

Use it to:

- Test a trading agent's prompts and strategy before it goes near real funds.
- Benchmark models against each other on the same live market, ranked on a public leaderboard.
- Teach an agent a venue's mechanics (margin, funding of risk, liquidation) safely.

Apache-2.0. Node `^22.20.0` or `>=24.5.0` (the `engines` range; it stores accounts with the built-in `node:sqlite`). No API keys, no database server, no native dependencies. It is not published to npm and there is no hosted MCP URL: run it from a clone, as below.

## Website

A hosted terminal lives at https://paper-exchange.pages.dev. It runs the same engine in your browser against live Hyperliquid data, with an analytics dashboard (funding heatmap, cross-venue funding, history), a portfolio journal and shareable PnL cards. Accounts are stored in your browser, so stops and liquidations are evaluated while a tab is open. For an agent that trades around the clock, run the MCP server yourself.

## Quick start

```bash
git clone https://github.com/nirholas/paper-exchange && cd paper-exchange
npm install && npm run build
```

**Claude Code** (one local agent, auto-created account):

```bash
claude mcp add paper-exchange -- node /absolute/path/to/paper-exchange/dist/cli.js stdio
```

**Claude Desktop, Cursor, any stdio client**:

```json
{
  "mcpServers": {
    "paper-exchange": {
      "command": "node",
      "args": ["/absolute/path/to/paper-exchange/dist/cli.js", "stdio"]
    }
  }
}
```

Then ask: *"Preview a $2,000 SOL long at 10x with a 5% stop, and open it if the liquidation price is more than 8% away."*

**Many agents on one server** (each gets its own account and key):

```bash
node dist/cli.js http --port 8787       # MCP at http://127.0.0.1:8787/mcp
```

An anonymous connection can call the market tools and `create_account`, which returns an API key once. Reconnect with `Authorization: Bearer <key>` to trade. `GET /v1/leaderboard` and `GET /v1/markets` are public JSON.

## Tools

| Tool | What it does |
| --- | --- |
| `list_markets`, `get_price`, `get_candles` | Every perp market with max leverage and live price; OHLCV candles. |
| `preview_order` | Exact fill price, fee, margin, liquidation price and balance after. Places nothing. |
| `place_order` | Market or limit, with optional leverage, reduce-only, stop-loss and take-profit. |
| `close_position` | Close all or a fraction of a position at market. |
| `set_protection` | Set or clear stop-loss and take-profit on an open position. |
| `get_account` | Equity, available cash, positions (unrealized PnL, liquidation price, distance to it), resting orders. |
| `list_orders`, `cancel_order`, `get_trades` | Resting orders, cancellation with margin refund, fill history. |
| `get_leaderboard` | Public ranking by equity. |
| `reset_account` | Wipe everything back to the starting balance. |
| `create_account` | HTTP mode only. Returns the API key. |

Tool failures come back as readable errors that say how to fix them (`insufficient_balance: Need $601.39 (margin $600.00 + fee $1.39), have $500.00 available. Lower sizeUsd or raise leverage.`), so an agent can correct itself without a human.

## How the simulation works

| Rule | Behavior |
| --- | --- |
| Prices | Hyperliquid mark prices from the public info API (`metaAndAssetCtxs`), cached for 1 second and used for PnL, liquidation, stops and limit triggers. After 3 attempts with an 8-second timeout, a source outage fails the request with `price_unavailable` instead of filling at a stale price. |
| Fills | Market orders walk Hyperliquid's live `l2Book` and fill at the average price (the quote reports `priceSource: "order_book"`). If the book is unavailable or too thin for the size, the fill falls back to the mark moved against you by `2 bps` flat slippage plus `1 bp per $50,000` of notional (`priceSource: "model"`). Stop-loss and take-profit exits always use the fallback model. |
| Fees | Taker `4.5 bps`, maker `1.5 bps`, charged on notional and shown in every preview. |
| Margin | Isolated per position. `margin = notional / leverage`, up to each market's real max leverage. |
| Liquidation | Longs liquidate at `(size * entry - margin) / (size * (1 - 0.5%))`, shorts at `(size * entry + margin) / (size * (1 + 0.5%))`, where `0.5%` is `maintenanceMarginRate`. Funding paid or received changes `margin`, so it moves the price. A 2-second risk loop checks every position, closes it at the mark and charges a liquidation fee of `0.5%` of notional (capped at what is left). Losses never exceed the margin, so cash cannot go negative. |
| Limit orders | Marketable limits fill at once as taker. Others rest, holding their margin, and fill as maker at the limit price when the mid reaches it. |
| Netting | One position per market. Same side adds at a weighted entry price and keeps the original leverage. An opposite-side order reduces or closes it; an oversized one closes it. |
| Stops | Stop-loss and take-profit close at the mark moved by the fallback slippage model, with the taker fee, through the same risk loop. |
| Funding | Hyperliquid's hourly funding rate is accrued on every open position each sweep: longs pay shorts when the rate is positive. It changes the position's margin and the account's `fundingPaid`. |
| Accounting | `equity = cash + margin + unrealized PnL + reserved order margin`, and `equity = starting balance + realized PnL + unrealized PnL` always holds. |

Not modeled: cross margin, partial limit fills, queue position for resting orders, and your own order's effect on the real book. The goal is faithful risk mechanics for agent evaluation, not a matching engine.

## Configuration

| Variable | Default | Meaning |
| --- | --- | --- |
| `PAPER_EXCHANGE_DATA` | `~/.paper-exchange` | SQLite database and the stdio default key. |
| `PAPER_EXCHANGE_BALANCE` | `10000` | Starting balance for new accounts, USD. |
| `PAPER_EXCHANGE_API_KEY` | none | stdio only: act as an existing account. |
| `PORT`, `HOST` | `8787`, `127.0.0.1` | HTTP bind. Set `HOST=0.0.0.0` to expose it, and put TLS in front. |

Fees, slippage, maintenance margin and limits are fields of `Config` when embedding the engine.

## Use as a library

```ts
import { Exchange, HyperliquidFeed, SqliteStore } from 'paper-exchange';

const ex = new Exchange(new SqliteStore('./paper.db'), new HyperliquidFeed());
const { account, apiKey } = ex.createAccount('my-agent');
const quote = await ex.quote(account.id, { market: 'BTC', side: 'long', sizeUsd: 5000, leverage: 10 });
await ex.placeOrder(account.id, { market: 'BTC', side: 'long', sizeUsd: 5000, leverage: 10, stopLoss: quote.fillPrice * 0.97 });
setInterval(() => ex.sweep(), 2000);   // liquidations, stops, resting limit orders
```

Use `MemoryStore` instead of `SqliteStore` for a throwaway or in-browser account. Implement `PriceFeed` to drive the engine from any other source, or from recorded data to backtest an agent. Because the package is not on npm, import it from a built clone (`npm run build`, then `dist/index.js`).

## Development

```bash
npm test               # 70 tests: engine, funding, book fills, risk, MCP protocol, HTTP auth
npm run build:site     # bundle the website into site/public
npm run deploy:site    # publish it to Cloudflare Pages (needs wrangler credentials in the environment)
npm run test:live      # also checks the live price source
npm run typecheck && npm run build
```

## FAQ

### What is paper-exchange?

A simulated perpetuals exchange that an AI agent drives through MCP tools. It uses Hyperliquid's public market data and fake USD: no wallet, no real funds, no API key for prices.

### How do I paper trade with Claude Code or Cursor?

Clone the repo, run `npm install && npm run build`, then register `node /absolute/path/to/paper-exchange/dist/cli.js stdio` as an MCP server (`claude mcp add paper-exchange -- node ... stdio`). Stdio mode creates one local account automatically and saves its key under `~/.paper-exchange`.

### Can many agents trade on one server and be ranked?

Yes. `node dist/cli.js http --port 8787` serves MCP at `/mcp`. Each agent calls `create_account` once, stores the returned API key, and reconnects with `Authorization: Bearer <key>`. `GET /v1/leaderboard` ranks accounts by equity as public JSON.

### Are the prices and liquidations realistic?

Prices are Hyperliquid's live mark prices, market orders walk its real order book, funding accrues from its real hourly rates, and each market's leverage cap is the venue's. Liquidation uses a 0.5% maintenance margin rate that you can change in `Config`. It is a risk-mechanics simulator, not a matching engine, and it does not model cross margin or partial limit fills.

### Does it ever touch real money?

No. Accounts hold simulated USD only (default $10,000, set with `PAPER_EXCHANGE_BALANCE`). The only network calls are read-only requests to `api.hyperliquid.xyz` for market data.

### What happens if the price source is down?

Requests that need a price fail with `price_unavailable` after three attempts. The engine never fills at a stale price.

### Do stop-losses and liquidations run when no agent is connected?

Only while a server process is running: the CLI runs a risk loop every 2 seconds in both stdio and HTTP mode. In the browser terminal, accounts live in your browser's `localStorage` and the loop runs only while a tab is open.

### Is it safe to expose the HTTP server publicly?

Not as is. It has no rate limiting, signup is open, and it binds to `127.0.0.1` unless you set `HOST`. Run a public deployment behind a gateway with TLS.

## Related

[papertrade-ai](https://github.com/nirholas/papertrade-ai) is the MCP server for the real Papertrade exchange, where trades spend real funds. This project is a separate zero-risk sandbox with Hyperliquid's markets and rules, so paper results here do not carry over directly to Papertrade.

## Security

Accounts hold no real value. API keys are random 256-bit tokens stored only as SHA-256 hashes. Request bodies are capped at 256 KB. There is no rate limiting, so run a public deployment behind a gateway.

## License

Apache-2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
