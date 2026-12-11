# Wallet attribution on real Ethereum data

run at 2026-12-11 18:34:00 UTC. Everything below is a measurement of THIS run only.

- **window blocks (discovery + watch)**: 300 + 3600
- **pools watched**: 33
- **receipts stored / errors / inconsistent**: 16254 / 0 / 0
- **trades (confirmed / mismatch)**: 1842 (1620 / 222)
- **share of swap txs that became a trade**: 0.196
- **chainlink check**: pass
- **second provider check**: True
- **balance-state check**: pass
- **cross-pool price deviation (median / max %)**: 0.05814082500453109 / 5.438075858657608
- **wallets with a confirmed trade**: 566
- **integrity**: no integrity problem found by the checks above

```json
{
 "at_utc": "2026-12-11 18:34:00",
 "chain": "ethereum",
 "steps": {
  "ingest_discovery": {
   "ok": true,
   "seconds": 54.4
  },
  "discover_pools": {
   "ok": true,
   "seconds": 177.9
  },
  "ingest_watch": {
   "ok": true,
   "seconds": 616.6
  },
  "ingest_fresh_tail": {
   "ok": true,
   "seconds": 11.8
  },
  "chainlink_check": {
   "ok": true,
   "seconds": 0.9
  },
  "eth_price_by_pool": {
   "ok": true,
   "seconds": 0.0
  },
  "collect_tail_receipts": {
   "ok": true,
   "seconds": 8.9
  },
  "derive_tail": {
   "ok": true,
   "seconds": 0.4
  },
  "state_check": {
   "ok": true,
   "seconds": 7.4
  },
  "collect_receipts": {
   "ok": true,
   "seconds": 1287.1
  },
  "derive_trades": {
   "ok": true,
   "seconds": 3.1
  },
  "second_provider_check": {
   "ok": true,
   "seconds": 11.6
  },
  "cross_pool_prices": {
   "ok": true,
   "seconds": 0.0
  },
  "export_trades": {
   "ok": true,
   "seconds": 0.1
  },
  "volume_coverage": {
   "ok": true,
   "seconds": 0.1
  },
  "unattributed_beneficiaries": {
   "ok": true,
   "seconds": 14.0
  },
  "tx_targets": {
   "ok": true,
   "seconds": 0.1
  },
  "wallet_summary": {
   "ok": true,
   "seconds": 0.1
  }
 },
 "params": {
  "discovery_blocks": 300,
  "watch_blocks": 3600,
  "top_k": 30,
  "receipt_limit": 150000,
  "confirmations": 12
 },
 "primary": "drpc",
 "verifier": "publicnode",
 "getlogs_range": 10,
 "failover": {
  "chain": [
   "drpc"
  ],
  "switches": []
 },
 "window": {
  "head": 26608797,
  "discovery": [
   26604883,
   26605182
  ],
  "watch": [
   26605183,
   26608855
  ]
 },
 "discovery_ingest": {
  "blocks": 300,
  "logs": 8609,
  "decoded": 8609,
  "decode_errors": 0,
  "reorgs": 0,
  "next_block": 26605183,
  "notes": [
   "stopped at max_blocks"
  ]
 },
 "discovery": {
  "swaps_seen": 8609,
  "pools_seen": 1408,
  "candidates": 300,
  "verified": 214,
  "rejected_unverified": 86,
  "dropped_tokens": [],
  "unpriced_swaps": {
   "no_eth_price": 7,
   "no_quote_leg": 209,
   "degenerate_swap": 1
  },
  "eth_points": 1225,
  "eth_outliers_dropped": 9,
  "constants": {
   "0xc02aaa39": true,
   "0xa0b86991": true,
   "0xdac17f95": true,
   "0x6b175474": true
  },
  "pools": [
   {
    "pool": "0x8db20af5574fe4e9039833a078d9c0296957c468",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 100,
    "pair": "reUSD/USDT",
    "swaps": 5,
    "usd_volume": 285256.475006
   },
   {
    "pool": "0xbafead7c60ea473758ed6c6021505e8bbd7e8e5d",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 100,
    "pair": "AUSD/USDC",
    "swaps": 5,
    "usd_volume": 199798.742573
   },
   {
    "pool": "0x4585fe77225b41b697c938b018e2ac67ac5a20c0",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "WBTC/WETH",
    "swaps": 54,
    "usd_volume": 153436.1398985992
   },
   {
    "pool": "0x56534741cd8b152df6d48adf7ac51f75169a83b2",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "WBTC/USDT",
    "swaps": 99,
    "usd_volume": 121958.054212
   },
   {
    "pool": "0x09c5f9b273de8d41e5dce0867ca67e78c92a3a32",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 100,
    "pair": "cirBTC/USDC",
    "swaps": 149,
    "usd_volume": 119998.858463
   },
   {
    "pool": "0xa6cc3c2531fdaa6ae1a3ca84c2855806728693e8",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "LINK/WETH",
    "swaps": 21,
    "usd_volume": 94693.87939889984
   },
   {
    "pool": "0x4e665157291dbcb25152ebb01061e4012f58add2",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 100,
    "pair": "USD0/USDC",
    "swaps": 19,
    "usd_volume": 76569.105139
   },
   {
    "pool": "0xe6ff8b9a37b0fab776134636d9981aa778c4e718",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 100,
    "pair": "WBTC/WETH",
    "swaps": 78,
    "usd_volume": 67490.2704969953
   },
   {
    "pool": "0x6ada49aeccf6e556bb7a35ef0119cc8ca795294a",
    "role": "watch",
    "kind": "uniswap_v2",
    "fee": null,
    "pair": "WOO/WETH",
    "swaps": 191,
    "usd_volume": 59540.01127087418
   },
   {
    "pool": "0xa43fe16908251ee70ef74718545e4fe6c5ccec9f",
    "role": "watch",
    "kind": "uniswap_v2",
    "fee": null,
    "pair": "PEPE/WETH",
    "swaps": 50,
    "usd_volume": 56768.77165056056
   },
   {
    "pool": "0x5ab53ee1d50eef2c1dd3d5402789cd27bb52c1bb",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "AAVE/WETH",
    "swaps": 18,
    "usd_volume": 50462.15984891009
   },
   {
    "pool": "0x9db9e0e53058c89e5b94e29621a205198648425b",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "WBTC/USDT",
    "swaps": 8,
    "usd_volume": 42110.790777
   },
   {
    "pool": "0x202a6012894ae5c288ea824cbc8a9bfb26a49b93",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 100,
    "pair": "WETH/weETH",
    "swaps": 4,
    "usd_volume": 39962.45452309813
   },
   {
    "pool": "0xe12959c09e80f3228c52c517cf70ea6eb13d5e10",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 100,
    "pair": "cirBTC/WETH",
    "swaps": 68,
    "usd_volume": 37340.38678038345
   },
   {
    "pool": "0x99ac8ca7087fa4a2a1fb6357269965a2014abc35",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "WBTC/USDC",
    "swaps": 15,
    "usd_volume": 36483.732082
   },
   {
    "pool": "0x41a561b972039a9ccb975a4c17b84c9f95099e15",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "ADI/USDC",
    "swaps": 90,
    "usd_volume": 34762.629956
   },
   {
    "pool": "0x33676385160f9d8f03a0db2821029882f7c79e93",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "RLB/USDT",
    "swaps": 7,
    "usd_volume": 29110.800748
   },
   {
    "pool": "0x5ae13baaef0620fdae1d355495dc51a17adb4082",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "PAXG/USDC",
    "swaps": 36,
    "usd_volume": 24570.367719
   },
   {
    "pool": "0x2322e5517a3cbc75a3f02d74c96f82dda120d841",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "RLB/USDC",
    "swaps": 15,
    "usd_volume": 21850.731655
   },
   {
    "pool": "0x52c77b0cb827afbad022e6d6caf2c44452edbc39",
    "role": "watch",
    "kind": "uniswap_v2",
    "fee": null,
    "pair": "WETH/SPX",
    "swaps": 33,
    "usd_volume": 18437.822037333794
   },
   {
    "pool": "0x4674abc5796e1334b5075326b39b748bee9eaa34",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "AAVE/WETH",
    "swaps": 65,
    "usd_volume": 17218.469526439563
   },
   {
    "pool": "0x5d4f3c6fa16908609bac31ff148bd002aa6b8c83",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "LINK/WETH",
    "swaps": 82,
    "usd_volume": 17143.69683666267
   },
   {
    "pool": "0x608c16150cd8643d6c6291a119627a3e1bb1ba2d",
    "role": "watch",
    "kind": "uniswap_v2",
    "fee": null,
    "pair": "WETH/FERI",
    "swaps": 37,
    "usd_volume": 13158.602088352889
   },
   {
    "pool": "0x109830a1aaad605bbf02a9dfa7b0b92ec2fb7daa",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 100,
    "pair": "wstETH/WETH",
    "swaps": 6,
    "usd_volume": 12630.320095637182
   },
   {
    "pool": "0xfc975e3bf92534a6813b9c3cebc4eea5d5d3a773",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 100,
    "pair": "WETH/QVALLUM",
    "swaps": 108,
    "usd_volume": 12558.969545086202
   },
   {
    "pool": "0xc3db44adc1fcdfd5671f555236eae49f4a8eea18",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "ENA/WETH",
    "swaps": 16,
    "usd_volume": 12423.164537861323
   },
   {
    "pool": "0x4b62fa30fea125e43780dc425c2be5acb4ba743b",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 10000,
    "pair": "TONCOIN/WETH",
    "swaps": 25,
    "usd_volume": 11200.49763314071
   },
   {
    "pool": "0x9c4fe5ffd9a9fc5678cfbd93aa2d4fd684b67c4c",
    "role": "watch",
    "kind": "uniswap_v2",
    "fee": null,
    "pair": "PAXG/WETH",
    "swaps": 16,
    "usd_volume": 11199.187874198595
   },
   {
    "pool": "0xc129b3f4331c851c382bafa787376f8f5116720c",
    "role": "watch",
    "kind": "uniswap_v2",
    "fee": null,
    "pair": "GINNAN/WETH",
    "swaps": 27,
    "usd_volume": 10953.970170879085
   },
   {
    "pool": "0xc5c7c21f4e60770ca5991a8832127a40f5236f73",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "XAUt/WETH",
    "swaps": 15,
    "usd_volume": 10752.124788873163
   },
   {
    "pool": "0x11b815efb8f581194ae79006d24e0d814b7697f6",
    "role": "reference",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "WETH/USDT",
    "swaps": 286,
    "usd_volume": 1471116.572581
   },
   {
    "pool": "0x88e6a0c2ddd26feeb64f039a2c41296fcb3f5640",
    "role": "reference",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "USDC/WETH",
    "swaps": 239,
    "usd_volume": 1223755.16041
   },
   {
    "pool": "0x8ad599c3a0ff1de082011efddc58f1908eb6e6d8",
    "role": "reference",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "USDC/WETH",
    "swaps": 49,
    "usd_volume": 608967.558848
   }
  ]
 },
 "watch_ingest": {
  "blocks": 3600,
  "logs": 20919,
  "decoded": 20919,
  "decode_errors": 0,
  "reorgs": 0,
  "next_block": 26608783,
  "notes": [
   "stopped at max_blocks"
  ],
  "fresh_tail": {
   "blocks": 73,
   "logs": 224,
   "next_block": 26608856
  }
 },
 "eth_series": {
  "points": 6449,
  "outliers_dropped": 0,
  "min": 1396.3373896756402,
  "max": 1466.7466139915134
 },
 "chainlink": {
  "feed": "0x5f4ec3df9cbd43714fe2740f5e3616155c5b8419",
  "samples": [
   {
    "block": 26608838,
    "blocks_behind_head": 30,
    "chainlink": 1438.37,
    "from_swaps": 1445.7884150172029,
    "deviation_pct": 0.5157515115862311,
    "feed_updated_at_block": 26608735,
    "feed_age_blocks": 103,
    "from_swaps_at_feed_update": 1438.665412023542,
    "lag_corrected_deviation_pct": 0.02053797170006115
   },
   {
    "block": 26608839,
    "blocks_behind_head": 29,
    "chainlink": 1438.37,
    "from_swaps": 1446.2048516640298,
    "deviation_pct": 0.5447034952084572,
    "feed_updated_at_block": 26608735,
    "feed_age_blocks": 104,
    "from_swaps_at_feed_update": 1438.665412023542,
    "lag_corrected_deviation_pct": 0.02053797170006115
   },
   {
    "block": 26608840,
    "blocks_behind_head": 28,
    "chainlink": 1438.37,
    "from_swaps": 1446.30172912538,
    "deviation_pct": 0.5514387205920568,
    "feed_updated_at_block": 26608735,
    "feed_age_blocks": 105,
    "from_swaps_at_feed_update": 1438.665412023542,
    "lag_corrected_deviation_pct": 0.02053797170006115
   },
   {
    "block": 26608841,
    "blocks_behind_head": 27,
    "chainlink": 1438.37,
    "from_swaps": 1445.3822869787332,
    "deviation_pct": 0.48751621479404494,
    "feed_updated_at_block": 26608735,
    "feed_age_blocks": 106,
    "from_swaps_at_feed_update": 1438.665412023542,
    "lag_corrected_deviation_pct": 0.02053797170006115
   },
   {
    "block": 26608852,
    "blocks_behind_head": 16,
    "chainlink": 1438.37,
    "from_swaps": 1447.022223117176,
    "deviation_pct": 0.6015297258129764,
    "feed_updated_at_block": 26608735,
    "feed_age_blocks": 117,
    "from_swaps_at_feed_update": 1438.665412023542,
    "lag_corrected_deviation_pct": 0.02053797170006115
   },
   {
    "block": 26608854,
    "blocks_behind_head": 14,
    "chainlink": 1438.37,
    "from_swaps": 1447.166288725112,
    "deviation_pct": 0.6115456193546854,
    "feed_updated_at_block": 26608735,
    "feed_age_blocks": 119,
    "from_swaps_at_feed_update": 1438.665412023542,
    "lag_corrected_deviation_pct": 0.02053797170006115
   }
  ],
  "unavailable": 0,
  "raw_median_deviation_pct": 0.5480711079002569,
  "raw_max_deviation_pct": 0.6115456193546854,
  "basis": "lag_corrected (swap price at the moment the feed last updated)",
  "median_deviation_pct": 0.02053797170006115,
  "max_deviation_pct": 0.02053797170006115,
  "distinct_feed_rounds": 1,
  "criterion": "pass if >=3 samples, median <= 0.75% and max <= 1.5% on the stated basis (feed threshold 0.5% + swap noise)",
  "status": "pass"
 },
 "eth_price_by_pool": [
  {
   "pool": "0x88e6a0c2",
   "fee": 500,
   "swaps": 3737,
   "median_signed_dev_pct": -0.0551,
   "median_abs_dev_pct": 0.0639,
   "p95_abs_dev_pct": 0.1874
  },
  {
   "pool": "0x11b815ef",
   "fee": 500,
   "swaps": 3632,
   "median_signed_dev_pct": 0.0572,
   "median_abs_dev_pct": 0.0651,
   "p95_abs_dev_pct": 0.1721
  },
  {
   "pool": "0x8ad599c3",
   "fee": 3000,
   "swaps": 729,
   "median_signed_dev_pct": 0.0014,
   "median_abs_dev_pct": 0.074,
   "p95_abs_dev_pct": 0.55
  }
 ],
 "state_check": {
  "candidates": 33,
  "checked": 33,
  "exact_match": 33,
  "unavailable": 0,
  "mismatches": [],
  "match_rate": 1.0,
  "criterion": "pass if >=10 checked and >=90% equal (other transactions of the same wallet in the same block legitimately differ)",
  "status": "pass"
 },
 "receipts": {
  "stored": 16254,
  "transfers": 119893,
  "errors": 0,
  "inconsistent_with_getlogs": 0,
  "decode_errors": 0,
  "notes": []
 },
 "trades": {
  "txs_examined": 16254,
  "txs_without_receipt": 0,
  "trades": 1842,
  "confirmed": 1620,
  "mismatch": 222,
  "skips_by_reason": {
   "no_eth_price": 11,
   "quote_only": 6867,
   "no_sender_transfer": 9279,
   "zero_net_flow": 463,
   "degenerate_swap": 5
  },
  "eth_points": 6449,
  "eth_outliers_dropped": 0
 },
 "attribution": {
  "swap_txs_excluding_quote_only": 9387,
  "txs_with_a_trade": 1840,
  "share_with_a_trade": 0.196,
  "confirmed_share_of_trades": 0.8795
 },
 "second_provider": {
  "receipts_checked": 50,
  "receipt_mismatches": [],
  "receipt_fetch_errors": 0,
  "trade_wallets_checked": 39,
  "wallet_mismatches": [],
  "tx_fetch_errors": 0,
  "passed": true
 },
 "cross_pool_prices": {
  "buckets_compared": 470,
  "tokens_compared": 6,
  "median_deviation_pct": 0.05814082500453109,
  "p90_deviation_pct": 0.1869578251502267,
  "max_deviation_pct": 5.438075858657608
 },
 "trade_export": {
  "trades": 1842,
  "bytes": 278905
 },
 "volume_coverage": {
  "priced_swaps_usd_total": 29251955.968438424,
  "by_class": {
   "skipped:no_sender_transfer": {
    "usd": 18557821.93797367,
    "share": 0.6344,
    "swaps": 8539
   },
   "skipped:quote_only": {
    "usd": 6189167.787928511,
    "share": 0.2116,
    "swaps": 1789
   },
   "attributed_to_a_wallet": {
    "usd": 4126157.972128172,
    "share": 0.1411,
    "swaps": 1960
   },
   "skipped:zero_net_flow": {
    "usd": 378808.2704080728,
    "share": 0.0129,
    "swaps": 731
   }
  },
  "note": "volume-weighted: the share of traded USD whose wallet we know; txs counted without weights would overstate it"
 },
 "unattributed_beneficiaries": {
  "sampled": 300,
  "final_recipient_is": {
   "no_final_recipient": 85,
   "contract": 194,
   "eoa": 21
  },
  "code_lookup_errors": 0,
  "most_repeated_recipients": [
   {
    "to": "0x51c72848c68a965f66fa7a88855f9f7784502a7f",
    "txs": 41
   },
   {
    "to": "0x000000000004444c5dc75cb358380d2e3de08a90",
    "txs": 23
   },
   {
    "to": "0xe41698520e4817b55c1841859a36847d50f0c82f",
    "txs": 16
   },
   {
    "to": "0x278d858f05b94576c1e6f73285886876ff6ef8d2",
    "txs": 9
   },
   {
    "to": "0xeff6cb8b614999d130e537751ee99724d01aa167",
    "txs": 7
   }
  ],
  "note": "diagnostic only: an EOA recipient suggests a real user behind a relayer (a possible later attribution rule); a contract suggests a bot or aggregator"
 },
 "tx_targets": {
  "top_to_for_txs_with_a_trade": [
   {
    "to": "0xe592427a0aece92de3edee1f18e0157c05861564",
    "txs": 777
   },
   {
    "to": "0x68b3465833fb72a70ecdf485e0e4c7bd8665fc45",
    "txs": 188
   },
   {
    "to": "0x23617e59a5925b2a4bf75d73ff6711cd0b29de85",
    "txs": 144
   },
   {
    "to": "0x000000000000fb114709235f1ccbffb925f600e4",
    "txs": 105
   },
   {
    "to": "0x7a250d5630b4cf539739df2c5dacb4c659f2488d",
    "txs": 45
   },
   {
    "to": "0x66a9893cc07d91d95644aedd05d03f95e1dba8af",
    "txs": 40
   },
   {
    "to": "0x881d40237659c251811cec9c364ef91dc08d300c",
    "txs": 37
   },
   {
    "to": "0x6131b5fae19ea4f9d964eac0408e4408b66337b5",
    "txs": 37
   }
  ],
  "top_to_for_unattributed_txs": [
   {
    "to": "0x51c72848c68a965f66fa7a88855f9f7784502a7f",
    "txs": 2297
   },
   {
    "to": "0xe41698520e4817b55c1841859a36847d50f0c82f",
    "txs": 781
   },
   {
    "to": "0x278d858f05b94576c1e6f73285886876ff6ef8d2",
    "txs": 420
   },
   {
    "to": "0xeff6cb8b614999d130e537751ee99724d01aa167",
    "txs": 399
   },
   {
    "to": "0x43f3c2464359f30025fa0374a0f080a7e24aafa8",
    "txs": 343
   },
   {
    "to": "0x0c8c5891a41078cef36970932d5c05dc1de7288b",
    "txs": 172
   },
   {
    "to": "0xe1961b838bfa29ea341f68212a9b11178dc74d86",
    "txs": 140
   },
   {
    "to": "0x9008d19f58aabd9ed0d60971565aa8510560ab41",
    "txs": 121
   }
  ],
  "unattributed_txs": 7901,
  "note": "addresses are not labelled here; a 'to' that is frequent among attributed trades is a public router, one that appears only among unattributed txs is typically a private bot contract"
 },
 "wallets": {
  "pnl_overview": {
   "wallets_with_a_known_cost_closed_trade": 47,
   "closed_trades_with_known_cost": 379,
   "win_rate_on_those": 0.3061,
   "total_realized_known_cost_usd": -109.52,
   "total_unrealized_usd_all_wallets": -6119.51,
   "top_by_realized_known_cost": [
    {
     "wallet": "0xb61b8b23d2e1c0b71fff097858c8781cb5b8a0e0",
     "closed_trades": 1,
     "closed_with_known_cost": 1,
     "wins": 1,
     "realized_pnl_known_cost_usd": 100.00581368597727,
     "unrealized_pnl_usd": -72.11843103098379,
     "fees_in_trades_usd": 0.01921389601296737,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0x00f61b5b22af6712eabd20ef022731b6b0fa51c2",
     "closed_trades": 1,
     "closed_with_known_cost": 1,
     "wins": 1,
     "realized_pnl_known_cost_usd": 80.93137320790665,
     "unrealized_pnl_usd": -72.27907285871457,
     "fees_in_trades_usd": 0.024920330067332838,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0xa5cc23d20d60660578025a25e036e26015120810",
     "closed_trades": 1,
     "closed_with_known_cost": 1,
     "wins": 1,
     "realized_pnl_known_cost_usd": 21.868994290498584,
     "unrealized_pnl_usd": 0.0,
     "fees_in_trades_usd": 0.28049446451169396,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 0
    },
    {
     "wallet": "0x76216333a291b13c7655b6237d9bff9a0bafcea6",
     "closed_trades": 2,
     "closed_with_known_cost": 1,
     "wins": 1,
     "realized_pnl_known_cost_usd": 13.843876149634951,
     "unrealized_pnl_usd": 0.0,
     "fees_in_trades_usd": 0.2550495268008517,
     "sells_with_unknown_basis_usd": 738.4996133235642,
     "open_positions_marked_at_last_price": 0
    },
    {
     "wallet": "0xd02df3c8172746eead9e9933d4a837cf0e045258",
     "closed_trades": 29,
     "closed_with_known_cost": 17,
     "wins": 11,
     "realized_pnl_known_cost_usd": 7.556092146585721,
     "unrealized_pnl_usd": -1.4212287340883445,
     "fees_in_trades_usd": 2.0041625370884906,
     "sells_with_unknown_basis_usd": 4967.634418703399,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0xdde06e9cc710c4f9ec2b838463cc550a7027f713",
     "closed_trades": 11,
     "closed_with_known_cost": 9,
     "wins": 6,
     "realized_pnl_known_cost_usd": 6.228046309371127,
     "unrealized_pnl_usd": 8.81203406665311,
     "fees_in_trades_usd": 1.093079351430647,
     "sells_with_unknown_basis_usd": 173.92333613526517,
     "open_positions_marked_at_last_price": 2
    },
    {
     "wallet": "0xbce18568062381b2573a675b2b6961ba79caa972",
     "closed_trades": 1,
     "closed_with_known_cost": 1,
     "wins": 1,
     "realized_pnl_known_cost_usd": 4.801794291876225,
     "unrealized_pnl_usd": -14.428250333710094,
     "fees_in_trades_usd": 0.024127617314072494,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0xa64de29b9ad210165cfb9bf3a8d8134aa3611467",
     "closed_trades": 29,
     "closed_with_known_cost": 20,
     "wins": 14,
     "realized_pnl_known_cost_usd": 4.29757831287302,
     "unrealized_pnl_usd": 0.013700036221610134,
     "fees_in_trades_usd": 2.2596940507760204,
     "sells_with_unknown_basis_usd": 3878.144922132618,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0x887b6ea1c65ae1523799aff7807ef9c53a2587e9",
     "closed_trades": 1,
     "closed_with_known_cost": 1,
     "wins": 1,
     "realized_pnl_known_cost_usd": 3.2179653913019655,
     "unrealized_pnl_usd": -14.453197826658965,
     "fees_in_trades_usd": 0.023101739949263497,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0x0bb279b1150055c3f4b98ff6d493719d53bc46b0",
     "closed_trades": 1,
     "closed_with_known_cost": 1,
     "wins": 1,
     "realized_pnl_known_cost_usd": 1.424675488384898,
     "unrealized_pnl_usd": 0.0,
     "fees_in_trades_usd": 3.717429275785589,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 0
    }
   ],
   "bottom_by_realized_known_cost": [
    {
     "wallet": "0x106c5d318dee09393e8d2761991eea5feed2b15e",
     "closed_trades": 1,
     "closed_with_known_cost": 1,
     "wins": 0,
     "realized_pnl_known_cost_usd": -136.21758722571855,
     "unrealized_pnl_usd": 0.0,
     "fees_in_trades_usd": 0.026880394379308056,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 0
    },
    {
     "wallet": "0x8bb88a3eafd6ba0b6cce254c0c447c4cf5860afe",
     "closed_trades": 3,
     "closed_with_known_cost": 3,
     "wins": 0,
     "realized_pnl_known_cost_usd": -39.471797244360445,
     "unrealized_pnl_usd": -14.372910974012424,
     "fees_in_trades_usd": 3.0516228820978757,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0x0874c21fdb6522214d29569ddfff183b07ef075e",
     "closed_trades": 26,
     "closed_with_known_cost": 19,
     "wins": 0,
     "realized_pnl_known_cost_usd": -20.91435667973836,
     "unrealized_pnl_usd": -0.7353316116918398,
     "fees_in_trades_usd": 1.6871732944030504,
     "sells_with_unknown_basis_usd": 2551.9523726778393,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0x0dbffe1b15f9fe731e5e4f1d44b8ca616b544b22",
     "closed_trades": 23,
     "closed_with_known_cost": 21,
     "wins": 4,
     "realized_pnl_known_cost_usd": -15.079190279747536,
     "unrealized_pnl_usd": -2.45261649297221,
     "fees_in_trades_usd": 1.8920868152384474,
     "sells_with_unknown_basis_usd": 363.4121216720639,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0x31be1ddca9203f162f257f3c4307371601784d39",
     "closed_trades": 25,
     "closed_with_known_cost": 21,
     "wins": 5,
     "realized_pnl_known_cost_usd": -14.618987428007799,
     "unrealized_pnl_usd": -1.5487049327339948,
     "fees_in_trades_usd": 2.0100613732521926,
     "sells_with_unknown_basis_usd": 499.51190086491084,
     "open_positions_marked_at_last_price": 1
    }
   ],
   "unrealized_caveat": "marked at the LAST execution price seen in this window; in thin pools that price is not what a position could be sold for, so treat it as indicative only",
   "caveat": "observed only inside this window: no history before it, so cost basis of earlier holdings is unknown (excluded, never invented); wallets are tx.from only; execution price only (no off-chain costs); a ranking from one window is NOT evidence of skill"
  },
  "wallets": 667,
  "wallets_with_confirmed_trade": 566,
  "wallets_with_2plus_trades": 145,
  "top_by_usd": [
   {
    "wallet": "0x93e22ecd5b8a4da8c0e97d7158c060612e7115a3",
    "trades": 5,
    "usd": 643097.712739
   },
   {
    "wallet": "0xb9a731cdc7b5df4fb7ccd5f833c1135244aae73a",
    "trades": 15,
    "usd": 594001.716154
   },
   {
    "wallet": "0x1e3e792cde5c7248689511a674bd38a89e01e085",
    "trades": 3,
    "usd": 491889.7216218542
   },
   {
    "wallet": "0x289c204b35859bfb924b9c0759a4fe80f610671c",
    "trades": 1,
    "usd": 239927.088848
   },
   {
    "wallet": "0xd5d059581f794657d2f82cadcd6ae484ccffd3fa",
    "trades": 6,
    "usd": 120460.57002455783
   },
   {
    "wallet": "0xf1d3f39b3094414b3f8e1089d19e2d58311c168d",
    "trades": 1,
    "usd": 117655.817954
   },
   {
    "wallet": "0x923489cbb30f861fa60bae5c5c4e8e81bc13caf9",
    "trades": 4,
    "usd": 100000.0
   },
   {
    "wallet": "0x2ac2fb219c263602460a3bc70d25747728b03937",
    "trades": 4,
    "usd": 84875.66981473501
   },
   {
    "wallet": "0x15d9b63779a1ad283f4b8f2391d7182d3fe96207",
    "trades": 1,
    "usd": 63999.660146
   },
   {
    "wallet": "0x5023fd0d6cdb80188e8cb9a49c04230f019748fc",
    "trades": 1,
    "usd": 50033.827729
   }
  ],
  "pnl": {
   "wallets_with_pnl": 566,
   "closed_trades": 767,
   "closed_trades_with_known_cost": 379,
   "sells_with_unknown_basis_usd": 704543.9905653839,
   "trades_with_unpriced_gas": 0,
   "note": "window is short: most sells have no earlier buy in the data, so their cost is UNKNOWN and is not turned into a profit or loss"
  }
 },
 "integrity": {
  "steps_failed": [],
  "receipts_inconsistent": 0,
  "chainlink_failed": false,
  "second_provider_failed": false,
  "state_check_failed": false
 }
}
```
