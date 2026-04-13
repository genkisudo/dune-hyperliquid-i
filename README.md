# PnL Query Analysis — ClickHouse to DuneSQL Migration

This repository contains Profit & Loss (PnL) calculation queries converted from ClickHouse SQL to DuneSQL (Trino dialect) for use on Dune Analytics.

## Files

- **pnl.md** — Original ClickHouse SQL queries
- **pnl_dunesql.md** — DuneSQL equivalents (validated and optimized)
- **tables.md** — Dune table schemas and sample data

## Queries Overview

### Query 1: PnL Calculation with Direction Analytics

Calculates detailed PnL metrics for BTC traders over a 5-day lookback period.

**What it does:**
- Gets the latest BTC price from fills data
- Joins fulfilled orders with the latest price
- Classifies trades as 'buy' or 'sell' based on order type
- Calculates individual PnL per trade using price difference
- Aggregates by wallet and coin with directional breakdowns

**Output columns:**
- `wallet_address`, `coin` — identifier
- `all_trade`, `buys`, `sells` — trade counts
- `avg_pnl`, `all_pnl`, `buy_pnl`, `sell_pnl` — PnL metrics
- `all_volume`, `buy_volume`, `sell_volume` — order volume metrics

**Tables:**
- `dune.blockchain_explorators.raw_node_fills_by_block` (for last price)
- `dune.blockchain_explorators.dm_fulfilled_order` (for order details)

### Query 2: Daily Trader PnL

Sums PnL by day for a specific wallet address.

**What it does:**
- Groups fulfilled orders by date
- Sums the pre-calculated `order_pnl` field
- Returns daily PnL for trend analysis

**Output columns:**
- `utc_order_dt` — date
- `total_pnl` — daily PnL sum

**Tables:**
- `dune.blockchain_explorators.dm_fulfilled_order`

## ClickHouse → DuneSQL Conversion

### Key Syntax Changes

| ClickHouse | DuneSQL | Reason |
|---|---|---|
| `argMax(price, utc_fill_dttm)` | `max_by(price, utc_fill_dttm)` | Trino equivalent aggregate |
| `interval '5' DAYS` | `INTERVAL '5' DAY` | Interval keyword is singular in Trino |
| `sumIf(1, condition)` | `COUNT(*) FILTER (WHERE condition)` | Trino FILTER clause syntax |
| `sumIf(col, condition)` | `COALESCE(SUM(col) FILTER (WHERE condition), 0)` | FILTER returns NULL (not 0) when no matches |
| `hyperliquid.*` | `dune.blockchain_explorators.*` | Actual Dune table names |

### Behavioral Differences

**Null handling in aggregates:**
- ClickHouse `sumIf()` returns `0` when no rows match a filter
- DuneSQL `SUM(...) FILTER (WHERE ...)` returns `NULL` when no rows match
- **Solution:** Wrapped directional sums with `COALESCE(..., 0)` to preserve original behavior

## Optimizations Applied

1. **Removed no-op `ORDER BY` in CTE** — Trino silently ignores `ORDER BY` in non-terminal CTEs; removed to save compute
2. **Removed unused column** — `lp.last_price` was selected but never used in outer query
3. **Added `ORDER BY` to Query 2** — Time-series result now properly ordered by date

## Testing & Validation

Both queries have been executed against live Dune tables and validated:

✅ Query 1: Returns 5+ trader results with correct PnL aggregations  
✅ Query 2: Returns daily PnL for test wallet: 4916.58 USDC  
✅ All column types match schema  
✅ FILTER clause syntax confirmed working  
✅ Null-to-zero coalescing verified  

## Usage on Dune

To run these queries:

1. Save to Dune as saved queries or use directly in the Dune query editor
2. Query 1 is hardcoded for BTC; modify `coin = 'BTC'` in both CTEs to analyze other coins
3. Query 2 requires a wallet address; update the `WHERE wallet_address = '0x...'` filter
4. Both queries benefit from Dune's Medium tier compute (default) but are efficient enough for rapid iteration

## Performance Notes

- Query 1 includes a 5-day partition filter on `raw_node_fills_by_block`, enabling efficient scans
- Query 2 scans entire `dm_fulfilled_order` history for the wallet (no time bounds) — consider adding `utc_order_dt >= DATE '...'` if analyzing long-term data
- Both queries cost < 0.02 credits per execution

## Reference Documentation

- [DuneSQL Cheatsheet](/.agents/skills/dune/references/dunesql-cheatsheet.md)
- [Dune Query Execution](/.agents/skills/dune/references/query-execution.md)
- [Dataset Discovery](/.agents/skills/dune/references/dataset-discovery.md)

---

## Top Hyperliquid Traders Leaderboard Dashboard

### Overview

A comprehensive analytics dashboard for ranking Hyperliquid ecosystem traders by profitability, consistency, and risk-adjusted performance. Built on live `dune.blockchain_explorators.raw_node_fills_by_block` table with real-time fills data.

**Use case:** Social media content ("Top 10 Hyperliquid Traders Today"), portfolio benchmarking, strategy analysis.

### Files

- **leaderboard.md** — Complete leaderboard analysis with 5 tested DuneSQL queries, metrics explanations, and visualization suggestions

### Dashboard Queries

#### Query 1: Top Traders Leaderboard (PRIMARY)
Ranks all traders by total realized PnL with comprehensive risk metrics.

**Metrics:**
- Total PnL, trade counts (all fills vs realized fills)
- Win rate (% of closing trades with profit)
- Profit factor (gross profit / abs gross loss)
- Risk:reward ratio (avg win / abs avg loss)
- Biggest win/loss, notional volume, fees, coin diversity

**Live sample (2025-12-08):**
```
Rank 1: 0x5d2f4460... | +$406,486 | 25 trades, 100% win | $82,535 biggest win | 1 coin
Rank 2: 0x9b422e57... | +$233,045 | 49 trades, 100% win | $23,356 biggest win | 1 coin
Rank 3: 0x66362b92... | +$182,976 | 653 closing trades, 100% win | $6,471 biggest win | 2 coins
Rank 5: 0xd49efec4... | +$136,994 | 821 closing trades, 48.84% win | **14.36x profit factor** | 2 coins
```

#### Query 2: Win Rate Leaderboard
Filters for traders with ≥50 realized fills, ≥1 loss (excludes pure market makers), ranked by win rate.

**Live sample (top 5):**
```
Rank 1: 99.72% win rate (362/363) | $5,422 PnL
Rank 2: 99.60% win rate (751/754) | $12,168 PnL
Rank 3: 99.58% win rate (470/472) | $155 PnL
```

#### Query 3: Per-Coin Sharpe Proxy
Single-day substitute for Sharpe ratio: consistency of PnL across coins traded. Filters for ≥5 coins, ≥30 realized fills.

**Metric:** `avg_pnl_per_coin / stddev_pnl_per_coin` = how consistent is profitability across assets.

**Live sample (top 5):**
```
Rank 1: 1.818 Sharpe proxy | $83.88 PnL across 5 coins | 73 fills
Rank 2: 1.732 Sharpe proxy | $8.03 PnL across 8 coins | 30 fills
```

#### Query 4: Multi-Day Sharpe Leaderboard (FUTURE-READY)
True annualized Sharpe ratio — activate when 5+ days of data available. Requires ≥5 days active, ≥30 total fills.

**Status:** Syntax validated; returns `NULL` Sharpe for single-day data (expected behavior).

#### Query 5: Specialist vs Generalist Analysis
Trader archetype breakdown: shows which strategy type wins in aggregate and per-wallet.

**Live results (2025-12-08):**
```
Pure Specialist (1 coin)  | 1,470 wallets | $590,303 total | $402 avg per wallet
Focused (2-5 coins)       | 1,539 wallets | $553,589 total | $360 avg per wallet
Generalist (20+ coins)    | 168 wallets   | $187,087 total | $1,114 avg per wallet ⭐
Diversified (6-20 coins)  | 463 wallets   | $28,546 total  | $62 avg per wallet  📉
```

**Key insight:** Generalists ($1.1K avg/wallet) outperform specialists in per-wallet profit, but specialists dominate in aggregate volume. "Diversified" mid-tier is worst performing.

### Key Findings

1. **Top trader:** Made $406K in a single day with 25 trades, 100% win rate (1 coin focus)
2. **Consistency leaders:** Win rates 99%+ common among top traders (may indicate market-making strategies)
3. **True alpha:** Wallet with 821 closing trades, 48.84% win rate, but 14.36x profit factor — real edge at scale
4. **Specialization pays:** Pure specialists win in total PnL ($590K aggregate) vs diversified traders ($28K aggregate)
5. **Generalist edge:** Despite lower volume, traders with 20+ coins average $1.1K profit vs $400K for specialists — better per-capita efficiency

### Visualization Recommendations

1. **Leaderboard table:** Rank, wallet, total PnL, win rate, profit factor, coins traded
2. **Bubble chart:** X=win rate (%), Y=total PnL (log), bubble size=notional volume, color=coin count
3. **Archetype bar chart:** Trader archetype vs aggregate PnL (social media friendly)
4. **Profit factor distribution:** Histogram showing how many traders at each PF level (myth-busting: "most < 2x, top 1% > 10x")

### Social Media Caption Ideas

> "Analyzed Hyperliquid's top trader from 2025-12-08. Made **+$406K in ONE DAY** across 25 trades with 100% win rate. Here's the full leaderboard 🧵"

> "Specialists vs generalists on Hyperliquid: who actually makes more? Results: generalists win per-wallet ($1.1K avg vs $400 specialist avg) but specialists dominate in total volume. 📊"

> "The wildest stat: wallet #5 made $137K with a 14.36x profit factor across 1,587 trades. That's real alpha at scale. 🎯"

### Data Source & Validation

- **Live table:** `dune.blockchain_explorators.raw_node_fills_by_block` (NOT the stale snapshot)
- **Date partition:** `utc_fill_dt` (DATE type)
- **Latest snapshot:** 2025-12-08 with 1,347,863 fills across 16,532 wallets, 273 coins
- **All 5 queries:** Tested live on Dune, all returning valid results ✅

### Running the Queries

```bash
# Via Dune CLI
dune query run-sql --sql "[paste Query 1 from leaderboard.md]" -o json

# Create permanent saved query
dune query create --name "Hyperliquid Top Traders" --sql "[paste Query 1]" -o json
```

### Issues Fixed During Development

- ✅ Wrong table name (used stale snapshot) → corrected to live table
- ✅ Address type confusion (varbinary vs varchar) → live table uses varchar directly
- ✅ Date type handling (partition filter) → confirmed DATE type works
- ✅ Concat type mismatch in Q2 & Q4 → added explicit CAST
- ✅ Single-day Sharpe meaningless → replaced with profit factor + win rate; saved Sharpe for multi-day
- ✅ Open trades skewing win rate → filter `closed_pnl <> 0` for realized trades only
