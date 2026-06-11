# AsterDex Trading Bot

A Bun-powered trading workstation for Aster, GRVT, and Hyperliquid perpetual contracts that ships two production-ready agents: an EMA30 trend follower and a dual-sided market maker. The CLI is built with Ink, synchronises risk state from the exchange, and automatically recovers from restarts or disconnects.

* [Aster 30% Fee Discount Referral Link](https://www.asterdex.com/zh-CN/referral/4665f3)
* [GRVT Fee Discount Referral Link](https://grvt.io/exchange/sign-up?ref=sea)
* [Hyperliquid Fee Discount Referral Link](https://app.hyperliquid.xyz/trade/BTC)

## Highlights
- **Live market data & risk sync** via websocket feeds with REST fallbacks, full reconciliation on restart.
- **Trend engine** featuring EMA30 crossover entries, fixed stop loss, trailing stop, Bollinger bandwidth gate, and profit-lock stepping.
- **Market-making loop** with adaptive quote chasing, loss caps, and automatic order healing.
- **Extensible architecture** decoupling exchange adapters, engines, and the Ink CLI for easy venue or strategy additions.
- **Multi-exchange support** for AsterDex, GRVT, and Hyperliquid exchanges.

## Architecture
The CLI, strategy engines, and exchange adapters are fully decoupled. Strategies talk to a shared order coordinator and a common `ExchangeAdapter` interface, so adding a new venue or strategy never touches the rest of the stack.

```mermaid
flowchart TD
    CLI["index.ts<br/>(Ink CLI / --strategy --silent)"] --> UI["UI Dashboards<br/>TrendApp · MakerApp · OffsetMakerApp"]
    UI --> ENG

    subgraph ENG["Strategy Engines (src/strategy)"]
        TREND["Trend Engine<br/>EMA30 crossover"]
        MAKER["Maker Engine<br/>dual-sided quotes"]
        OFFSET["Offset-Maker Engine"]
    end

    ENG --> COORD["Order Coordinator<br/>(src/core) — locks, retries, rate limit"]
    COORD --> FACTORY["createExchangeAdapter()<br/>(src/exchanges)"]

    FACTORY --> ASTER["Aster Adapter"]
    FACTORY --> GRVT["GRVT Adapter"]
    FACTORY --> HL["Hyperliquid Adapter"]

    ASTER -->|REST + WebSocket| EX(("Exchanges"))
    GRVT -->|REST + WebSocket| EX
    HL -->|REST + WebSocket| EX

    EX -.->|account · orders · depth · ticker · klines| ENG
```

### Trend Strategy Flow
Each poll cycle re-evaluates the EMA30 signal and the live position's risk state:

```mermaid
flowchart TD
    START([Poll tick]) --> READY{Data ready?<br/>account · ticker · depth · klines}
    READY -- no --> WAIT[Wait for snapshots]
    READY -- yes --> POS{Open position?}

    POS -- no --> GATE{Entry gates pass?<br/>cooldown · 1/min · Bollinger width}
    GATE -- no --> WAIT
    GATE -- yes --> CROSS{Price crosses EMA30?}
    CROSS -- "up-cross" --> LONG[Market BUY → open long]
    CROSS -- "down-cross" --> SHORT[Market SELL → open short]
    CROSS -- no --> WAIT

    POS -- yes --> RISK[Manage risk]
    RISK --> SL[Maintain stop loss<br/>+ profit-lock stepping]
    RISK --> TS[Maintain trailing stop]
    RISK --> LOSS{Loss > limit?}
    LOSS -- yes --> CLOSE[Market close<br/>slippage-protected]
    LOSS -- no --> WAIT
    CLOSE --> COOL[Start 60s entry cooldown]
```

## Requirements
- Bun ≥ 1.2 (`bun`, `bunx` available on PATH)
- macOS, Linux, or Windows via WSL (native Windows works but WSL is recommended)
- Node.js is optional unless your environment requires it for tooling

## One-Line Bootstrap (macOS / Linux / WSL)
```bash
curl -fsSL https://github.com/keidev-sol/asterdex-hl-trading-bot/raw/refs/heads/main/setup.sh | bash
```
The script installs Bun, project dependencies, collects Aster API credentials, generates `.env`, and launches the CLI. Prepare your API Key/Secret before running.

## Manual Installation
1. **Clone the repository**
   ```bash
   git clone https://github.com/keidev-sol/asterdex-hl-trading-bot.git
   cd asterdex-hl-trading-bot
   ```
   Alternatively download the ZIP from GitHub and extract it manually.
2. **Install Bun**
   - macOS / Linux: `curl -fsSL https://bun.sh/install | bash`
   - Windows PowerShell: `powershell -c "irm bun.sh/install.ps1 | iex"`
   Re-open the terminal and confirm `bun -v` prints a version.
3. **Install dependencies**
   ```bash
   bun install
   ```
4. **Create your environment file**
   ```bash
   cp .env.example .env
   ```
   Edit `.env` with your exchange credentials and overrides.
5. **Launch the CLI**
   ```bash
   bun run index.ts
   ```
   Use the arrow keys to pick a strategy, `Enter` to start, `Esc` to return to the menu, and `Ctrl+C` to exit.

## Environment Variables
The most important settings shipped in `.env.example` are summarised below:

| Variable | Purpose |
| --- | --- |
| `ASTER_API_KEY` / `ASTER_API_SECRET` | Required Aster exchange credentials |
| `TRADE_SYMBOL` | Contract symbol, defaults to `BTCUSDT` |
| `TRADE_AMOUNT` | Order size in base asset units |
| `LOSS_LIMIT` | Max per-trade loss (USDT) before forced close |
| `TRAILING_PROFIT` / `TRAILING_CALLBACK_RATE` | Trailing stop trigger amount (USDT) and pullback percentage |
| `PROFIT_LOCK_TRIGGER_USD` / `PROFIT_LOCK_OFFSET_USD` | Move the base stop once unrealised PnL exceeds this trigger |
| `BOLLINGER_LENGTH` / `BOLLINGER_STD_MULTIPLIER` | Window size and std-dev multiplier for bandwidth filtering |
| `MIN_BOLLINGER_BANDWIDTH` | Minimum bandwidth ratio required before opening a new position |
| `PRICE_TICK` / `QTY_STEP` | Exchange precision filters for price and quantity |
| `POLL_INTERVAL_MS` | Trend engine polling cadence in milliseconds |
| `MAX_CLOSE_SLIPPAGE_PCT` | Allowed deviation vs mark price when closing |
| `MAKER_*` | Maker strategy knobs: chase threshold, quote offsets, refresh cadence, etc. |

### Exchange Configuration

**AsterDex (Default)**
```bash
EXCHANGE=aster
ASTER_API_KEY=your_aster_api_key
ASTER_API_SECRET=your_aster_api_secret
```

**GRVT**
```bash
EXCHANGE=grvt
GRVT_API_KEY=your_grvt_api_key
GRVT_API_SECRET=your_grvt_wallet_secret
GRVT_SUB_ACCOUNT_ID=your_trading_account_id
```

**Hyperliquid**
```bash
EXCHANGE=hyperliquid
HYPERLIQUID_WALLET_ADDRESS=your_wallet_address
HYPERLIQUID_PRIVATE_KEY=your_private_key
```

To trade on other exchanges, set `EXCHANGE=grvt` or `EXCHANGE=hyperliquid` and populate the respective credentials documented in `.env.example`.

## Common Commands
```bash
bun run index.ts   # Launch the CLI
bun run start      # Same as above
bun run dev        # Development entry point
bun x vitest run   # Execute the Vitest suite
```

## Silent & Background Execution
### Direct silent launch
Skip the Ink menu and start a strategy straight from the CLI:

```bash
bun run index.ts --strategy trend --silent        # Trend engine
bun run index.ts --strategy maker --silent        # Maker engine
bun run index.ts --strategy offset-maker --silent # Offset maker engine
```

### Package scripts
Convenience aliases are exposed in `package.json`:

```bash
bun run start:trend:silent
bun run start:maker:silent
bun run start:offset:silent
```

### Daemonising with pm2
Install `pm2` locally (e.g. `bun add -d pm2`) and launch without a global install:

```bash
bunx pm2 start bun --name asterdex-trend --cwd . --restart-delay 5000 -- run index.ts --strategy trend --silent
```

You can also reuse the bundled scripts:

```bash
bun run pm2:start:trend
bun run pm2:start:maker
bun run pm2:start:offset
```

Adjust `--name`, `--cwd`, or `--restart-delay` to suit your environment and run `pm2 save` if you want the process to auto-start after reboot.

## Testing
Vitest powers the unit tests:
```bash
bun run test
bun x vitest --watch
```

## Troubleshooting
- You need at least 50–100 USDT of capital before deploying a live strategy.
- Set leverage on the exchange beforehand (around 50x is recommended); the bot does not change it for you.
- Keep server/desktop time in sync with real-world time to avoid signature errors.
- Make sure the exchange account is in one-way position mode.
- **Env not loading**: ensure `.env` resides in the repository root and variable names are spelled correctly.
- **Order rejected for precision**: align `PRICE_TICK`, `QTY_STEP`, and `TRADE_SYMBOL` with the exchange filters.
- **Permission or auth errors**: double-check exchange API scopes.
- **Hyperliquid private key security**: use a dedicated trading wallet, not your main wallet's private key.


## Disclaimer
Algorithmic trading carries risk. Validate strategies with paper accounts or small capital first, safeguard your API keys, and only grant the minimum required permissions.

## Contact
For questions or technical support, please contact:
- GitHub: [keidev-sol](https://github.com/keidev-sol)
- Telegram: [@Kei4650](https://t.me/Kei4650)