### 1. example of PnL calculation SQL query in DuneSQL

```sql
WITH last_price AS (
    SELECT
        max_by(price, utc_fill_dttm) AS last_price,
        coin
    FROM dune.blockchain_explorators.raw_node_fills_by_block
    WHERE utc_fill_dttm >= CAST('2025-12-04 19:19:01' AS timestamp) - INTERVAL '5' DAY
      AND coin = 'BTC'
    GROUP BY coin
),

trx AS (
    SELECT
        utc_order_dttm AS order_time,
        dfo.wallet_address,
        dfo.coin,
        order_type,
        CASE
            WHEN order_type IN ('Open Long', 'Short > Long', 'Close Short') THEN 'buy'
            WHEN order_type IN ('Long > Short', 'Open Short', 'Close Long') THEN 'sell'
            ELSE NULL
        END AS direction,
        CASE
            WHEN order_type IN ('Open Long', 'Short > Long', 'Close Short') THEN order_size * (lp.last_price - dfo.order_price)
            WHEN order_type IN ('Long > Short', 'Open Short', 'Close Long') THEN order_size * (dfo.order_price - lp.last_price)
            ELSE NULL
        END AS pnl,
        order_size,
        order_volume,
        order_price
    FROM dune.blockchain_explorators.dm_fulfilled_order dfo
    JOIN last_price lp ON lp.coin = dfo.coin
    WHERE dfo.coin = 'BTC'
)

SELECT
    wallet_address,
    coin,
    COUNT(*) AS all_trade,
    COUNT(*) FILTER (WHERE direction = 'buy')  AS buys,
    COUNT(*) FILTER (WHERE direction = 'sell') AS sells,
    SUM(pnl) / COUNT(*) AS avg_pnl,
    SUM(pnl) AS all_pnl,
    COALESCE(SUM(pnl) FILTER (WHERE direction = 'buy'),  0) AS buy_pnl,
    COALESCE(SUM(pnl) FILTER (WHERE direction = 'sell'), 0) AS sell_pnl,
    SUM(order_volume) AS all_volume,
    COALESCE(SUM(order_volume) FILTER (WHERE direction = 'buy'),  0) AS buy_volume,
    COALESCE(SUM(order_volume) FILTER (WHERE direction = 'sell'), 0) AS sell_volume
FROM trx
WHERE direction IS NOT NULL
GROUP BY wallet_address, coin
ORDER BY 7 DESC
```

### 2. trader_pnl

```sql
SELECT
    utc_order_dt,
    SUM(order_pnl) AS total_pnl
FROM dune.blockchain_explorators.dm_fulfilled_order
WHERE wallet_address = '0x28233e5edddfc9f71f0cecf58ca98f6a2ca11f43'
GROUP BY utc_order_dt
ORDER BY utc_order_dt
```
