# dune.blockchain_explorators.raw_node_fills_by_block

## Schema (10 of 26 columns)

| Column | Type |
|--------|------|
| utc_fill_dttm | timestamp |
| utc_fill_dt | date |
| fill_id | bigint |
| fill_hash | varchar |
| fill_type | varchar |
| utc_block_dttm | timestamp |
| block_id | bigint |
| block_tx_idx | integer |
| wallet_address | varchar |
| coin | varchar |

*...and 16 more columns*

## Access
- Query with SQL: https://dune.com/data/dune.blockchain_explorators.raw_node_fills_by_block
- MCP / CLI: https://dune.com/apis-and-connectors

## Example outputs:

SQL:
'''
SELECT * FROM dune.blockchain_explorators.raw_node_fills_by_block LIMIT 10
'''

Output:
"
fills:
  - utc_fill_dttm: "2025-12-08 03:00"
    utc_fill_dt: "2025-12-08 00:00"
    fill_id: "407062259527480"
    fill_hash: "0x0000000000000000000000000000000000000000000000000000000000000000"
    fill_type: "Open Long"
    utc_block_dttm: "2025-12-08 03:00"
    block_id: 821434479
    block_tx_idx: 0
    wallet_address: "0xf3e22c9776a67f234466c4a4a54efb51cb414cc7"
    coin: "BTC"
    price: 91310
    size: 0.0004
    side: "B"
    start_position: 0.41836
    closed_pnl: 0
    order_id: "261900549597"
    order_crossed_spread_flg: true
    fee: 0.014609
    fee_token: "USDC"
    client_order_id: "1437660"

  - utc_fill_dttm: "2025-12-08 03:00"
    utc_fill_dt: "2025-12-08 00:00"
    fill_id: "407062259527480"
    fill_hash: "0x0000000000000000000000000000000000000000000000000000000000000000"
    fill_type: "Close Long"
    utc_block_dttm: "2025-12-08 03:00"
    block_id: 821434479
    block_tx_idx: 1
    wallet_address: "0x66362b929c1a9aaf14c51aab9b455ad7fb8268c4"
    coin: "BTC"
    price: 91310
    size: 0.0004
    side: "A"
    start_position: 119.60953
    closed_pnl: 0.50816
    order_id: "261900407222"
    order_crossed_spread_flg: false
    fee: 0.00146
    fee_token: "USDC"

  - utc_fill_dttm: "2025-12-08 03:00"
    utc_fill_dt: "2025-12-08 00:00"
    fill_id: "543105024980434"
    fill_hash: "0x0000000000000000000000000000000000000000000000000000000000000000"
    fill_type: "Buy"
    utc_block_dttm: "2025-12-08 03:00"
    block_id: 821434479
    block_tx_idx: 2
    wallet_address: "0x57dd78cd36e76e2011e8f6dc25cabbaba994494b"
    coin: "@142"
    price: 91369
    size: 0.00048
    side: "B"
    start_position: 0.6986843434
    closed_pnl: 0
    order_id: "261900232043"
    order_crossed_spread_flg: false
    fee: -0.00043857
    fee_token: "USDC"
    twap_id: "0x00000000000000124711101033176758"

  - utc_fill_dttm: "2025-12-08 03:00"
    utc_fill_dt: "2025-12-08 00:00"
    fill_id: "543105024980434"
    fill_hash: "0x0000000000000000000000000000000000000000000000000000000000000000"
    fill_type: "Sell"
    utc_block_dttm: "2025-12-08 03:00"
    block_id: 821434479
    block_tx_idx: 3
    wallet_address: "0x0e893d9769c3210c73843230dd250eecbc8fa302"
    coin: "@142"
    price: 91369
    size: 0.00048
    side: "A"
    start_position: 0.01122
    closed_pnl: 0.0648
    order_id: "261900549598"
    order_crossed_spread_flg: true
    fee: 0.02947198
    fee_token: "USDC"
    client_order_id: "1437690"

  - utc_fill_dttm: "2025-12-08 03:00"
    utc_fill_dt: "2025-12-08 00:00"
    fill_id: "134353723080199"
    fill_hash: "0xaa6a9f834c1b1f13abe40430f6186f0202d60068e71e3de54e334ad60b1ef8fe"
    fill_type: "Buy"
    utc_block_dttm: "2025-12-08 03:00"
    block_id: 821434479
    block_tx_idx: 4
    wallet_address: "0xb18bd4925fe9c6468ad5b30e49a824c0ccfcd475"
    coin: "@223"
    price: 0.011596
    size: 576.45
    side: "B"
    start_position: 0.00950995
    closed_pnl: 0
    order_id: "261900551349"
    order_crossed_spread_flg: true
    fee: 0.36316315
    fee_token: "PUP"
    builder: "0x1924b8561eef20e70ede628a296175d358be80e5"
    twap_id: "0xba5ed11067f2cc01ba5ed10000ba5ed1"

  - utc_fill_dttm: "2025-12-08 03:00"
    utc_fill_dt: "2025-12-08 00:00"
    fill_id: "134353723080199"
    fill_hash: "0xaa6a9f834c1b1f13abe40430f6186f0202d60068e71e3de54e334ad60b1ef8fe"
    fill_type: "Sell"
    utc_block_dttm: "2025-12-08 03:00"
    block_id: 821434479
    block_tx_idx: 5
    wallet_address: "0x246f074547d510507676dcb33cf92656c3fd574c"
    coin: "@223"
    price: 0.011596
    size: 576.45
    side: "A"
    start_position: 3186.26215484
    closed_pnl: 0.05625442
    order_id: "261899515860"
    order_crossed_spread_flg: false
    fee: 0.00256685
    fee_token: "USDC"
    twap_id: "0xb23363863e7c4ac810275dba6c337254"

  - utc_fill_dttm: "2025-12-08 03:00"
    utc_fill_dt: "2025-12-08 00:00"
    fill_id: "582693772044023"
    fill_hash: "0xaa6a9f834c1b1f13abe40430f6186f0202d60068e71e3de54e334ad60b1ef8fe"
    fill_type: "Buy"
    utc_block_dttm: "2025-12-08 03:00"
    block_id: 821434479
    block_tx_idx: 6
    wallet_address: "0xb18bd4925fe9c6468ad5b30e49a824c0ccfcd475"
    coin: "@223"
    price: 0.011597
    size: 1439.64
    side: "B"
    start_position: 576.0963468
    closed_pnl: 0
    order_id: "261900551349"
    order_crossed_spread_flg: true
    fee: 0.90697249
    fee_token: "PUP"
    builder: "0x1924b8561eef20e70ede628a296175d358be80e5"
    twap_id: "0xba5ed11067f2cc01ba5ed10000ba5ed1"

  - utc_fill_dttm: "2025-12-08 03:00"
    utc_fill_dt: "2025-12-08 00:00"
    fill_id: "582693772044023"
    fill_hash: "0xaa6a9f834c1b1f13abe40430f6186f0202d60068e71e3de54e334ad60b1ef8fe"
    fill_type: "Sell"
    utc_block_dttm: "2025-12-08 03:00"
    block_id: 821434479
    block_tx_idx: 7
    wallet_address: "0xffffffffffffffffffffffffffffffffffffffff"
    coin: "@223"
    price: 0.011597
    size: 1439.64
    side: "A"
    start_position: 11255958.31
    closed_pnl: -0.79781362
    order_id: "261899469696"
    order_crossed_spread_flg: false
    fee: 0
    fee_token: "USDC"

  - utc_fill_dttm: "2025-12-08 03:00"
    utc_fill_dt: "2025-12-08 00:00"
    fill_id: "727011715625102"
    fill_hash: "0x8e32ddc0ff03f0758fac0430f6186f0202dd00a69a070f4731fb8913be07ca60"
    fill_type: "Close Short"
    utc_block_dttm: "2025-12-08 03:00"
    block_id: 821434479
    block_tx_idx: 8
    wallet_address: "0x793660578d2628b0ec7e0e2b5c75a4847ae80706"
    coin: "ETH"
    price: 3110.1
    size: 0.1
    side: "B"
    start_position: -17.6631
    closed_pnl: -0.02
    order_id: "261900464608"
    order_crossed_spread_flg: false
    fee: -0.00933
    fee_token: "USDC"
    twap_id: "0x0000000000993479000011a793951c91"

  - utc_fill_dttm: "2025-12-08 03:00"
    utc_fill_dt: "2025-12-08 00:00"
    fill_id: "727011715625102"
    fill_hash: "0x8e32ddc0ff03f0758fac0430f6186f0202dd00a69a070f4731fb8913be07ca60"
    fill_type: "Open Short"
    utc_block_dttm: "2025-12-08 03:00"
    block_id: 821434479
    block_tx_idx: 9
    wallet_address: "0x319f3e66e1abb70ab17ed4461fa64c513a3b049a"
    coin: "ETH"
    price: 3110.1
    size: 0.1
    side: "A"
    start_position: -0.6
    closed_pnl: 0
    order_id: "261900551354"
    order_crossed_spread_flg: true
    fee: 0.139954
    fee_token: "USDC"
"

SQL:
'''
SELECT 
MIN(utc_fill_dttm), 
MIN(utc_fill_dt),
MAX(utc_fill_dttm),
MAX(utc_fill_dt)
FROM dune.blockchain_explorators.raw_node_fills_by_block LIMIT 10
'''

Output:
"
_col0
_col1
_col2
_col3
2025-12-08 00:00
2025-12-08 00:00
2025-12-08 06:59
2025-12-08 00:00
"

# dune.blockchain_explorators.dm_fulfilled_order

## Schema (10 of 12 columns)

| Column | Type |
|--------|------|
| utc_order_dt | date |
| utc_order_dttm | timestamp |
| wallet_address | varchar |
| order_id | bigint |
| order_type | varchar |
| coin | varchar |
| twap_id | bigint |
| order_size | double |
| order_pnl | double |
| order_volume | double |
| order_price | double |
| cnt_fill_id | bigint |

## Access
- Query with SQL: https://dune.com/data/dune.blockchain_explorators.dm_fulfilled_order
- MCP / CLI: https://dune.com/apis-and-connectors