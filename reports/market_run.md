# Wallet attribution on real Ethereum data

run at 2026-12-05 11:08:04 UTC. Everything below is a measurement of THIS run only.

- **window blocks (discovery + watch)**: 300 + 3600
- **pools watched**: 33
- **receipts stored / errors / inconsistent**: 28521 / 0 / 0
- **trades (confirmed / mismatch)**: 3114 (2354 / 760)
- **share of swap txs that became a trade**: 0.1847
- **chainlink check**: pass
- **second provider check**: True
- **balance-state check**: pass
- **cross-pool price deviation (median / max %)**: 0.18369772688413574 / 3.905739177649363
- **wallets with a confirmed trade**: 1557
- **integrity**: no integrity problem found by the checks above

```json
{
 "at_utc": "2026-12-05 11:08:04",
 "chain": "ethereum",
 "steps": {
  "ingest_discovery": {
   "ok": true,
   "seconds": 30.0
  },
  "discover_pools": {
   "ok": true,
   "seconds": 150.6
  },
  "ingest_watch": {
   "ok": true,
   "seconds": 434.3
  },
  "ingest_fresh_tail": {
   "ok": true,
   "seconds": 4.0
  },
  "chainlink_check": {
   "ok": true,
   "seconds": 0.5
  },
  "eth_price_by_pool": {
   "ok": true,
   "seconds": 0.1
  },
  "collect_tail_receipts": {
   "ok": true,
   "seconds": 59.0
  },
  "derive_tail": {
   "ok": true,
   "seconds": 0.9
  },
  "state_check": {
   "ok": true,
   "seconds": 5.2
  },
  "collect_receipts": {
   "ok": true,
   "seconds": 1562.6
  },
  "derive_trades": {
   "ok": true,
   "seconds": 9.1
  },
  "second_provider_check": {
   "ok": true,
   "seconds": 11.6
  },
  "cross_pool_prices": {
   "ok": true,
   "seconds": 0.1
  },
  "export_trades": {
   "ok": true,
   "seconds": 0.2
  },
  "volume_coverage": {
   "ok": true,
   "seconds": 0.2
  },
  "unattributed_beneficiaries": {
   "ok": true,
   "seconds": 9.2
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
  "head": 26563573,
  "discovery": [
   26559659,
   26559958
  ],
  "watch": [
   26559959,
   26563612
  ]
 },
 "discovery_ingest": {
  "blocks": 300,
  "logs": 16863,
  "decoded": 16863,
  "decode_errors": 0,
  "reorgs": 0,
  "next_block": 26559959,
  "notes": [
   "stopped at max_blocks"
  ]
 },
 "discovery": {
  "swaps_seen": 16863,
  "pools_seen": 1216,
  "candidates": 300,
  "verified": 226,
  "rejected_unverified": 74,
  "dropped_tokens": [],
  "unpriced_swaps": {
   "no_eth_price": 5,
   "no_quote_leg": 615,
   "degenerate_swap": 1
  },
  "eth_points": 4816,
  "eth_outliers_dropped": 127,
  "constants": {
   "0xc02aaa39": true,
   "0xa0b86991": true,
   "0xdac17f95": true,
   "0x6b175474": true
  },
  "pools": [
   {
    "pool": "0x4585fe77225b41b697c938b018e2ac67ac5a20c0",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "WBTC/WETH",
    "swaps": 658,
    "usd_volume": 43056198.15891922
   },
   {
    "pool": "0x99ac8ca7087fa4a2a1fb6357269965a2014abc35",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "WBTC/USDC",
    "swaps": 289,
    "usd_volume": 13413488.416636
   },
   {
    "pool": "0x56534741cd8b152df6d48adf7ac51f75169a83b2",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "WBTC/USDT",
    "swaps": 560,
    "usd_volume": 13290819.642324
   },
   {
    "pool": "0x9db9e0e53058c89e5b94e29621a205198648425b",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "WBTC/USDT",
    "swaps": 287,
    "usd_volume": 13197575.586314
   },
   {
    "pool": "0x7a415b19932c0105c82fdb6b720bb01b0cc2cae3",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "WETH/weETH",
    "swaps": 18,
    "usd_volume": 6960135.049906767
   },
   {
    "pool": "0x202a6012894ae5c288ea824cbc8a9bfb26a49b93",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 100,
    "pair": "WETH/weETH",
    "swaps": 39,
    "usd_volume": 5902517.917954631
   },
   {
    "pool": "0xcbcdf9626bc03e24f779434178a73a0b4bad62ed",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "WBTC/WETH",
    "swaps": 100,
    "usd_volume": 4097095.0222598133
   },
   {
    "pool": "0x6546055f46e866a4b9a4a13e81273e3152bae5da",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "XAUt/USDT",
    "swaps": 129,
    "usd_volume": 3465598.141835
   },
   {
    "pool": "0xc5c7c21f4e60770ca5991a8832127a40f5236f73",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "XAUt/WETH",
    "swaps": 129,
    "usd_volume": 3223952.636327018
   },
   {
    "pool": "0x9c4fe5ffd9a9fc5678cfbd93aa2d4fd684b67c4c",
    "role": "watch",
    "kind": "uniswap_v2",
    "fee": null,
    "pair": "PAXG/WETH",
    "swaps": 118,
    "usd_volume": 2749679.212342765
   },
   {
    "pool": "0x09c5f9b273de8d41e5dce0867ca67e78c92a3a32",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 100,
    "pair": "cirBTC/USDC",
    "swaps": 210,
    "usd_volume": 2693215.644169
   },
   {
    "pool": "0xa6cc3c2531fdaa6ae1a3ca84c2855806728693e8",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "LINK/WETH",
    "swaps": 80,
    "usd_volume": 1976697.4242641686
   },
   {
    "pool": "0x5ab53ee1d50eef2c1dd3d5402789cd27bb52c1bb",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "AAVE/WETH",
    "swaps": 61,
    "usd_volume": 1650350.3534888374
   },
   {
    "pool": "0xe12959c09e80f3228c52c517cf70ea6eb13d5e10",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 100,
    "pair": "cirBTC/WETH",
    "swaps": 166,
    "usd_volume": 1634633.3013171682
   },
   {
    "pool": "0x5ae13baaef0620fdae1d355495dc51a17adb4082",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "PAXG/USDC",
    "swaps": 94,
    "usd_volume": 1435176.060572
   },
   {
    "pool": "0x109830a1aaad605bbf02a9dfa7b0b92ec2fb7daa",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 100,
    "pair": "wstETH/WETH",
    "swaps": 113,
    "usd_volume": 896376.4438188847
   },
   {
    "pool": "0x764510ab1d39cf300e7abe8f5b8977d18f290628",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "SKY/WETH",
    "swaps": 62,
    "usd_volume": 767977.5722186632
   },
   {
    "pool": "0x1d42064fc4beb5f8aaf85f4617ae8b3b5b8bd801",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "UNI/WETH",
    "swaps": 33,
    "usd_volume": 705730.8281796981
   },
   {
    "pool": "0x1f195908f2ee7a6fc15d33b30c82298f568e805c",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "EURCV/USDC",
    "swaps": 20,
    "usd_volume": 662965.290307
   },
   {
    "pool": "0xa91f80380d9cc9c86eb98d2965a0ded9e2000791",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "XAUt/USDT",
    "swaps": 29,
    "usd_volume": 560963.771105
   },
   {
    "pool": "0xb431c70f800100d87554ac1142c4a94c5fe4c0c4",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "PAXG/USDC",
    "swaps": 29,
    "usd_volume": 528344.167739
   },
   {
    "pool": "0xcd4abaf39691dcbb877165b7ba6d04ec6436c22a",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 10000,
    "pair": "LIT/WETH",
    "swaps": 36,
    "usd_volume": 410533.26293301827
   },
   {
    "pool": "0xa43fe16908251ee70ef74718545e4fe6c5ccec9f",
    "role": "watch",
    "kind": "uniswap_v2",
    "fee": null,
    "pair": "PEPE/WETH",
    "swaps": 52,
    "usd_volume": 388433.85477172455
   },
   {
    "pool": "0x4674abc5796e1334b5075326b39b748bee9eaa34",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "AAVE/WETH",
    "swaps": 79,
    "usd_volume": 324524.24830431445
   },
   {
    "pool": "0xe6ff8b9a37b0fab776134636d9981aa778c4e718",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 100,
    "pair": "WBTC/WETH",
    "swaps": 204,
    "usd_volume": 277359.2995915385
   },
   {
    "pool": "0xc3db44adc1fcdfd5671f555236eae49f4a8eea18",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "ENA/WETH",
    "swaps": 44,
    "usd_volume": 262882.0796060238
   },
   {
    "pool": "0x7b1e5d984a43ee732de195628d20d05cfabc3cc7",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "WETH/ONDO",
    "swaps": 26,
    "usd_volume": 249705.17610146254
   },
   {
    "pool": "0xfaa318479b7755b2dbfdd34dc306cb28b420ad12",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "UNI/WETH",
    "swaps": 70,
    "usd_volume": 225034.17718043175
   },
   {
    "pool": "0x5d4f3c6fa16908609bac31ff148bd002aa6b8c83",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "LINK/WETH",
    "swaps": 99,
    "usd_volume": 214510.01168015902
   },
   {
    "pool": "0x8a7e585048bda875e64024118c506b14f78166dd",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "PAXG/WETH",
    "swaps": 44,
    "usd_volume": 206231.7710316142
   },
   {
    "pool": "0x8ad599c3a0ff1de082011efddc58f1908eb6e6d8",
    "role": "reference",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "USDC/WETH",
    "swaps": 781,
    "usd_volume": 93084419.910927
   },
   {
    "pool": "0x88e6a0c2ddd26feeb64f039a2c41296fcb3f5640",
    "role": "reference",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "USDC/WETH",
    "swaps": 1237,
    "usd_volume": 28284722.838893
   },
   {
    "pool": "0x4e68ccd3e89f51c3074ca5072bbac773960dfa36",
    "role": "reference",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "WETH/USDT",
    "swaps": 437,
    "usd_volume": 24463946.280856
   }
  ]
 },
 "watch_ingest": {
  "blocks": 3600,
  "logs": 46031,
  "decoded": 46031,
  "decode_errors": 0,
  "reorgs": 0,
  "next_block": 26563559,
  "notes": [
   "stopped at max_blocks"
  ],
  "fresh_tail": {
   "blocks": 54,
   "logs": 541,
   "next_block": 26563613
  }
 },
 "eth_series": {
  "points": 13806,
  "outliers_dropped": 43,
  "min": 1256.354609991466,
  "max": 1436.5396991103255
 },
 "chainlink": {
  "feed": "0x5f4ec3df9cbd43714fe2740f5e3616155c5b8419",
  "samples": [
   {
    "block": 26563607,
    "blocks_behind_head": 17,
    "chainlink": 1405.23220506,
    "from_swaps": 1402.7954944464468,
    "deviation_pct": 0.17340270204304606,
    "feed_updated_at_block": 26563602,
    "feed_age_blocks": 5,
    "from_swaps_at_feed_update": 1403.187746133086,
    "lag_corrected_deviation_pct": 0.14548904583542863
   },
   {
    "block": 26563608,
    "blocks_behind_head": 16,
    "chainlink": 1405.23220506,
    "from_swaps": 1402.2743282032138,
    "deviation_pct": 0.2104902553567493,
    "feed_updated_at_block": 26563602,
    "feed_age_blocks": 6,
    "from_swaps_at_feed_update": 1403.187746133086,
    "lag_corrected_deviation_pct": 0.14548904583542863
   },
   {
    "block": 26563609,
    "blocks_behind_head": 15,
    "chainlink": 1405.23220506,
    "from_swaps": 1403.5412737467814,
    "deviation_pct": 0.12033109596620022,
    "feed_updated_at_block": 26563602,
    "feed_age_blocks": 7,
    "from_swaps_at_feed_update": 1403.187746133086,
    "lag_corrected_deviation_pct": 0.14548904583542863
   },
   {
    "block": 26563610,
    "blocks_behind_head": 14,
    "chainlink": 1405.23220506,
    "from_swaps": 1402.0402249044878,
    "deviation_pct": 0.2271496585417306,
    "feed_updated_at_block": 26563602,
    "feed_age_blocks": 8,
    "from_swaps_at_feed_update": 1403.187746133086,
    "lag_corrected_deviation_pct": 0.14548904583542863
   },
   {
    "block": 26563611,
    "blocks_behind_head": 13,
    "chainlink": 1405.23220506,
    "from_swaps": 1403.935571685499,
    "deviation_pct": 0.09227182310738426,
    "feed_updated_at_block": 26563602,
    "feed_age_blocks": 9,
    "from_swaps_at_feed_update": 1403.187746133086,
    "lag_corrected_deviation_pct": 0.14548904583542863
   },
   {
    "block": 26563612,
    "blocks_behind_head": 12,
    "chainlink": 1405.23220506,
    "from_swaps": 1402.9859915423376,
    "deviation_pct": 0.15984643033188475,
    "feed_updated_at_block": 26563602,
    "feed_age_blocks": 10,
    "from_swaps_at_feed_update": 1403.187746133086,
    "lag_corrected_deviation_pct": 0.14548904583542863
   }
  ],
  "unavailable": 0,
  "raw_median_deviation_pct": 0.1666245661874654,
  "raw_max_deviation_pct": 0.2271496585417306,
  "basis": "lag_corrected (swap price at the moment the feed last updated)",
  "median_deviation_pct": 0.14548904583542863,
  "max_deviation_pct": 0.14548904583542863,
  "distinct_feed_rounds": 1,
  "criterion": "pass if >=3 samples, median <= 0.75% and max <= 1.5% on the stated basis (feed threshold 0.5% + swap noise)",
  "status": "pass"
 },
 "eth_price_by_pool": [
  {
   "pool": "0x88e6a0c2",
   "fee": 500,
   "swaps": 9836,
   "median_signed_dev_pct": 0.0021,
   "median_abs_dev_pct": 0.0922,
   "p95_abs_dev_pct": 0.5716
  },
  {
   "pool": "0x8ad599c3",
   "fee": 3000,
   "swaps": 3305,
   "median_signed_dev_pct": 0.0036,
   "median_abs_dev_pct": 0.1596,
   "p95_abs_dev_pct": 0.9789
  },
  {
   "pool": "0x4e68ccd3",
   "fee": 3000,
   "swaps": 1994,
   "median_signed_dev_pct": 0.1516,
   "median_abs_dev_pct": 0.2534,
   "p95_abs_dev_pct": 1.1199
  }
 ],
 "state_check": {
  "candidates": 43,
  "checked": 43,
  "exact_match": 42,
  "unavailable": 0,
  "mismatches": [
   {
    "tx": "0xf671b7ee68e9",
    "state_delta": "2442645",
    "log_delta": "2450940"
   }
  ],
  "match_rate": 0.9767,
  "criterion": "pass if >=10 checked and >=90% equal (other transactions of the same wallet in the same block legitimately differ)",
  "status": "pass"
 },
 "receipts": {
  "stored": 28521,
  "transfers": 276628,
  "errors": 0,
  "inconsistent_with_getlogs": 0,
  "decode_errors": 0,
  "notes": []
 },
 "trades": {
  "txs_examined": 28521,
  "txs_without_receipt": 0,
  "trades": 3114,
  "confirmed": 2354,
  "mismatch": 760,
  "skips_by_reason": {
   "no_eth_price": 1,
   "quote_only": 11829,
   "no_sender_transfer": 19060,
   "zero_net_flow": 1577
  },
  "eth_points": 13806,
  "eth_outliers_dropped": 43
 },
 "attribution": {
  "swap_txs_excluding_quote_only": 16692,
  "txs_with_a_trade": 3083,
  "share_with_a_trade": 0.1847,
  "confirmed_share_of_trades": 0.7559
 },
 "second_provider": {
  "receipts_checked": 50,
  "receipt_mismatches": [],
  "receipt_fetch_errors": 0,
  "trade_wallets_checked": 47,
  "wallet_mismatches": [],
  "tx_fetch_errors": 0,
  "passed": true
 },
 "cross_pool_prices": {
  "buckets_compared": 641,
  "tokens_compared": 8,
  "median_deviation_pct": 0.18369772688413574,
  "p90_deviation_pct": 0.6915500889287005,
  "max_deviation_pct": 3.905739177649363
 },
 "trade_export": {
  "trades": 3114,
  "bytes": 490321
 },
 "volume_coverage": {
  "priced_swaps_usd_total": 486219834.5291815,
  "by_class": {
   "skipped:quote_only": {
    "usd": 231320687.53789604,
    "share": 0.4758,
    "swaps": 8947
   },
   "skipped:no_sender_transfer": {
    "usd": 197340980.26989767,
    "share": 0.4059,
    "swaps": 16619
   },
   "attributed_to_a_wallet": {
    "usd": 45226496.14721389,
    "share": 0.093,
    "swaps": 4005
   },
   "skipped:zero_net_flow": {
    "usd": 12331670.574173866,
    "share": 0.0254,
    "swaps": 1859
   }
  },
  "note": "volume-weighted: the share of traded USD whose wallet we know; txs counted without weights would overstate it"
 },
 "unattributed_beneficiaries": {
  "sampled": 300,
  "final_recipient_is": {
   "contract": 225,
   "no_final_recipient": 61,
   "eoa": 14
  },
  "code_lookup_errors": 0,
  "most_repeated_recipients": [
   {
    "to": "0x000000000004444c5dc75cb358380d2e3de08a90",
    "txs": 29
   },
   {
    "to": "0x51c72848c68a965f66fa7a88855f9f7784502a7f",
    "txs": 17
   },
   {
    "to": "0xcceef8a17d01e0097bd1ab51687754c86456363b",
    "txs": 14
   },
   {
    "to": "0xbbbbbbbbbb9cc5e90e3b3af64bdaf62c37eeffcb",
    "txs": 8
   },
   {
    "to": "0xe41698520e4817b55c1841859a36847d50f0c82f",
    "txs": 8
   }
  ],
  "note": "diagnostic only: an EOA recipient suggests a real user behind a relayer (a possible later attribution rule); a contract suggests a bot or aggregator"
 },
 "tx_targets": {
  "top_to_for_txs_with_a_trade": [
   {
    "to": "0x23617e59a5925b2a4bf75d73ff6711cd0b29de85",
    "txs": 760
   },
   {
    "to": "0x111111125421ca6dc452d289314280a0f8842a65",
    "txs": 217
   },
   {
    "to": "0x6131b5fae19ea4f9d964eac0408e4408b66337b5",
    "txs": 206
   },
   {
    "to": "0x881d40237659c251811cec9c364ef91dc08d300c",
    "txs": 203
   },
   {
    "to": "0x68b3465833fb72a70ecdf485e0e4c7bd8665fc45",
    "txs": 190
   },
   {
    "to": "0x000000000000fb114709235f1ccbffb925f600e4",
    "txs": 158
   },
   {
    "to": "0x6a000f20005980200259b80c5102003040001068",
    "txs": 144
   },
   {
    "to": "0x0000000000001ff3684f28c67538d4d072c22734",
    "txs": 104
   }
  ],
  "top_to_for_unattributed_txs": [
   {
    "to": "0x51c72848c68a965f66fa7a88855f9f7784502a7f",
    "txs": 2164
   },
   {
    "to": "0xe41698520e4817b55c1841859a36847d50f0c82f",
    "txs": 1061
   },
   {
    "to": "0xe1961b838bfa29ea341f68212a9b11178dc74d86",
    "txs": 618
   },
   {
    "to": "0xeff6cb8b614999d130e537751ee99724d01aa167",
    "txs": 523
   },
   {
    "to": "0x278d858f05b94576c1e6f73285886876ff6ef8d2",
    "txs": 310
   },
   {
    "to": "0x9008d19f58aabd9ed0d60971565aa8510560ab41",
    "txs": 310
   },
   {
    "to": "0x42b6f94acf9dcaf1ed1bf611e3a01570ca8ce89a",
    "txs": 275
   },
   {
    "to": "0x23617e59a5925b2a4bf75d73ff6711cd0b29de85",
    "txs": 218
   }
  ],
  "unattributed_txs": 16202,
  "note": "addresses are not labelled here; a 'to' that is frequent among attributed trades is a public router, one that appears only among unattributed txs is typically a private bot contract"
 },
 "wallets": {
  "pnl_overview": {
   "wallets_with_a_known_cost_closed_trade": 35,
   "closed_trades_with_known_cost": 117,
   "win_rate_on_those": 0.1111,
   "total_realized_known_cost_usd": -2687.02,
   "total_unrealized_usd_all_wallets": 43857.88,
   "top_by_realized_known_cost": [
    {
     "wallet": "0x850862c7bd397a62830cdfe3490aa01558553ca9",
     "closed_trades": 1,
     "closed_with_known_cost": 1,
     "wins": 1,
     "realized_pnl_known_cost_usd": 415.87517694218275,
     "unrealized_pnl_usd": -4.0558905689883655,
     "fees_in_trades_usd": 73.20557410312598,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0xf9a5bf6b8d12e18108b2a9fb7ecec5e9aaf94b15",
     "closed_trades": 2,
     "closed_with_known_cost": 1,
     "wins": 1,
     "realized_pnl_known_cost_usd": 385.80805050376927,
     "unrealized_pnl_usd": 0.0,
     "fees_in_trades_usd": 31.54731895307456,
     "sells_with_unknown_basis_usd": 35756.49246129299,
     "open_positions_marked_at_last_price": 0
    },
    {
     "wallet": "0x72aaaef938570036597fdc28880671f499546990",
     "closed_trades": 5,
     "closed_with_known_cost": 5,
     "wins": 3,
     "realized_pnl_known_cost_usd": 8.340221191550405,
     "unrealized_pnl_usd": 0.0,
     "fees_in_trades_usd": 1.262827262411806,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 0
    },
    {
     "wallet": "0xf62ab9ea8731126f401b768525ba44a9f1ca7a53",
     "closed_trades": 4,
     "closed_with_known_cost": 1,
     "wins": 1,
     "realized_pnl_known_cost_usd": 6.014708554761358,
     "unrealized_pnl_usd": -4.072072934528594,
     "fees_in_trades_usd": 0.7918970221150354,
     "sells_with_unknown_basis_usd": 22.612778785366565,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0xfaa8b47e735163925546161b572d1a722a0c64ef",
     "closed_trades": 1,
     "closed_with_known_cost": 1,
     "wins": 1,
     "realized_pnl_known_cost_usd": 2.8992842098280778,
     "unrealized_pnl_usd": 181.30824793032573,
     "fees_in_trades_usd": 0.988294047198305,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0x3a3fc3379ed1503ed7233301efcf5b04a76f4e72",
     "closed_trades": 1,
     "closed_with_known_cost": 1,
     "wins": 0,
     "realized_pnl_known_cost_usd": -0.3219186346078977,
     "unrealized_pnl_usd": -0.0008800497782026399,
     "fees_in_trades_usd": 0.5774864518103068,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0x910bfe37282fb543562f25657a77e94ebe8c8998",
     "closed_trades": 1,
     "closed_with_known_cost": 1,
     "wins": 0,
     "realized_pnl_known_cost_usd": -0.3958296387981514,
     "unrealized_pnl_usd": 0.0,
     "fees_in_trades_usd": 0.41700235983075196,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 0
    },
    {
     "wallet": "0x2c1a75b5246f0e8e5110822a9daf20bbabb2fcef",
     "closed_trades": 1,
     "closed_with_known_cost": 1,
     "wins": 0,
     "realized_pnl_known_cost_usd": -0.6220403831297125,
     "unrealized_pnl_usd": -106.91886161476337,
     "fees_in_trades_usd": 3.4305997566275668,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0x88af121d6c3b7f6671a701604eb508c44b2ccce5",
     "closed_trades": 3,
     "closed_with_known_cost": 2,
     "wins": 0,
     "realized_pnl_known_cost_usd": -0.8017308354622935,
     "unrealized_pnl_usd": 0.0,
     "fees_in_trades_usd": 0.9165363549439535,
     "sells_with_unknown_basis_usd": 1991.1524249125468,
     "open_positions_marked_at_last_price": 0
    },
    {
     "wallet": "0xe3bce90904af53d079e16a993a0f8c6c92a92892",
     "closed_trades": 1,
     "closed_with_known_cost": 1,
     "wins": 0,
     "realized_pnl_known_cost_usd": -1.0058177865340263,
     "unrealized_pnl_usd": -1.345764067447889,
     "fees_in_trades_usd": 1.0096763768676147,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 1
    }
   ],
   "bottom_by_realized_known_cost": [
    {
     "wallet": "0xb0f304e6e5b19e517ad934c04debf12e870daddd",
     "closed_trades": 1,
     "closed_with_known_cost": 1,
     "wins": 0,
     "realized_pnl_known_cost_usd": -2342.883971152639,
     "unrealized_pnl_usd": 462.33889379097684,
     "fees_in_trades_usd": 8.39550583440915,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0x5c793a60e739e3dc1dc439c26eef87a9b3c64a32",
     "closed_trades": 2,
     "closed_with_known_cost": 2,
     "wins": 0,
     "realized_pnl_known_cost_usd": -279.42290070662204,
     "unrealized_pnl_usd": -3.9886316553971835,
     "fees_in_trades_usd": 17.18771705884484,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0xba8491ff6cbfc426e5060abcc32c01f6f6feb957",
     "closed_trades": 1,
     "closed_with_known_cost": 1,
     "wins": 0,
     "realized_pnl_known_cost_usd": -183.18920381826572,
     "unrealized_pnl_usd": -1.3471250020909613,
     "fees_in_trades_usd": 98.14950798570622,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0x8daf5d971c5394db1c6aeaf05e5e339b1c61b64b",
     "closed_trades": 2,
     "closed_with_known_cost": 1,
     "wins": 0,
     "realized_pnl_known_cost_usd": -131.81458568436815,
     "unrealized_pnl_usd": -0.17656882164802315,
     "fees_in_trades_usd": 49.61759102945357,
     "sells_with_unknown_basis_usd": 6941.216760216216,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0x3f578972fb897760384e2ddfe17d95becbf37d16",
     "closed_trades": 1,
     "closed_with_known_cost": 1,
     "wins": 0,
     "realized_pnl_known_cost_usd": -118.42956785024504,
     "unrealized_pnl_usd": -50.72506678907213,
     "fees_in_trades_usd": 18.271973204464437,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 1
    }
   ],
   "unrealized_caveat": "marked at the LAST execution price seen in this window; in thin pools that price is not what a position could be sold for, so treat it as indicative only",
   "caveat": "observed only inside this window: no history before it, so cost basis of earlier holdings is unknown (excluded, never invented); wallets are tx.from only; execution price only (no off-chain costs); a ranking from one window is NOT evidence of skill"
  },
  "wallets": 1957,
  "wallets_with_confirmed_trade": 1557,
  "wallets_with_2plus_trades": 401,
  "top_by_usd": [
   {
    "wallet": "0x2de2ee9153e603a5ca98d6fbfde23e00a44a4a12",
    "trades": 4,
    "usd": 2416502.725912492
   },
   {
    "wallet": "0xad8bf9037834a6987ceab4763710971a8cfd11b7",
    "trades": 6,
    "usd": 1893434.0465758762
   },
   {
    "wallet": "0x1e3e792cde5c7248689511a674bd38a89e01e085",
    "trades": 3,
    "usd": 1252581.2241273236
   },
   {
    "wallet": "0x20811867707eb9f2c8a1b2bb8bae6ce3f9befbdd",
    "trades": 6,
    "usd": 1209408.5417487503
   },
   {
    "wallet": "0x1472c11b501b40bc6d120e2bd8f55ef5a22779ee",
    "trades": 5,
    "usd": 1006856.5048491332
   },
   {
    "wallet": "0x2473f7afd0622c3679e9f846aaaaddfc65f15acf",
    "trades": 2,
    "usd": 973284.648364
   },
   {
    "wallet": "0x3b15cec2d922ab0ef74688bcc1056461049f89cb",
    "trades": 6,
    "usd": 921531.9497414742
   },
   {
    "wallet": "0xeeb7227a45e59d75ee41eb169e5771911229b085",
    "trades": 9,
    "usd": 710623.3527077269
   },
   {
    "wallet": "0x65a8f07bd9a8598e1b5b6c0a88f4779dbc077675",
    "trades": 44,
    "usd": 654960.4637952716
   },
   {
    "wallet": "0xf8e88a385bdeb243dbbf6db2d3876f0ea123c9ce",
    "trades": 3,
    "usd": 560917.6561901151
   }
  ],
  "pnl": {
   "wallets_with_pnl": 1557,
   "closed_trades": 866,
   "closed_trades_with_known_cost": 117,
   "sells_with_unknown_basis_usd": 3046000.955421968,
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
