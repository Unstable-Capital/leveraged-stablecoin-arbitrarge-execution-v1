# Leveraged Stablecoin Arbitrage Execution

Off-chain bot that places leveraged trades on DeFi lending protocols based on fluctuations in stable pair prices.

> [!IMPORTANT]
> This is the **demo repository**. Active development continues in a private v2 repo with the following additional features already implemented.

## What's New in v2

- **Multi-Protocol Lending** — Seamlessly operates across Aave and Morpho Blue lending markets, automatically discovering and selecting optimal markets based on liquidity and yield. Supports both leveraged borrowing and passive vault earning strategies simultaneously, maximizing capital efficiency across protocols.

- **Flash Loan Execution Engine** — Executes leveraged trades atomically in a single transaction using zero-fee flash loans. Supports combined operations (e.g., close one position and open another) without intermediate idle states, ensuring capital is always working.

- **Smart DEX Aggregation** — Queries multiple DEX aggregators in parallel with a race-to-threshold architecture that returns the best-priced quote as fast as possible. Quotes are ranked net of gas costs, with automatic fallback to the next-best route if the top quote fails on-chain.

- **Adaptive Slippage System** — Learns from historical trade outcomes to dynamically tune slippage tolerance per aggregator, tightening for reliable routes and loosening where needed — improving execution quality over time.

- **Multi-Market Position Management** — Detects and automatically unwinds positions spread across multiple lending markets, prioritizing the safest exit sequence to minimize risk during rebalancing.

- **High-Performance Signal Pipeline** — Rust-compiled WASM module accelerates core statistical computations (~14x faster than JS). Combined with RPC call batching, WebSocket block streaming, and aggressive caching, the system achieves low-latency signal detection and execution.

- **Data Collection & Backtesting Mode** — Runs the full signal pipeline against live market data without executing trades, sweeping multiple parameter combinations in real time and logging results for offline strategy analysis and optimization.

- **Pluggable Strategy Architecture** — Modular design allows swapping statistical methods, slippage modes, and aggregation strategies at the configuration level without code changes, supporting rapid experimentation across different market conditions.

- **Interactive Management Terminal** — Built-in REPL with 15+ commands for live monitoring, quote testing, signal injection, runtime configuration changes, and position inspection — all without restarting the system.

- **End-to-End Execution Profiling** — Built-in cycle-level timing analysis traces every phase of the execution pipeline, enabling continuous performance monitoring and bottleneck identification in production.

---

# Quick Start

This repo executes Uniswap V3 data collection, Lido state tracking, swap execution, and aggregator-powered trades. The main entry point is `index.js`, which can be driven entirely from `config.csv` so you can monitor multiple pools with a single command.

### Requirements
- Node.js 18+ and npm.
- Access to RPC + WebSocket endpoints for Base, Ethereum mainnet, and Arbitrum (QuickNode or similar).
- A funded wallet set through `WALLETS_JSON` (array of `{ sk, pk }` objects) in `.env`.

### 1. Install dependencies
```bash
npm install
```

### 2. Configure environment
Populate `.env` (see the committed sample) with the following keys:

| Key | Purpose |
| --- | --- |
| `RPC_URL_{CHAIN}` / `WS_RPC_URL_{CHAIN}` | HTTPS and WebSocket RPC endpoints per chain (`BASE`, `MAINNET`, `ARBITRUM`). |
| `UNISWAP_SUBGRAPH_URL_{CHAIN}` | The Graph endpoints for Uniswap V3 on each chain. |
| `LIDO_SUBGRAPH_URL`, `LIDO_ADDRESS`, `LIDO_FILE` | Used when `requireLido` is enabled for a pair. |
| `WALLETS_JSON` | JSON array of signing wallets; `walletIndex` selects the entry. |

### 3. Define trading pairs via `config.csv`
`index.js` reads a row per pool when launched with `--config-csv`. Every column below is required:

| Column | Meaning |
| --- | --- |
| `chain` | `base`, `mainnet`, or `arbitrum`. |
| `token0`, `token1` | Token addresses as expected by the pool. |
| `poolAddress` | Uniswap V3 pool contract. |
| `timeWindowDays` | Lookback window for historical analysis. |
| `highPercentile`, `lowPercentile` | Percentile bands that gate the mean-reversion signal. |
| `binSize` | Seconds per aggregation bucket. |
| `walletIndex` | Index into `WALLETS_JSON`. |
| `requireLido` | `true` to also fetch/merge Lido data for that pair. |
| `safetyMarginPercent` | Buffer below the liquidation LTV. |
| `roundingMarginPercent` | Extra cushion when rounding borrow targets. |
| `targetNumTrades` | Number of desired leverage/deleverage cycles to fully leverage/deleverage a token, used for computing LTV. |
| `approveToken` | Whether to push token approvals before each swap. |
| `rollingRateLimitPeriodSec` / `rollingRateLimitNumRequest` | RPC throttling window and max calls (must match for all rows and should be specific to RPC provider). |
| `logFile` | `true` to write a per-pair log file inside the timestamped run folder; `false` to print to console. |

See committed `config.csv` for an example.

### 4. Run the trade executor
```bash
node index.js --config-csv
```
This command will:
1. Backfill historical swaps and (optionally) Lido data for each row.
2. Start websocket listeners for live swaps.
3. Evaluate the mean-reversion signal and dispatch trades via `services/executor.js`.
4. Persist NDJSON data plus logs under a timestamped folder in the repo root.

**Direct CLI mode:** You can skip `config.csv` by repeating flags for each pair:
```bash
node index.js \
  --chain base \
  --token0 0xc1CBa3fCea344f92D9239c08C0568f6F2F0ee452 \
  --token1 0x4200000000000000000000000000000000000006 \
  --pool-address 0x20E068D76f9E90b90604500B84c7e19dCB923e7e \
  --time-window 14 \
  --high-percentile 60 \
  --low-percentile 40 \
  --bin-size 60 \
  --wallet-index 0 \
  --require-lido true \
  --safety-margin 2 \
  --rounding-margin 0.1 \
  --target-num-trades 3 \
  --approve-token false \
  --rolling-rate-limit-period-sec 60 \
  --rolling-rate-limit-num-request 30 \
  --log-file true
```
Repeat the block to monitor multiple pools in one process.

### 5. Aggregator CLI for manual swaps
The `aggregator/cli.js` binary exposes quote + swap helpers that share the same wallet parsing logic:

```bash
# Quote from a supported adapter (currently only kyberswap is supported)
node aggregator/cli.js quote \
  --protocol kyberswap \
  --chain base \
  --from 0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2 \
  --to   0x7f39c581f595b53c5cb19bd0b3f8da6c935e2ca0 \
  --amount 1e18 \
  --slippage 0.3

# Build + sign a swap
node aggregator/cli.js swap \
  --protocol kyberswap \
  --chain base \
  --from 0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2 \
  --to   0x7f39c581f595b53c5cb19bd0b3f8da6c935e2ca0 \
  --amount 1e18 \
  --wallet-index 0 \
  --approve-token
```

# Repo Structure

- `config/` – Declarative endpoints (`rpcConfig.js`, `websocketConfig.js`, `historicalConfig.js`), token + address maps, and `config.csv` example.
- `services/` – All runtime logic: historical backfillers (`fetchHistorical*.js`), websocket subscribers, the `executor`, `meanRevertSignal`, rate limiting, logging, and wallet helpers.
- `aggregator/` – Modular swap aggregator with adapters (`adapters/*.js`), transaction utilities (`utils/`), and CLI entrypoint.
- `leverage/` – Aave-specific contract initializers and `(de)leverage` functions for leveraged trading, plus `utils.js` used for LTV math.
- `index.js` – Executor that wires configs, data fetchers, signals, and execution together. Accepts either CLI flags or `config.csv`.
- `config.csv` – Source of truth for pools you want to monitor; consumed automatically when `--config-csv` is supplied.

