# Wallet attribution on real Ethereum data

run at 2027-01-02 19:37:27 UTC. Everything below is a measurement of THIS run only.

- **window blocks (discovery + watch)**: 300 + 3600
- **pools watched**: 33
- **receipts stored / errors / inconsistent**: 20742 / 0 / 0
- **trades (confirmed / mismatch)**: 2872 (2708 / 164)
- **share of swap txs that became a trade**: 0.3159
- **chainlink check**: pass
- **second provider check**: True
- **balance-state check**: pass
- **cross-pool price deviation (median / max %)**: 0.05111857408520621 / 18.28212525729718
- **wallets with a confirmed trade**: 725
- **integrity**: no integrity problem found by the checks above

```json
{
 "at_utc": "2027-01-02 19:37:27",
 "chain": "ethereum",
 "steps": {
  "ingest_discovery": {
   "ok": true,
   "seconds": 43.1
  },
  "discover_pools": {
   "ok": true,
   "seconds": 153.8
  },
  "ingest_watch": {
   "ok": true,
   "seconds": 514.4
  },
  "ingest_fresh_tail": {
   "ok": true,
   "seconds": 5.9
  },
  "chainlink_check": {
   "ok": true,
   "seconds": 0.6
  },
  "eth_price_by_pool": {
   "ok": true,
   "seconds": 0.1
  },
  "collect_tail_receipts": {
   "ok": true,
   "seconds": 15.5
  },
  "derive_tail": {
   "ok": true,
   "seconds": 0.4
  },
  "state_check": {
   "ok": true,
   "seconds": 37.6
  },
  "collect_receipts": {
   "ok": true,
   "seconds": 1533.4
  },
  "derive_trades": {
   "ok": true,
   "seconds": 3.8
  },
  "second_provider_check": {
   "ok": true,
   "seconds": 21.3
  },
  "cross_pool_prices": {
   "ok": true,
   "seconds": 0.0
  },
  "export_trades": {
   "ok": true,
   "seconds": 0.2
  },
  "volume_coverage": {
   "ok": true,
   "seconds": 0.1
  },
  "unattributed_beneficiaries": {
   "ok": true,
   "seconds": 7.8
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
 "verifier": "cloudflare",
 "getlogs_range": 10,
 "failover": {
  "chain": [
   "drpc",
   "publicnode"
  ],
  "switches": []
 },
 "window": {
  "head": 26766672,
  "discovery": [
   26762758,
   26763057
  ],
  "watch": [
   26763058,
   26766718
  ]
 },
 "discovery_ingest": {
  "blocks": 300,
  "logs": 4402,
  "decoded": 4402,
  "decode_errors": 0,
  "reorgs": 0,
  "next_block": 26763058,
  "notes": [
   "stopped at max_blocks"
  ]
 },
 "discovery": {
  "swaps_seen": 4402,
  "pools_seen": 702,
  "candidates": 300,
  "verified": 234,
  "rejected_unverified": 66,
  "dropped_tokens": [],
  "unpriced_swaps": {
   "no_eth_price": 16,
   "no_quote_leg": 82
  },
  "eth_points": 517,
  "eth_outliers_dropped": 6,
  "constants": {
   "0xc02aaa39": true,
   "0xa0b86991": true,
   "0xdac17f95": true,
   "0x6b175474": true
  },
  "pools": [
   {
    "pool": "0x109830a1aaad605bbf02a9dfa7b0b92ec2fb7daa",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 100,
    "pair": "wstETH/WETH",
    "swaps": 6,
    "usd_volume": 354719.86070802645
   },
   {
    "pool": "0x56534741cd8b152df6d48adf7ac51f75169a83b2",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "WBTC/USDT",
    "swaps": 66,
    "usd_volume": 329616.470649
   },
   {
    "pool": "0x4585fe77225b41b697c938b018e2ac67ac5a20c0",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "WBTC/WETH",
    "swaps": 34,
    "usd_volume": 286445.1106877372
   },
   {
    "pool": "0xc3db44adc1fcdfd5671f555236eae49f4a8eea18",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "ENA/WETH",
    "swaps": 30,
    "usd_volume": 77785.32883041094
   },
   {
    "pool": "0x09c5f9b273de8d41e5dce0867ca67e78c92a3a32",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 100,
    "pair": "cirBTC/USDC",
    "swaps": 75,
    "usd_volume": 67698.594978
   },
   {
    "pool": "0x1d42064fc4beb5f8aaf85f4617ae8b3b5b8bd801",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "UNI/WETH",
    "swaps": 14,
    "usd_volume": 65034.45410829632
   },
   {
    "pool": "0xfaa318479b7755b2dbfdd34dc306cb28b420ad12",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "UNI/WETH",
    "swaps": 50,
    "usd_volume": 57431.54181815941
   },
   {
    "pool": "0x43de4318b6eb91a7cf37975dbb574396a7b5b5c6",
    "role": "watch",
    "kind": "uniswap_v2",
    "fee": null,
    "pair": "BANANA/WETH",
    "swaps": 54,
    "usd_volume": 41822.229858874154
   },
   {
    "pool": "0x41a561b972039a9ccb975a4c17b84c9f95099e15",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "ADI/USDC",
    "swaps": 70,
    "usd_volume": 38077.603583
   },
   {
    "pool": "0x4d68b530920d26c3b01c99fecc19e21011b72bbd",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "ZAMA/USDT",
    "swaps": 58,
    "usd_volume": 33156.19729
   },
   {
    "pool": "0xe12959c09e80f3228c52c517cf70ea6eb13d5e10",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 100,
    "pair": "cirBTC/WETH",
    "swaps": 27,
    "usd_volume": 21479.913873526286
   },
   {
    "pool": "0xa3f558aebaecaf0e11ca4b2199cc5ed341edfd74",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "LDO/WETH",
    "swaps": 9,
    "usd_volume": 13325.102068934208
   },
   {
    "pool": "0xc98b3b8c7cc0d7d925d1a407347b845d9f001391",
    "role": "watch",
    "kind": "uniswap_v2",
    "fee": null,
    "pair": "WETH/ORBS",
    "swaps": 73,
    "usd_volume": 13138.771322271528
   },
   {
    "pool": "0x4674abc5796e1334b5075326b39b748bee9eaa34",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "AAVE/WETH",
    "swaps": 30,
    "usd_volume": 11903.003840330197
   },
   {
    "pool": "0x764510ab1d39cf300e7abe8f5b8977d18f290628",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "SKY/WETH",
    "swaps": 13,
    "usd_volume": 11647.529377617328
   },
   {
    "pool": "0xd0a4c8a1a14530c7c9efdad0ba37e8cf4204d230",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "SHFL/USDC",
    "swaps": 6,
    "usd_volume": 10464.660215
   },
   {
    "pool": "0x5d4f3c6fa16908609bac31ff148bd002aa6b8c83",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "LINK/WETH",
    "swaps": 28,
    "usd_volume": 9372.566045586858
   },
   {
    "pool": "0x5ae13baaef0620fdae1d355495dc51a17adb4082",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "PAXG/USDC",
    "swaps": 15,
    "usd_volume": 7710.347798
   },
   {
    "pool": "0xb1914469141ebb6e244e75cee3f35d43bf6b85e5",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "TRAC/WETH",
    "swaps": 18,
    "usd_volume": 7331.994398773563
   },
   {
    "pool": "0x5ab53ee1d50eef2c1dd3d5402789cd27bb52c1bb",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "AAVE/WETH",
    "swaps": 3,
    "usd_volume": 6922.859372784839
   },
   {
    "pool": "0x52c77b0cb827afbad022e6d6caf2c44452edbc39",
    "role": "watch",
    "kind": "uniswap_v2",
    "fee": null,
    "pair": "WETH/SPX",
    "swaps": 12,
    "usd_volume": 4999.525717119242
   },
   {
    "pool": "0xc1cd3d0913f4633b43fcddbcd7342bc9b71c676f",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 10000,
    "pair": "FLUID/WETH",
    "swaps": 11,
    "usd_volume": 4994.5181530493355
   },
   {
    "pool": "0xee8aaa362a75fbf8e0a38a50ddc27f38551e16ea",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "NEAR/USDC",
    "swaps": 7,
    "usd_volume": 4882.648457
   },
   {
    "pool": "0x13394005c1012e708fce1eb974f1130fdc73a5ce",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 100,
    "pair": "PYUSD/USDC",
    "swaps": 5,
    "usd_volume": 4760.510461
   },
   {
    "pool": "0xa5c75832790748e996fc139917f6dc4b9f23c31e",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "DEP/USDC",
    "swaps": 9,
    "usd_volume": 4625.245637
   },
   {
    "pool": "0xa6cc3c2531fdaa6ae1a3ca84c2855806728693e8",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "LINK/WETH",
    "swaps": 2,
    "usd_volume": 4313.518199571262
   },
   {
    "pool": "0x5bc558ee2081d31b08611067caf1894a0b172a1f",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 100,
    "pair": "DYPE/USDT",
    "swaps": 84,
    "usd_volume": 4222.790007
   },
   {
    "pool": "0xa43fe16908251ee70ef74718545e4fe6c5ccec9f",
    "role": "watch",
    "kind": "uniswap_v2",
    "fee": null,
    "pair": "PEPE/WETH",
    "swaps": 5,
    "usd_volume": 3967.985528109039
   },
   {
    "pool": "0x3470447f3cecffac709d3e783a307790b0208d60",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "UNI/USDT",
    "swaps": 14,
    "usd_volume": 3932.251558
   },
   {
    "pool": "0xd31d41dffa3589bb0c0183e46a1eed983a5e5978",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "ATH/WETH",
    "swaps": 23,
    "usd_volume": 3212.4832100243357
   },
   {
    "pool": "0x88e6a0c2ddd26feeb64f039a2c41296fcb3f5640",
    "role": "reference",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "USDC/WETH",
    "swaps": 211,
    "usd_volume": 794035.107391
   },
   {
    "pool": "0xe0554a476a092703abdb3ef35c80e0d76d32939f",
    "role": "reference",
    "kind": "uniswap_v3",
    "fee": 100,
    "pair": "USDC/WETH",
    "swaps": 369,
    "usd_volume": 397840.169453
   },
   {
    "pool": "0x11b815efb8f581194ae79006d24e0d814b7697f6",
    "role": "reference",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "WETH/USDT",
    "swaps": 161,
    "usd_volume": 311311.371568
   }
  ]
 },
 "watch_ingest": {
  "blocks": 3600,
  "logs": 25925,
  "decoded": 25925,
  "decode_errors": 0,
  "reorgs": 0,
  "next_block": 26766658,
  "notes": [
   "stopped at max_blocks"
  ],
  "fresh_tail": {
   "blocks": 61,
   "logs": 370,
   "next_block": 26766719
  }
 },
 "eth_series": {
  "points": 8560,
  "outliers_dropped": 22,
  "min": 1461.2189187495715,
  "max": 1549.260376556369
 },
 "chainlink": {
  "feed": "0x5f4ec3df9cbd43714fe2740f5e3616155c5b8419",
  "samples": [
   {
    "block": 26766710,
    "blocks_behind_head": 21,
    "chainlink": 1498.47544455,
    "from_swaps": 1499.8396551492483,
    "deviation_pct": 0.09103990353729345,
    "feed_updated_at_block": 26766492,
    "feed_age_blocks": 218,
    "from_swaps_at_feed_update": 1500.0865770763587,
    "lag_corrected_deviation_pct": 0.10751811330766112
   },
   {
    "block": 26766711,
    "blocks_behind_head": 20,
    "chainlink": 1498.47544455,
    "from_swaps": 1499.879490970471,
    "deviation_pct": 0.09369832689467894,
    "feed_updated_at_block": 26766492,
    "feed_age_blocks": 219,
    "from_swaps_at_feed_update": 1500.0865770763587,
    "lag_corrected_deviation_pct": 0.10751811330766112
   },
   {
    "block": 26766713,
    "blocks_behind_head": 18,
    "chainlink": 1498.47544455,
    "from_swaps": 1499.3448,
    "deviation_pct": 0.05801599573498997,
    "feed_updated_at_block": 26766492,
    "feed_age_blocks": 221,
    "from_swaps_at_feed_update": 1500.0865770763587,
    "lag_corrected_deviation_pct": 0.10751811330766112
   },
   {
    "block": 26766716,
    "blocks_behind_head": 15,
    "chainlink": 1498.47544455,
    "from_swaps": 1498.726587741164,
    "deviation_pct": 0.016759913689434223,
    "feed_updated_at_block": 26766492,
    "feed_age_blocks": 224,
    "from_swaps_at_feed_update": 1500.0865770763587,
    "lag_corrected_deviation_pct": 0.10751811330766112
   },
   {
    "block": 26766717,
    "blocks_behind_head": 14,
    "chainlink": 1498.47544455,
    "from_swaps": 1498.2968533334604,
    "deviation_pct": 0.01191819440146004,
    "feed_updated_at_block": 26766492,
    "feed_age_blocks": 225,
    "from_swaps_at_feed_update": 1500.0865770763587,
    "lag_corrected_deviation_pct": 0.10751811330766112
   },
   {
    "block": 26766718,
    "blocks_behind_head": 13,
    "chainlink": 1498.47544455,
    "from_swaps": 1498.4864950333022,
    "deviation_pct": 0.0007374484074744139,
    "feed_updated_at_block": 26766492,
    "feed_age_blocks": 226,
    "from_swaps_at_feed_update": 1500.0865770763587,
    "lag_corrected_deviation_pct": 0.10751811330766112
   }
  ],
  "unavailable": 0,
  "raw_median_deviation_pct": 0.037387954712212096,
  "raw_max_deviation_pct": 0.09369832689467894,
  "basis": "lag_corrected (swap price at the moment the feed last updated)",
  "median_deviation_pct": 0.10751811330766112,
  "max_deviation_pct": 0.10751811330766112,
  "distinct_feed_rounds": 1,
  "criterion": "pass if >=3 samples, median <= 0.75% and max <= 1.5% on the stated basis (feed threshold 0.5% + swap noise)",
  "status": "pass"
 },
 "eth_price_by_pool": [
  {
   "pool": "0xe0554a47",
   "fee": 100,
   "swaps": 6153,
   "median_signed_dev_pct": -0.0108,
   "median_abs_dev_pct": 0.0309,
   "p95_abs_dev_pct": 0.1535
  },
  {
   "pool": "0x88e6a0c2",
   "fee": 500,
   "swaps": 4269,
   "median_signed_dev_pct": -0.0109,
   "median_abs_dev_pct": 0.0742,
   "p95_abs_dev_pct": 11.0732
  },
  {
   "pool": "0x11b815ef",
   "fee": 500,
   "swaps": 3320,
   "median_signed_dev_pct": 0.0877,
   "median_abs_dev_pct": 0.0922,
   "p95_abs_dev_pct": 0.1938
  }
 ],
 "state_check": {
  "candidates": 60,
  "checked": 60,
  "exact_match": 60,
  "unavailable": 0,
  "mismatches": [],
  "match_rate": 1.0,
  "criterion": "pass if >=10 checked and >=90% equal (other transactions of the same wallet in the same block legitimately differ)",
  "status": "pass"
 },
 "receipts": {
  "stored": 20742,
  "transfers": 265891,
  "errors": 0,
  "inconsistent_with_getlogs": 0,
  "decode_errors": 0,
  "notes": []
 },
 "trades": {
  "txs_examined": 20742,
  "txs_without_receipt": 0,
  "trades": 2872,
  "confirmed": 2708,
  "mismatch": 164,
  "skips_by_reason": {
   "quote_only": 11672,
   "no_sender_transfer": 8296,
   "no_eth_price": 2,
   "zero_net_flow": 275
  },
  "eth_points": 8560,
  "eth_outliers_dropped": 22
 },
 "attribution": {
  "swap_txs_excluding_quote_only": 9070,
  "txs_with_a_trade": 2865,
  "share_with_a_trade": 0.3159,
  "confirmed_share_of_trades": 0.9429
 },
 "second_provider": {
  "receipts_checked": 50,
  "receipt_mismatches": [],
  "receipt_fetch_errors": 0,
  "trade_wallets_checked": 50,
  "wallet_mismatches": [],
  "tx_fetch_errors": 0,
  "passed": true
 },
 "cross_pool_prices": {
  "buckets_compared": 341,
  "tokens_compared": 5,
  "median_deviation_pct": 0.05111857408520621,
  "p90_deviation_pct": 0.15764739760331012,
  "max_deviation_pct": 18.28212525729718
 },
 "trade_export": {
  "trades": 2872,
  "bytes": 438783
 },
 "volume_coverage": {
  "priced_swaps_usd_total": 28801817.14518036,
  "by_class": {
   "skipped:no_sender_transfer": {
    "usd": 18458806.854992487,
    "share": 0.6409,
    "swaps": 6878
   },
   "skipped:quote_only": {
    "usd": 8165051.075866788,
    "share": 0.2835,
    "swaps": 2455
   },
   "attributed_to_a_wallet": {
    "usd": 1831041.4542432183,
    "share": 0.0636,
    "swaps": 2924
   },
   "skipped:zero_net_flow": {
    "usd": 346917.7600778654,
    "share": 0.012,
    "swaps": 286
   }
  },
  "note": "volume-weighted: the share of traded USD whose wallet we know; txs counted without weights would overstate it"
 },
 "unattributed_beneficiaries": {
  "sampled": 300,
  "final_recipient_is": {
   "contract": 183,
   "eoa": 27,
   "no_final_recipient": 90
  },
  "code_lookup_errors": 0,
  "most_repeated_recipients": [
   {
    "to": "0x51c72848c68a965f66fa7a88855f9f7784502a7f",
    "txs": 50
   },
   {
    "to": "0xe41698520e4817b55c1841859a36847d50f0c82f",
    "txs": 20
   },
   {
    "to": "0x7c4c7ac39f3db79b10400b17a2f67dd6a4e9fec3",
    "txs": 16
   },
   {
    "to": "0x278d858f05b94576c1e6f73285886876ff6ef8d2",
    "txs": 12
   },
   {
    "to": "0xeff6cb8b614999d130e537751ee99724d01aa167",
    "txs": 11
   }
  ],
  "note": "diagnostic only: an EOA recipient suggests a real user behind a relayer (a possible later attribution rule); a contract suggests a bot or aggregator"
 },
 "tx_targets": {
  "top_to_for_txs_with_a_trade": [
   {
    "to": "0x68b3465833fb72a70ecdf485e0e4c7bd8665fc45",
    "txs": 1939
   },
   {
    "to": "0x23617e59a5925b2a4bf75d73ff6711cd0b29de85",
    "txs": 123
   },
   {
    "to": "0x881d40237659c251811cec9c364ef91dc08d300c",
    "txs": 67
   },
   {
    "to": "0xe592427a0aece92de3edee1f18e0157c05861564",
    "txs": 64
   },
   {
    "to": "0x02e5be68d46dac0b524905bff209cf47ee6db2a9",
    "txs": 53
   },
   {
    "to": "0x00000832dfaeb044309ac9b29700911715d11111",
    "txs": 45
   },
   {
    "to": "0x6131b5fae19ea4f9d964eac0408e4408b66337b5",
    "txs": 40
   },
   {
    "to": "0x0000000000001ff3684f28c67538d4d072c22734",
    "txs": 40
   }
  ],
  "top_to_for_unattributed_txs": [
   {
    "to": "0x51c72848c68a965f66fa7a88855f9f7784502a7f",
    "txs": 1722
   },
   {
    "to": "0xe41698520e4817b55c1841859a36847d50f0c82f",
    "txs": 806
   },
   {
    "to": "0x278d858f05b94576c1e6f73285886876ff6ef8d2",
    "txs": 655
   },
   {
    "to": "0xeff6cb8b614999d130e537751ee99724d01aa167",
    "txs": 559
   },
   {
    "to": "0x2b60606ab2f88997f36771551a6119d65dae9ff4",
    "txs": 516
   },
   {
    "to": "0x88cc0800464fcef3e643a369e8a0532990995eee",
    "txs": 322
   },
   {
    "to": "0x9008d19f58aabd9ed0d60971565aa8510560ab41",
    "txs": 140
   },
   {
    "to": "0x3e8282bd1bfabd23249701e978e9db3df3d7073a",
    "txs": 129
   }
  ],
  "unattributed_txs": 7112,
  "note": "addresses are not labelled here; a 'to' that is frequent among attributed trades is a public router, one that appears only among unattributed txs is typically a private bot contract"
 },
 "wallets": {
  "pnl_overview": {
   "wallets_with_a_known_cost_closed_trade": 122,
   "closed_trades_with_known_cost": 643,
   "win_rate_on_those": 0.0762,
   "total_realized_known_cost_usd": -686.56,
   "total_unrealized_usd_all_wallets": -1771.3,
   "top_by_realized_known_cost": [
    {
     "wallet": "0x7a1692c5afcbb7f7dfab9f2f2b9e7ce754755595",
     "closed_trades": 1,
     "closed_with_known_cost": 1,
     "wins": 1,
     "realized_pnl_known_cost_usd": 31.1890427556204,
     "unrealized_pnl_usd": 0.013696703623651744,
     "fees_in_trades_usd": 0.16246873667838815,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0xc68cab2aaebffec92409edfb493fb8cc41b84e4e",
     "closed_trades": 5,
     "closed_with_known_cost": 5,
     "wins": 2,
     "realized_pnl_known_cost_usd": 19.820355115971395,
     "unrealized_pnl_usd": 0.0,
     "fees_in_trades_usd": 24.844270846978525,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 0
    },
    {
     "wallet": "0xbb6bff8de85a0d2c332f1f66678aeab566666e47",
     "closed_trades": 7,
     "closed_with_known_cost": 1,
     "wins": 1,
     "realized_pnl_known_cost_usd": 1.134120493678831,
     "unrealized_pnl_usd": -0.2862153999623134,
     "fees_in_trades_usd": 1.2220743424065248,
     "sells_with_unknown_basis_usd": 167.4392119138766,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0xaebdd25447c1315ee87f60660f01000d95df9ded",
     "closed_trades": 2,
     "closed_with_known_cost": 1,
     "wins": 1,
     "realized_pnl_known_cost_usd": 0.2727183777826265,
     "unrealized_pnl_usd": -0.6340527791265502,
     "fees_in_trades_usd": 0.49443717454864644,
     "sells_with_unknown_basis_usd": 10.110286130988381,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0x0c966df47af72c96ae46574a94b47131f514f756",
     "closed_trades": 3,
     "closed_with_known_cost": 2,
     "wins": 2,
     "realized_pnl_known_cost_usd": 0.1427490683140474,
     "unrealized_pnl_usd": 0.0,
     "fees_in_trades_usd": 0.4851378659031765,
     "sells_with_unknown_basis_usd": 20.187989934551553,
     "open_positions_marked_at_last_price": 0
    },
    {
     "wallet": "0x2f07924c6838db462be27cf30d32d564989eafe4",
     "closed_trades": 1,
     "closed_with_known_cost": 1,
     "wins": 0,
     "realized_pnl_known_cost_usd": -0.13418490903089156,
     "unrealized_pnl_usd": -0.07456174083146093,
     "fees_in_trades_usd": 0.17820075714893396,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0xe6d648d67f73beed13ee7ce4ad978a29b820305a",
     "closed_trades": 1,
     "closed_with_known_cost": 1,
     "wins": 0,
     "realized_pnl_known_cost_usd": -0.1603656118975558,
     "unrealized_pnl_usd": -0.08025097502719741,
     "fees_in_trades_usd": 0.19186658692475322,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0xac1e820436aa4a5881828ad8f9ab0d6a8513376f",
     "closed_trades": 2,
     "closed_with_known_cost": 2,
     "wins": 0,
     "realized_pnl_known_cost_usd": -0.2160254344227907,
     "unrealized_pnl_usd": -0.0670997852663411,
     "fees_in_trades_usd": 0.21954191048245364,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0xe8d1bd998b2a6f4e26b9e10d6099ac222c9353e9",
     "closed_trades": 4,
     "closed_with_known_cost": 1,
     "wins": 0,
     "realized_pnl_known_cost_usd": -0.24254188137636626,
     "unrealized_pnl_usd": -0.10956606071500091,
     "fees_in_trades_usd": 0.42940225900960394,
     "sells_with_unknown_basis_usd": 87.3163229962225,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0x3a48fc043ba89379786c56ff48098561398b5f26",
     "closed_trades": 3,
     "closed_with_known_cost": 3,
     "wins": 0,
     "realized_pnl_known_cost_usd": -0.2856630421168224,
     "unrealized_pnl_usd": 0.0,
     "fees_in_trades_usd": 0.31426824721299096,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 0
    }
   ],
   "bottom_by_realized_known_cost": [
    {
     "wallet": "0xb6e8e9cc5deda94f1cac6311434772ad876ebf8f",
     "closed_trades": 6,
     "closed_with_known_cost": 6,
     "wins": 0,
     "realized_pnl_known_cost_usd": -291.65325274642555,
     "unrealized_pnl_usd": -459.13900910681093,
     "fees_in_trades_usd": 0.9761069817485617,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0xcbf882d6a3e7185490534c9ffe98211dd8ede8b9",
     "closed_trades": 3,
     "closed_with_known_cost": 1,
     "wins": 0,
     "realized_pnl_known_cost_usd": -61.59758327386146,
     "unrealized_pnl_usd": 0.5915892092521143,
     "fees_in_trades_usd": 0.7410851027867634,
     "sells_with_unknown_basis_usd": 2993.2057622924895,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0x5c793a60e739e3dc1dc439c26eef87a9b3c64a32",
     "closed_trades": 1,
     "closed_with_known_cost": 1,
     "wins": 0,
     "realized_pnl_known_cost_usd": -35.36898472007541,
     "unrealized_pnl_usd": -5.667475832186361e-17,
     "fees_in_trades_usd": 6.2193874153067785,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0x49bd7f11015d460b3258eea3bc3611d92264aea5",
     "closed_trades": 2,
     "closed_with_known_cost": 2,
     "wins": 1,
     "realized_pnl_known_cost_usd": -21.979996764120816,
     "unrealized_pnl_usd": -7.624049198603461,
     "fees_in_trades_usd": 0.5701425579013251,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0x80a5a67c1d908165be5476e6187c8ab550d15068",
     "closed_trades": 18,
     "closed_with_known_cost": 12,
     "wins": 1,
     "realized_pnl_known_cost_usd": -20.02652478787545,
     "unrealized_pnl_usd": -4.44598876229136,
     "fees_in_trades_usd": 2.9509519997285008,
     "sells_with_unknown_basis_usd": 1915.5611729345887,
     "open_positions_marked_at_last_price": 1
    }
   ],
   "unrealized_caveat": "marked at the LAST execution price seen in this window; in thin pools that price is not what a position could be sold for, so treat it as indicative only",
   "caveat": "observed only inside this window: no history before it, so cost basis of earlier holdings is unknown (excluded, never invented); wallets are tx.from only; execution price only (no off-chain costs); a ranking from one window is NOT evidence of skill"
  },
  "wallets": 798,
  "wallets_with_confirmed_trade": 725,
  "wallets_with_2plus_trades": 227,
  "top_by_usd": [
   {
    "wallet": "0xdd647ce113505b34c62412d2a804ce1bfbcfc737",
    "trades": 1,
    "usd": 125299.40295136937
   },
   {
    "wallet": "0x912f8c782b86e5758e342f170179cc1772b6244d",
    "trades": 13,
    "usd": 92878.011752
   },
   {
    "wallet": "0xe9c00c9b0dcd5a41704cdf65a363aa88072e1b4c",
    "trades": 26,
    "usd": 60226.893171
   },
   {
    "wallet": "0x344344fbb1354d275357c4b404d912fb0f1073be",
    "trades": 1,
    "usd": 46643.07874820687
   },
   {
    "wallet": "0x438e44850d20229fb746ff8eced3cbd5401c0720",
    "trades": 1,
    "usd": 44355.844829449285
   },
   {
    "wallet": "0xcdc5e3200a0dc4a08928a73cd72f349094e67023",
    "trades": 1,
    "usd": 37498.4
   },
   {
    "wallet": "0xd8597fcacbc9080a808e24647efe3699277b12c5",
    "trades": 1,
    "usd": 35775.56437833456
   },
   {
    "wallet": "0x0acd70f0ad1c809cc3b90dad4a3bc3d1e82c4e47",
    "trades": 1,
    "usd": 30123.384311
   },
   {
    "wallet": "0xea3ef4bd0adc57b6a97b6950b33b20597e7f0f55",
    "trades": 35,
    "usd": 26089.675998
   },
   {
    "wallet": "0xdfa2f7bb0211d7b31f906e0920e0756356f7df25",
    "trades": 35,
    "usd": 25932.096449
   }
  ],
  "pnl": {
   "wallets_with_pnl": 725,
   "closed_trades": 1377,
   "closed_trades_with_known_cost": 643,
   "sells_with_unknown_basis_usd": 483314.3810134743,
   "trades_with_unpriced_gas": 10,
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
