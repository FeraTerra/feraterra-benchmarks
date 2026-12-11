# Fera Terra Benchmarks: The "Touch = Fill" Backtest Illusion (`v1.3.3`)

> **Empirical Study (Dec 2026):** [5 Live 250-Fill Hyperliquid & Polymarket Whale Execution & Copy-Trade Autopsies](WHALE_COPY_TRADING_AUTOPSIES.md) (maker-to-taker fee flips, thin CLOB L2 book-walk slippage, and passive limit-mirror Winner's Curse).

[![Fera Terra C++23 CI-Gate Demo](https://github.com/FeraTerra/feraterra-benchmarks/actions/workflows/ci-gate.yml/badge.svg)](https://github.com/FeraTerra/feraterra-benchmarks/actions/workflows/ci-gate.yml)
[![PyPI version](https://img.shields.io/pypi/v/feraterra?color=10b981&label=PyPI%20feraterra)](https://pypi.org/project/feraterra/)
[![Live Sandbox](https://img.shields.io/badge/Live_C%2B%2B23_Sandbox-feraterra.app-38bdf8)](https://feraterra.app/tearsheet)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/FeraTerra/feraterra-benchmarks/blob/main/tardis_hyperliquid_l3_replay.ipynb)

Reproducible order-book execution benchmarks for **Polymarket** (`py-clob-client`), **Hyperliquid** (`hyperliquid-python-sdk`), and Rust/Go/Python market-making bots using **[Fera Terra](https://feraterra.app)** (`pip install feraterra`).

---

## Why Naive Paper Trading Overstates Bot PnL

Standard OHLCV and L2 mid-price backtesters make two physical errors on CLOB venues:

1. **Zero Queue-Ahead (`queue_ahead_lots = 0`):** Assuming a passive limit order fills the instant the market trades at your price, ignoring the resting institutional liquidity already ahead of you in Price-Time (FIFO) priority.
2. **Instantaneous Cancellations (`0 ms`):** Assuming stale quotes vanish in `0 ms` before informed toxic flow sweeps the book during news shocks or funding liquidations.

Fera Terra runs a **native C++23 Price-Time FIFO L3 matching engine** alongside a **parallel Naive Paper Tracker** on the exact same market tape to measure the dollar gap directly:

| Scenario (`FED-CUT-YES` News Shock, `140 ms` Cancel Latency) | Naive `Touch = Fill` Paper Sim | Fera Terra C++23 L3 FIFO Engine |
| :--- | :---: | :---: |
| **Net Strategy PnL** | `+$154.05` (`38` fills) | `-$244.67` (`24` fills) |
| **Backtest Illusion Gap** | Baseline | **`$398.72` overstated PnL** |
| **Queue-Blocked Non-Fills** | `0` (ignored) | `22+` missed passive fills |
| **In-Flight Cancel-Lag Snipes** | `0` (ignored) | `9+` toxic adverse pick-offs |

Try dragging cancellation latency live in your browser at **[https://feraterra.app/#playground](https://feraterra.app/#playground)**.

### Two-Book Polymarket `YES + NO < $1.00` Complement Arbitrage Legging Illusion

Naive arbitrage scripts assume both legs fill atomically whenever `ask_YES + ask_NO < $1.00`. Driving two synchronized `BoundedClaim` books inside one shared-clock C++23 `ArenaShadowClob` against `12 ms` competing snipers (`52` steps, `simultaneous_ioc`, `150 bps` min edge):

| Execution Regime | Naive Atomic 2-Leg Sim | Real C++23 L3 Two-Book Engine | Paired vs. Legged Cycles |
| :--- | :---: | :---: | :---: |
| **`2 ms` Low-Latency VPS Bot** | `+$4.57` | **`+$4.57`** | `6` paired / `0` legged (`0.0%` fail) |
| **`35 ms` Retail Cloud Python Bot** | `+$4.57` | **`-$5.43`** (`$10.00` illusion gap) | `0` paired / `6` legged (`100.0%` fail) |

Test two-book arbitrage & live Polymarket / Hyperliquid venue books interactively at **[https://feraterra.app/tools/arbitrage-legging-calculator](https://feraterra.app/tools/arbitrage-legging-calculator)**.

---

## Reproduce Locally in 15 Seconds (`$0` Free Hobby Tier)

Prebuilt binary wheels ship for **Linux (`x86_64` / `arm64`)**, **macOS (`Apple Silicon + Intel Universal2`)**, and **Windows (`x64`)** with no C++ compiler needed:

```bash
pip install -U feraterra
feraterra doctor

git clone https://github.com/FeraTerra/feraterra-benchmarks.git
cd feraterra-benchmarks

# Run the built-in Polymarket news-shock L3 FIFO starter benchmark (free on $0 Hobby):
feraterra benchmark \
  --pack polymarket_news_shock \
  --bot bots/passive_skew_mm.py \
  --cancel-latency-ms 140 \
  --html-out starter_report.html

# Record a live WebSocket L2 order-book tape and replay deterministically:
feraterra capture --venue hyperliquid --symbol BTC --duration-sec 20 --out btc_live.trace.jsonl
feraterra replay \
  --trace traces/polymarket_fed_cut_shock.trace.jsonl \
  --bot bots/passive_skew_mm.py \
  --html-out report.html
```

---

## Live Shadow-CLOB Against Real Venue Data (`127.0.0.1`)

Point your unmodified `py-clob-client` (Polymarket), `hyperliquid-python-sdk`, Rust, Go, or TypeScript bot at `http://127.0.0.1:8085` (`ws://127.0.0.1:8086/ws`) with zero API keys or wallet private keys required:

```bash
# Hyperliquid live BTC Shadow-CLOB + Diagnostics UI on http://127.0.0.1:8090 ($0 Hobby; pass BTC,ETH,SOL on Pass/Indie/Pro)
feraterra up --venue hyperliquid --symbols BTC --cancel-latency-ms 120

# Polymarket live top active binary market ($0 Hobby; pass --auto-top-markets 4 on Pass/Indie/Pro)
feraterra up --venue polymarket --auto-top-markets 1 --cancel-latency-ms 140
```

---

## Automated Pull-Request CI Gate (`.github/workflows/ci-gate.yml`)

See [`.github/workflows/ci-gate.yml`](.github/workflows/ci-gate.yml) in this repository for a live GitHub Actions pipeline gating bot pull requests against 5-sigma microstructure crash packs (`feraterra ci-gate`).

- **Setup & Operations Manual:** [https://feraterra.app/docs](https://feraterra.app/docs)
- **Website & Pricing:** [https://feraterra.app](https://feraterra.app)
- **PyPI Package:** [https://pypi.org/project/feraterra/](https://pypi.org/project/feraterra/)
- **Remote HTTP MCP Server:** `claude mcp add --transport http feraterra https://mcp.feraterra.app/mcp`
- **LLM Manifest:** [https://feraterra.app/llms.txt](https://feraterra.app/llms.txt)

---

## Live Market Scanner, `0x` Whale Copy-Sim & Wallet Auto-Tuner (`v1.3.3+`)

- **Live L2 Book-Walk Funding Carry & Arbitrage Scanner:** [https://feraterra.app/tools/live-market-scanner](https://feraterra.app/tools/live-market-scanner)
- **Browser Execution Audit & `0x` Whale Copy-Sim (Zero Keys):** [https://feraterra.app/audit](https://feraterra.app/audit)
- **Two-Book Arbitrage & Basis Legging Simulator:** [https://feraterra.app/tools/arbitrage-legging-calculator](https://feraterra.app/tools/arbitrage-legging-calculator)
- **CLI Quick Commands:**
  ```bash
  feraterra scan --venue all --direction positive --clip-usd 5000
  feraterra audit 0xYourWalletAddress --venue auto
  feraterra copy-sim 0xTargetWhaleAddress --venue auto --latency-ms 250,1000,3000
  feraterra tune 0xYourWalletAddress --venue auto
  feraterra arb-sim --scenario polymarket_complement_arb --live --order-latency-ms 35
  feraterra guard --venue hyperliquid --symbols BTC --port 8087
  ```
