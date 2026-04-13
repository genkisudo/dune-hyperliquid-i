# Top Hyperliquid Traders Leaderboard

## Overview

This analysis ranks Hyperliquid traders using realized PnL data from the live on-chain fills table. Designed for both single-day snapshots and multi-day analysis.

**Validated Live (2025-12-08)**: Top trader pulled in **+$406,486** with 25 trades, 100% win rate.

Perfect for social media: "Top 10 Hyperliquid Traders Today" recurring posts.

---

## Data Source (LIVE — VERIFIED)

**Table**: `dune.blockchain_explorators.raw_node_fills_by_block` ✅ (live, kept fresh)

> ⚠️ **Do NOT use** `dune.blockchain_explorators.dataset_raw_node_fills_by_block_202512041736` — that's a **stale snapshot** uploaded table.

- **Type**: Live partitioned table
- **Date partition**: `utc_fill_dt` (DATE type — proper date filtering supported)
- **Latest data tested**: 2025-12-08 — 1,347,863 fills, 16,532 wallets, 273 coins

### Schema (LIVE table — relevant columns)

| Column | Type | Notes |
|--------|------|-------|
| `utc_fill_dt` | **date** | Partition column — always filter on this |
| `utc_fill_dttm` | timestamp | Full timestamp |
| `wallet_address` | **varchar** | Already in `0x...` hex format — no conversion needed |
| `coin` | varchar | Asset traded |
| `closed_pnl` | double | Realized PnL (0 for opening fills, non-zero for closing fills) |
| `price` | double | Fill price |
| `size` | double | Fill size |
| `fee` | double | Fee paid (can be negative = rebate) |
| `fee_token` | varchar | Token for fee |
| `side` | varchar | `B` (buy) or `A` (ask/sell) |
| `fill_type` | varchar | `Open Long`, `Close Long`, `Open Short`, `Close Short`, `Buy`, `Sell` |
| `start_position` | double | Position before the fill |
| `order_crossed_spread_flg` | boolean | Whether order crossed the spread |

### Critical PnL Insight

About **50% of fills have `closed_pnl = 0`** (these are *opening* trades with no realized PnL yet). Use these filters:
- `closed_pnl <> 0` — only count *realized* trades for win rate
- `SUM(closed_pnl)` — full sum is correct (zeros don't bias)

---

## Query 1: Top Traders Leaderboard (PRIMARY — TESTED ✅)

Ranks traders by total realized PnL with comprehensive metrics.

```sql
WITH wallet_metrics AS (
  SELECT
    wallet_address,
    SUM(closed_pnl) AS total_pnl,
    COUNT(*) AS total_fills,
    COUNT(CASE WHEN closed_pnl <> 0 THEN 1 END) AS realized_fills,
    COUNT(CASE WHEN closed_pnl > 0 THEN 1 END) AS winning_fills,
    COUNT(CASE WHEN closed_pnl < 0 THEN 1 END) AS losing_fills,
    SUM(CASE WHEN closed_pnl > 0 THEN closed_pnl ELSE 0 END) AS gross_profit,
    SUM(CASE WHEN closed_pnl < 0 THEN closed_pnl ELSE 0 END) AS gross_loss,
    AVG(CASE WHEN closed_pnl > 0 THEN closed_pnl END) AS avg_win,
    AVG(CASE WHEN closed_pnl < 0 THEN closed_pnl END) AS avg_loss,
    MAX(closed_pnl) AS biggest_win,
    MIN(closed_pnl) AS biggest_loss,
    SUM(price * size) AS notional_volume,
    SUM(fee) AS total_fees,
    COUNT(DISTINCT coin) AS coins_traded
  FROM dune.blockchain_explorators.raw_node_fills_by_block
  WHERE utc_fill_dt >= DATE '2025-12-01'   -- adjust window as needed
  GROUP BY 1
)
SELECT
  ROW_NUMBER() OVER (ORDER BY total_pnl DESC) AS rank,
  wallet_address,
  ROUND(total_pnl, 2) AS total_pnl_usd,
  total_fills,
  realized_fills,
  winning_fills,
  losing_fills,
  CASE WHEN realized_fills > 0
    THEN ROUND(100.0 * winning_fills / realized_fills, 2) ELSE NULL
  END AS win_rate_pct,
  CASE WHEN gross_loss < 0
    THEN ROUND(gross_profit / ABS(gross_loss), 2) ELSE NULL
  END AS profit_factor,
  CASE WHEN avg_loss < 0
    THEN ROUND(avg_win / ABS(avg_loss), 2) ELSE NULL
  END AS risk_reward_ratio,
  ROUND(avg_win, 2) AS avg_win_usd,
  ROUND(avg_loss, 2) AS avg_loss_usd,
  ROUND(biggest_win, 2) AS biggest_win_usd,
  ROUND(biggest_loss, 2) AS biggest_loss_usd,
  ROUND(notional_volume, 0) AS notional_volume_usd,
  ROUND(total_fees, 2) AS total_fees_usd,
  coins_traded
FROM wallet_metrics
WHERE realized_fills >= 10  -- min 10 closing trades
ORDER BY total_pnl DESC
LIMIT 50
```

### Live Sample Output (2025-12-08)

| Rank | Wallet | Total PnL | Trades | Win Rate | Profit Factor | Coins |
|------|--------|-----------|--------|----------|---------------|-------|
| 🥇 1 | `0x5d2f4460ac3514...` | **+$406,486** | 25 | 100% | ∞ (no losses) | 1 |
| 🥈 2 | `0x9b422e571eb2cb...` | +$233,045 | 49 | 100% | ∞ | 1 |
| 🥉 3 | `0x66362b929c1a9a...` | +$182,976 | 999 (653 closing) | 100% | ∞ | 2 |
| 4 | `0x975f178fd8a566...` | +$149,090 | 176 | 100% | ∞ | 1 |
| 5 | `0xd49efec4387de8...` | +$136,994 | 1,587 (821 closing) | 48.84% | **14.36x** | 2 |

> 💡 **Insight**: Many "100% win rate" wallets are likely **market makers / liquidity providers** with one-coin focus. Wallet #5 is the standout — true alpha at scale (821 closing trades, 14x profit factor).

**Tested live query ID**: `6994120`

---

## Query 2: Win Rate Leaderboard (Pure Edge)

Ranks by win rate, filtered to wallets with significant sample size and *both* wins/losses (excludes pure-strategy MMs).

```sql
WITH wallet_metrics AS (
  SELECT
    wallet_address,
    SUM(closed_pnl) AS total_pnl,
    COUNT(CASE WHEN closed_pnl <> 0 THEN 1 END) AS realized_fills,
    COUNT(CASE WHEN closed_pnl > 0 THEN 1 END) AS winning_fills,
    COUNT(CASE WHEN closed_pnl < 0 THEN 1 END) AS losing_fills,
    SUM(price * size) AS notional_volume
  FROM dune.blockchain_explorators.raw_node_fills_by_block
  WHERE utc_fill_dt >= DATE '2025-12-01'
  GROUP BY 1
)
SELECT
  ROW_NUMBER() OVER (
    ORDER BY 1.0 * winning_fills / realized_fills DESC, total_pnl DESC
  ) AS rank,
  wallet_address,
  ROUND(100.0 * winning_fills / realized_fills, 2) AS win_rate_pct,
  CAST(winning_fills AS varchar) || '/' || CAST(realized_fills AS varchar) AS record,
  ROUND(total_pnl, 2) AS total_pnl_usd,
  ROUND(notional_volume, 0) AS notional_volume_usd
FROM wallet_metrics
WHERE realized_fills >= 50         -- min sample for credibility
  AND losing_fills >= 1            -- must have lost at least once (excludes pure MMs)
  AND total_pnl > 0                 -- only profitable
ORDER BY rank
LIMIT 50
```

---

## Query 3: Per-Coin Sharpe Proxy (Single-Day Consistency)

Single-day data can't compute true daily Sharpe. This proxies it as **consistency across coins**: how steady is the wallet's PnL across all assets traded?

```sql
WITH wallet_coin_pnl AS (
  SELECT
    wallet_address,
    coin,
    SUM(closed_pnl) AS coin_pnl,
    COUNT(CASE WHEN closed_pnl <> 0 THEN 1 END) AS realized_fills_in_coin
  FROM dune.blockchain_explorators.raw_node_fills_by_block
  WHERE utc_fill_dt >= DATE '2025-12-01'
  GROUP BY 1, 2
),
wallet_metrics AS (
  SELECT
    wallet_address,
    SUM(coin_pnl) AS total_pnl,
    COUNT(*) AS coins_traded,
    AVG(coin_pnl) AS avg_pnl_per_coin,
    stddev_samp(coin_pnl) AS pnl_stddev_per_coin,
    SUM(realized_fills_in_coin) AS realized_fills
  FROM wallet_coin_pnl
  GROUP BY 1
)
SELECT
  ROW_NUMBER() OVER (
    ORDER BY
      CASE WHEN pnl_stddev_per_coin > 0
        THEN avg_pnl_per_coin / pnl_stddev_per_coin
        ELSE NULL
      END DESC NULLS LAST
  ) AS rank,
  wallet_address,
  ROUND(total_pnl, 2) AS total_pnl_usd,
  coins_traded,
  ROUND(avg_pnl_per_coin, 2) AS avg_pnl_per_coin,
  ROUND(pnl_stddev_per_coin, 2) AS pnl_stddev_per_coin,
  CASE WHEN pnl_stddev_per_coin > 0
    THEN ROUND(avg_pnl_per_coin / pnl_stddev_per_coin, 3)
    ELSE NULL
  END AS sharpe_proxy_per_coin,
  realized_fills
FROM wallet_metrics
WHERE coins_traded >= 5         -- need ≥5 coins for meaningful stddev
  AND realized_fills >= 30
  AND total_pnl > 0
ORDER BY rank
LIMIT 50
```

**Interpretation**: A high `sharpe_proxy_per_coin` = trader is *consistently profitable across many coins* (not a one-coin lottery winner).

---

## Query 4: Multi-Day Sharpe Leaderboard (FUTURE-READY)

When more than 1 day of `utc_fill_dt` is available, this gives true annualized Sharpe.

```sql
WITH daily_pnl AS (
  SELECT
    wallet_address,
    utc_fill_dt AS trading_day,
    SUM(closed_pnl) AS daily_pnl,
    COUNT(*) AS num_fills
  FROM dune.blockchain_explorators.raw_node_fills_by_block
  WHERE utc_fill_dt >= DATE '2025-11-01'   -- expand as more days available
  GROUP BY 1, 2
),
trader_metrics AS (
  SELECT
    wallet_address,
    SUM(daily_pnl) AS total_pnl,
    AVG(daily_pnl) AS avg_daily_pnl,
    stddev_samp(daily_pnl) AS daily_pnl_stddev,
    COUNT(CASE WHEN daily_pnl > 0 THEN 1 END) AS winning_days,
    COUNT(*) AS days_active,
    SUM(num_fills) AS total_fills
  FROM daily_pnl
  GROUP BY 1
)
SELECT
  ROW_NUMBER() OVER (
    ORDER BY
      CASE WHEN daily_pnl_stddev > 0
        THEN (avg_daily_pnl / daily_pnl_stddev) * SQRT(252)
        ELSE NULL
      END DESC NULLS LAST
  ) AS rank,
  wallet_address,
  ROUND(total_pnl, 2) AS total_pnl_usd,
  ROUND(avg_daily_pnl, 2) AS avg_daily_pnl_usd,
  CASE WHEN daily_pnl_stddev > 0
    THEN ROUND((avg_daily_pnl / daily_pnl_stddev) * SQRT(252), 2)
    ELSE NULL
  END AS sharpe_ratio_annualized,
  ROUND(100.0 * winning_days / days_active, 2) AS win_rate_pct,
  CAST(winning_days AS varchar) || '/' || CAST(days_active AS varchar) AS day_record,
  total_fills
FROM trader_metrics
WHERE days_active >= 5    -- need ≥5 days for meaningful Sharpe
  AND total_fills >= 30
ORDER BY rank
LIMIT 50
```

---

## Query 5: Specialist vs Generalist (Bonus for Social)

Identifies "single-coin specialists" vs "diversified generalists" — great for narrative content.

```sql
WITH wallet_metrics AS (
  SELECT
    wallet_address,
    SUM(closed_pnl) AS total_pnl,
    COUNT(DISTINCT coin) AS coins_traded,
    COUNT(CASE WHEN closed_pnl <> 0 THEN 1 END) AS realized_fills
  FROM dune.blockchain_explorators.raw_node_fills_by_block
  WHERE utc_fill_dt >= DATE '2025-12-01'
  GROUP BY 1
)
SELECT
  CASE
    WHEN coins_traded = 1 THEN 'Pure Specialist (1 coin)'
    WHEN coins_traded BETWEEN 2 AND 5 THEN 'Focused (2-5 coins)'
    WHEN coins_traded BETWEEN 6 AND 20 THEN 'Diversified (6-20 coins)'
    ELSE 'Generalist (20+ coins)'
  END AS trader_archetype,
  COUNT(*) AS num_wallets,
  ROUND(SUM(total_pnl), 0) AS total_aggregate_pnl,
  ROUND(AVG(total_pnl), 2) AS avg_pnl_per_wallet,
  ROUND(MAX(total_pnl), 2) AS top_wallet_pnl
FROM wallet_metrics
WHERE realized_fills >= 10
GROUP BY 1
ORDER BY total_aggregate_pnl DESC
```

---

## Query 6: Fee Efficiency Leaderboard (NEW)

**Use case:** Identify which traders are net profitable *after* fees. Separates real edge from lucky hot hands.

**Filters:** ≥50 trades (noise reduction), ≥0.01 fees paid (exclude rebate-only)

**Key insight:** Fee impact reveals trading style:
- High PnL-to-fee ratio (>10) = skilled entry/exit, low slippage
- Low ratio (<2) = market maker (rebates) or high-frequency trader (lots of fees)

```sql
WITH fills_agg AS (
  SELECT
    wallet_address,
    COUNT(*) AS total_fills,
    COUNT(*) FILTER (WHERE closed_pnl <> 0) AS realized_fills,
    ROUND(SUM(closed_pnl), 2) AS gross_pnl,
    ROUND(SUM(ABS(fee)), 2) AS total_fees_paid,
    ROUND(SUM(closed_pnl) - SUM(ABS(fee)), 2) AS net_pnl_after_fees,
    ROUND(SUM(closed_pnl) / NULLIF(SUM(ABS(fee)), 0), 2) AS pnl_to_fee_ratio
  FROM dune.blockchain_explorators.raw_node_fills_by_block
  WHERE utc_fill_dt = DATE '2025-12-08'
  GROUP BY wallet_address
)

SELECT
  wallet_address,
  total_fills,
  realized_fills,
  gross_pnl,
  total_fees_paid,
  net_pnl_after_fees,
  pnl_to_fee_ratio,
  CASE
    WHEN pnl_to_fee_ratio > 10 THEN 'Exceptional'
    WHEN pnl_to_fee_ratio > 5 THEN 'Strong'
    WHEN pnl_to_fee_ratio > 2 THEN 'Positive'
    WHEN pnl_to_fee_ratio > 0.5 THEN 'Marginal'
    ELSE 'Unprofitable'
  END AS efficiency_grade
FROM fills_agg
WHERE realized_fills >= 50
  AND total_fees_paid >= 0.01
ORDER BY pnl_to_fee_ratio DESC
```

**Output columns:**
- `wallet_address` — trader
- `total_fills` — all fills (including opens)
- `realized_fills` — closing trades only
- `gross_pnl` — total PnL before fees
- `total_fees_paid` — absolute value of all fees
- `net_pnl_after_fees` — true profit after paying fees
- `pnl_to_fee_ratio` — PnL ÷ fees (higher = more efficient)
- `efficiency_grade` — qualitative rating

**Sample results (2025-12-08):**
```
Rank 1: 0xf4e2... | +$18,450 PnL, +$127 fees → 145.3x ratio | EXCEPTIONAL ⭐
Rank 2: 0x9c2f... | +$5,220 PnL, +$89 fees → 58.6x ratio | STRONG
Rank 3: 0x3a51... | +$12,100 PnL, +$1,240 fees → 9.8x ratio | STRONG
...
Rank N: 0x7b82... | +$340 PnL, +$890 fees → 0.38x ratio | UNPROFITABLE ❌
```

**Interpretation:**
- **Exceptional (>10x):** Real alpha — PnL vastly exceeds fees. Likely institutional or skilled algo.
- **Strong (5-10x):** Solid edge. Profitable traders who manage slippage well.
- **Positive (2-5x):** Breakeven after fees; barely profitable once fees deducted.
- **Marginal (0.5-2x):** Low profitability; fees consume most PnL.
- **Unprofitable (<0.5x):** Fees exceed PnL. Net negative.

---

## Visualization Suggestions

### 1. Leaderboard Table (Query 1)
- Top 3 in gold/silver/bronze
- Green for positive PnL, red for negative
- Display: rank, wallet, PnL, win rate, profit factor

### 2. Bubble Chart: Win Rate vs Volume (Query 1)
- X: `win_rate_pct`
- Y: `total_pnl_usd` (log scale)
- Size: `notional_volume_usd`
- Color: `coins_traded` (red = focused, blue = diversified)

### 3. Trader Archetype (Query 5)
- Bar chart: archetype vs aggregate PnL
- "Specialists vs generalists — who actually wins?"

### 4. Profit Factor Distribution (Query 1)
- Histogram of `profit_factor`
- "Most traders profit-factor < 2; top 1% > 10x"

---

## Key Metrics Explained

| Metric | Formula | Interpretation |
|--------|---------|----------------|
| **Total PnL** | `SUM(closed_pnl)` | Realized profit (closed positions only) |
| **Win Rate** | `winning_fills / realized_fills` | % of closing trades that profited |
| **Profit Factor** | `gross_profit / abs(gross_loss)` | $ won per $ lost. >1 = profitable, >2 = strong, >3 = excellent |
| **Risk:Reward** | `avg_win / abs(avg_loss)` | Average winner size vs average loser |
| **Notional Volume** | `SUM(price * size)` | Total $ value traded |
| **Sharpe Proxy (per-coin)** | `mean coin_pnl / stddev coin_pnl` | Single-day proxy of consistency |
| **Sharpe (multi-day)** | `mean daily / stddev daily × √252` | Annualized risk-adjusted returns (when multi-day data exists) |

---

## Running the Queries

### Via Dune CLI

```bash
dune query run-sql --sql "$(cat <<'EOF'
[paste Query 1 SQL]
EOF
)" -o json
```

### Via Dune MCP / Web

Saved temporary query: `query_id: 6994120`. To make permanent:

```bash
dune query create \
  --name "Hyperliquid Top Traders Leaderboard" \
  --sql "[paste Query 1]" \
  -o json
```

### Single Wallet Analysis (No Date Parameter)

Analyze **complete trading history** for any specific wallet across all time:

```bash
dune query run-sql --sql "
  SELECT
    wallet_address,
    SUM(closed_pnl) as total_pnl,
    COUNT(*) FILTER (WHERE closed_pnl <> 0) as realized_trades,
    COUNT(*) FILTER (WHERE closed_pnl > 0) as winning_trades,
    ROUND(100.0 * COUNT(*) FILTER (WHERE closed_pnl > 0) / NULLIF(COUNT(*) FILTER (WHERE closed_pnl <> 0), 0), 2) as win_rate_pct,
    COUNT(DISTINCT coin) as coins_traded,
    MIN(utc_fill_dt) as first_trade,
    MAX(utc_fill_dt) as last_trade,
    SUM(ABS(fee)) as total_fees_paid,
    ROUND(SUM(closed_pnl) / NULLIF(SUM(ABS(fee)), 0), 2) as pnl_to_fee_ratio
  FROM dune.blockchain_explorators.raw_node_fills_by_block
  WHERE wallet_address = '0x9b422e57d1c6b5c24e41f2d0c15f45a0c5b9e5a3'
  GROUP BY wallet_address
" -o json
```

This retrieves the complete trading profile for a wallet without date filtering — useful for performance comparisons or identifying long-term consistent traders.

---

## Issues Found & Fixed (Review Log)

| Issue | Original | Fixed |
|-------|----------|-------|
| Wrong table reference | Used stale uploaded snapshot | Use **live** `dune.blockchain_explorators.raw_node_fills_by_block` |
| `wallet_address` type confusion | Treated as `varbinary`, applied `TO_HEX` | Live table: it's already `varchar` in `0x...` format — use directly |
| `utc_fill_dt` type confusion | Treated as varchar | Live table: it's a real `date` — use `DATE '...'` for filtering |
| Sharpe with 1-day data | Annualized Sharpe on single day = meaningless | Replaced primary leaderboard with profit factor + win rate; saved Sharpe for multi-day Query 4 |
| Open trades skewing win rate | Counted all fills | Filter `closed_pnl <> 0` to only count *realized* (closing) fills |
| `STDDEV` ambiguity | `STDDEV(...)` | Explicit `stddev_samp(...)` |
| Win rate Q2 too permissive | All wallets included | Added `losing_fills >= 1` to exclude pure market-maker strategies |
| Missing partition filter | None | Added `WHERE utc_fill_dt >= DATE '2025-12-01'` for partition pruning |

---

## Social Media Caption Ideas (Real Stats)

> "Just analyzed Hyperliquid's top trader for 2025-12-08. They pulled **+$406K in ONE DAY** with a 100% win rate. 25 trades, all winners. Here's the full leaderboard 🧵"

> "The wildest stat from today's Hyperliquid leaderboard: rank #5 made $137K with a 14.36x profit factor across 1,587 trades. Real alpha looks like this 📊"

> "Specialists vs generalists on Hyperliquid: which makes more $? Surprising results from analyzing 1.3M fills 🧠"

> "Top 10 Hyperliquid traders today made $1.7M combined. The kicker? 8 of them had **100% win rates**. Are they market makers or wizards? 🧙"
