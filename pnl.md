### 1. example of PnL calculation SQL query in Clickhouse SQL 

'''
wwith last_price as (
SELECT argMax(price, utc_fill_dttm) as last_price, coin
from hyperliquid.raw_node_fills_by_block rnfbb
where utc_fill_dttm >= '2025-12-04 19:19:01' - interval '5' DAYS
and coin = 'BTC'
group by coin
),

trx as
(SELECT
utc_order_dttm as order_time,
wallet_address,
coin,
order_type,
CASE
  when order_type in ('Open Long','Short > Long', 'Close Short') then 'buy'
  when order_type in ('Long > Short', 'Open Short', 'Close Long') then 'sell'
  else null
END as direction,
CASE
  when order_type in ('Open Long','Short > Long', 'Close Short') then order_size * (lp.last_price - dfo.order_price)
  when order_type in ('Long > Short', 'Open Short', 'Close Long') then order_size * (dfo.order_price - lp.last_price)
  else null
END as pnl,
order_size,
order_volume,
order_price,
last_price
from hyperliquid.dm_fulfilled_order dfo
join last_price lp on lp.coin = dfo.coin
where  coin = 'BTC'
order by utc_order_dttm)

SELECT
wallet_address,
coin,
count(*) as all_trade,
sumIf(1, direction = 'buy') as buys,
sumIf(1, direction = 'sell') as sells,
sum(pnl) / count(*) as avg_pnl,
sum(pnl) as all_pnl,
sumIf(pnl, direction = 'buy') as buy_pnl,
sumIf(pnl, direction = 'sell') as sell_pnl,
sum(order_volume) as all_volume,
sumIf(order_volume, direction = 'buy') as buy_volume,
sumIf(order_volume, direction = 'sell') as sell_volume
from trx
where direction is not null
group by wallet_address, coin
order by 7 desc
'''

### 2. trader_pnl
'''
SELECT
    utc_order_dt,
    sum(order_pnl) as total_pnl
FROM hyperliquid.dm_fulfilled_order
WHERE wallet_address = '0x28233e5edddfc9f71f0cecf58ca98f6a2ca11f43'
GROUP BY utc_order_dt
'''
