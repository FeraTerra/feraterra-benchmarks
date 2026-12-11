# 5 Live 0x Whale Execution & Copy-Trade Autopsies (Ready to Post)

> [!NOTE]
> Every number below was pulled live on `2026-12-10` across `250` public fills per wallet from Hyperliquid `userFills` + `l2Book` and Polymarket Data API `activity` + CLOB `/book`. Each `https://feraterra.app/audit?wallet=...&venue=...` link renders a dynamic `1200x630` PNG social card (`og:image` / `twitter:image`) when pasted into X, Reddit, Discord, or Telegram.

## Zero-Social Distribution & Marketplace Channels (No X or Reddit Required)

- **Apify Store Git Repo (`@FeraTerra`):** `https://github.com/FeraTerra/feraterra-apify-actor` (`branch: main`, root `/`)
- **RapidAPI Hub OpenAPI 3.0.3 Spec:** `https://raw.githubusercontent.com/FeraTerra/feraterra-apify-actor/main/rapidapi/openapi-rapidapi.json` (and `https://feraterra.app/openapi.json`)
- **Public GitHub Benchmarks Repo (`@FeraTerra`):** `https://github.com/FeraTerra/feraterra-benchmarks`

---

## Autopsy 1: The 100% Maker BTC Whale That Flips Negative for Copy-Traders Even at `100ms` Lag


```text
Pulled the last 250 public BTC fills (2.53h window, $757,770.90 notional volume) for active Hyperliquid wallet 0x4f965bea84add66023e7ef0458111a1a80e50bb7 to measure maker pick-offs and follower copy-trade drag against live L2 depth.

1. Source Whale Execution (250 fills):
- Role split: 100.0% passive maker fills (+$15.16 in maker fee rebates)
- Realized closed PnL: +$182.37 (+$197.59 raw net after rebates)
- 60-second stale-quote pick-offs: 104 of 250 fills moved against the quote within 60s (-$219.22 gross 60s bleed; +$110.94 net +1m markout across all 250 fills)

2. Follower Copy-Trade Simulation ($1,000/trade clip):
- Whale scaled net PnL: +$65.19
- Your taker copy PnL (2.0s reaction lag): -$64.24
- Passive limit-mirror PnL: -$53.98 (Winner's Curse: fills on reversals, misses clean impulses)
- Total copy friction at 2.0s lag: $129.43 (5.18 bps drag = $117.50 maker-to-taker fee flip + $5.25 spread cross + $6.68 latency drift)

3. Latency Decay Curve ($1,000 clip):
- 100ms lag: -$59.05
- 500ms lag: -$60.90
- 2,000ms lag: -$64.24
- 15,000ms lag: -$75.85
- 60,000ms lag: -$94.15

Takeaway: When a Hyperliquid wallet's edge is 1.46 bps of maker spread capture + rebates, crossing the book as a taker adds ~5 bps of fee + spread friction per turn, wiping 100% of the edge even at 100ms colocation latency.

Live interactive breakdown + L2 copy-sim (zero keys):
https://feraterra.app/audit?wallet=0x4f965bea84add66023e7ef0458111a1a80e50bb7&venue=hyperliquid
```

---

## Autopsy 2: How Thin Polymarket L2 Depth Turns a `+$328.98` Whale Into a `-$9,064.38` Taker Copy Loss


```text
Ran a 250-fill execution and L2 book-walk simulation on active Polymarket trader "cornboy" (0xa1637e689a20a163ff07daab425c610c5ea44dd3, $31,464.56 volume over 1.10h, concentrated in will-bitcoin-reach-56k-december-7-13-2026).

1. Source Whale Execution (250 fills):
- Maker share: 71.6% maker fills ($12.39 in taker fees on the remaining 28.4%; $12.39 recoverable by quoting post-only)
- Net +60s maker markout: +$39.65 (+17.93 bps), with -$51.55 in 60s adverse pick-offs across 8 toxic fills

2. Follower Copy-Trade Simulation ($1,000/trade clip, 2.0s lag):
- Whale scaled net PnL: +$328.98 (+$41.41 raw on smaller native clips)
- Taker copy-bot PnL (2.0s lag): -$9,064.38
- Passive limit-mirror PnL: -$658.12

3. Where the $9,393.36 (375.73 bps) of Copy Drag Came From:
- L2 Order-Book Depth Walk ($1,000 clip sweeping thin levels): $5,942.18
- Bid-Ask Spread Cross: $3,248.01
- Maker-to-Taker Fee Flip: $146.67
- 2.0s Reaction-Lag Drift: $56.50

Takeaway: Most open-source Polymarket copy-trading bots size follower clips in fixed USD ($500-$1,000) without walking live `/book` depth first. Scaling a 71.6%-maker whale up to $1,000 market/IOC clips on thin weekly BTC brackets costs 375 bps per fill in spread + book-walk slippage.

Live wallet audit + L2 depth copy-sim:
https://feraterra.app/audit?wallet=0xa1637e689a20a163ff07daab425c610c5ea44dd3&venue=polymarket
```

---

## Autopsy 3: Taker Copy (`+$60.74`) vs. Passive Limit-Mirror (`-$143.95`) Winner's Curse on a `$1.47M` Hyperliquid BTC Tape


```text
A common question when building whale-following bots is: "Instead of paying taker fees + crossing the spread to copy a whale, why not post a passive limit order at the whale's fill price?"

Here is what happens empirically across 250 consecutive BTC fills ($1,465,414.87 volume in 3.34h) on Hyperliquid wallet 0x1bde1b8df8c5fbc78cab7d76b5bbb5eb270cfdf9:

1. Whale Execution Baseline:
- Realized closed PnL: +$1,059.63 (+$14.65 maker rebates, 100.0% maker fills)
- 60-second stale-quote bleed: -$1,048.91 across 144 picked-off limit fills
- Shock-jump subset (|1m move| >= 18.3 bps): 35 toxic fills accounted for -$551.54 in avoidable adverse loss (+1.01 bps breakeven extra half-spread)

2. Follower Execution Comparison ($1,000/trade clip, 2.0s reaction lag):
- Whale scaled net PnL: +$183.27
- Aggressive Taker Copy PnL: +$60.74 (survives $122.53 / 4.90 bps of fee-flip + spread + L2 walk friction; remains profitable out to 60s lag because underlying trades are multi-minute swings)
- Passive Limit-Mirror PnL: -$143.95 (-$204.69 worse than paying taker fees)

Why passive mirroring inverted from +$60.74 to -$143.95:
When the whale's entry immediately trends in their favor, price runs away and your delayed passive limit order sits unfilled (0% capture on clean momentum winners). You only get 100% filled when price mean-reverts through the whale's entry level, selecting disproportionately for the whale's losing/picked-off fills.

Reproduce via CLI (`pip install feraterra && feraterra copy-sim 0x1bde1b8df8c5fbc78cab7d76b5bbb5eb270cfdf9 --venue hyperliquid --clip-usd 1000 --delay-ms 2000`) or in browser:
https://feraterra.app/audit?wallet=0x1bde1b8df8c5fbc78cab7d76b5bbb5eb270cfdf9&venue=hyperliquid
```

---

## Autopsy 4: `$5,158.09` in Polymarket Taker Fees Turning `+$2,572` Maker Edge Into `-$3,347` Net Loss


```text
Audited 250 recent fills ($726,197.58 notional volume across 31.03h, led by cs2-fut-navi-2026-12-10:NATUS) for high-volume Polymarket wallet 0x549b491ac7f6a675b56ff0a261d147daa73ac0ae.

1. Where Execution Edge Was Won vs. Lost:
- Maker vs. Taker split: 92.4% maker fills, 7.6% taker fills ($212,667.02 taker notional on larger sweeps)
- Net +60s maker markout: +$2,572.29 (+50.09 bps gross passive pricing edge)
- 60s stale-quote pick-offs: 45 passive fills moved against the wallet within 60s for -$1,567.82
- Exchange fees paid on the 7.6% taker volume: $5,158.09 (curved Polymarket fee schedule peaks near p = 0.50)
- Net raw PnL across window: -$3,347.51

2. Counterfactual & Copy-Sim ($1,000 clip, 2.0s lag):
- Routing the $212.7k taker sweeps as post-only maker quotes saves $5,158.09 in direct fee drag
- A 2.0s-lag taker copy-bot following this wallet loses -$9,687.80 ($8,535.38 copy friction: $4,231.03 fee flip + $3,437.26 spread cross + $578.18 L2 book walk + $288.92 latency drift)

Live fill-by-fill execution audit:
https://feraterra.app/audit?wallet=0x549b491ac7f6a675b56ff0a261d147daa73ac0ae&venue=polymarket
```

---

## Autopsy 5 (X Thread / Short-Form Post): `87.6%` Maker Hyperliquid Scalper (`+$37.31` Whale vs. `-$84.71` Copy-Bot)


```text
Before you plug a profitable Hyperliquid 0x address into a copy-trading bot, check its maker % and 60s markout.

Live 250-fill tape (1.31h, $348,278 vol on BTC) for 0x6a072733f7249e6b794cae88c6d3cc7eb756a93c:
- Whale closed PnL: +$50.50 (87.6% maker fills, +$1.51 net fee rebate)
- 60s stale-quote bleed: -$94.63 across 108 picked-off limit fills
- Whale scaled PnL ($1k clip): +$37.31
- Follower Taker Copy PnL (2s lag): -$84.71
- Passive Limit-Mirror PnL: -$62.42
- Breakeven max copy latency: 0 ms ($113.58 maker-to-taker fee flip + $8.91 spread cross = 4.88 bps drag)

Audit or copy-test any Hyperliquid / Polymarket 0x wallet (zero keys):
https://feraterra.app/audit?wallet=0x6a072733f7249e6b794cae88c6d3cc7eb756a93c&venue=hyperliquid
```
