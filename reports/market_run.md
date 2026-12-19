# Wallet attribution on real Ethereum data

run at 2026-12-19 08:19:53 UTC. Everything below is a measurement of THIS run only.

- **window blocks (discovery + watch)**: 300 + 3600
- **pools watched**: 33
- **receipts stored / errors / inconsistent**: 18641 / 0 / 0
- **trades (confirmed / mismatch)**: 2562 (2396 / 166)
- **share of swap txs that became a trade**: 0.2163
- **chainlink check**: pass
- **second provider check**: True
- **balance-state check**: pass
- **cross-pool price deviation (median / max %)**: 0.07064155180209582 / 1.1904389282824743
- **wallets with a confirmed trade**: 1106
- **integrity**: no integrity problem found by the checks above

```json
{
 "at_utc": "2026-12-19 08:19:53",
 "chain": "ethereum",
 "steps": {
  "ingest_discovery": {
   "ok": true,
   "seconds": 31.7
  },
  "discover_pools": {
   "ok": true,
   "seconds": 126.3
  },
  "ingest_watch": {
   "ok": true,
   "seconds": 357.8
  },
  "ingest_fresh_tail": {
   "ok": true,
   "seconds": 4.6
  },
  "chainlink_check": {
   "ok": true,
   "seconds": 0.6
  },
  "eth_price_by_pool": {
   "ok": true,
   "seconds": 0.0
  },
  "collect_tail_receipts": {
   "ok": true,
   "seconds": 41.6
  },
  "derive_tail": {
   "ok": true,
   "seconds": 0.4
  },
  "state_check": {
   "ok": true,
   "seconds": 4.0
  },
  "collect_receipts": {
   "ok": true,
   "seconds": 1889.1
  },
  "derive_trades": {
   "ok": true,
   "seconds": 3.1
  },
  "second_provider_check": {
   "ok": true,
   "seconds": 15.8
  },
  "cross_pool_prices": {
   "ok": true,
   "seconds": 0.1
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
   "seconds": 8.6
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
  "head": 26663171,
  "discovery": [
   26659257,
   26659556
  ],
  "watch": [
   26659557,
   26663202
  ]
 },
 "discovery_ingest": {
  "blocks": 300,
  "logs": 7439,
  "decoded": 7439,
  "decode_errors": 0,
  "reorgs": 0,
  "next_block": 26659557,
  "notes": [
   "stopped at max_blocks"
  ]
 },
 "discovery": {
  "swaps_seen": 7439,
  "pools_seen": 1172,
  "candidates": 300,
  "verified": 228,
  "rejected_unverified": 72,
  "dropped_tokens": [],
  "unpriced_swaps": {
   "no_eth_price": 10,
   "no_quote_leg": 234,
   "degenerate_swap": 2
  },
  "eth_points": 899,
  "eth_outliers_dropped": 0,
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
    "swaps": 88,
    "usd_volume": 1128498.622530071
   },
   {
    "pool": "0x56534741cd8b152df6d48adf7ac51f75169a83b2",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "WBTC/USDT",
    "swaps": 99,
    "usd_volume": 421107.830949
   },
   {
    "pool": "0x109830a1aaad605bbf02a9dfa7b0b92ec2fb7daa",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 100,
    "pair": "wstETH/WETH",
    "swaps": 17,
    "usd_volume": 308006.76873554115
   },
   {
    "pool": "0x1d42064fc4beb5f8aaf85f4617ae8b3b5b8bd801",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "UNI/WETH",
    "swaps": 39,
    "usd_volume": 244024.38865181038
   },
   {
    "pool": "0xfaa318479b7755b2dbfdd34dc306cb28b420ad12",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "UNI/WETH",
    "swaps": 165,
    "usd_volume": 166074.6557899821
   },
   {
    "pool": "0x09c5f9b273de8d41e5dce0867ca67e78c92a3a32",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 100,
    "pair": "cirBTC/USDC",
    "swaps": 118,
    "usd_volume": 136387.119168
   },
   {
    "pool": "0xe12959c09e80f3228c52c517cf70ea6eb13d5e10",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 100,
    "pair": "cirBTC/WETH",
    "swaps": 83,
    "usd_volume": 101898.60331315029
   },
   {
    "pool": "0x4674abc5796e1334b5075326b39b748bee9eaa34",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "AAVE/WETH",
    "swaps": 59,
    "usd_volume": 91859.95916661937
   },
   {
    "pool": "0xa6cc3c2531fdaa6ae1a3ca84c2855806728693e8",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "LINK/WETH",
    "swaps": 10,
    "usd_volume": 89198.71156593211
   },
   {
    "pool": "0x433a00819c771b33fa7223a5b3499b24fbcd1bbc",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 10000,
    "pair": "wTAO/WETH",
    "swaps": 16,
    "usd_volume": 84435.35640839612
   },
   {
    "pool": "0x99ac8ca7087fa4a2a1fb6357269965a2014abc35",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "WBTC/USDC",
    "swaps": 20,
    "usd_volume": 74158.051509
   },
   {
    "pool": "0xd1a6d317778852f58b2b7a923b36ed104539c21d",
    "role": "watch",
    "kind": "uniswap_v2",
    "fee": null,
    "pair": "WETH/CLI",
    "swaps": 109,
    "usd_volume": 65816.8183893538
   },
   {
    "pool": "0x9db9e0e53058c89e5b94e29621a205198648425b",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "WBTC/USDT",
    "swaps": 15,
    "usd_volume": 63774.679526
   },
   {
    "pool": "0xcbcdf9626bc03e24f779434178a73a0b4bad62ed",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "WBTC/WETH",
    "swaps": 6,
    "usd_volume": 43249.56865170623
   },
   {
    "pool": "0xa3f558aebaecaf0e11ca4b2199cc5ed341edfd74",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "LDO/WETH",
    "swaps": 18,
    "usd_volume": 42694.79141998228
   },
   {
    "pool": "0xc3db44adc1fcdfd5671f555236eae49f4a8eea18",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "ENA/WETH",
    "swaps": 21,
    "usd_volume": 32298.941762008875
   },
   {
    "pool": "0xadfbb48758b2c7318611a640aee948773308d94f",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 100,
    "pair": "WETH/MOGJAK",
    "swaps": 108,
    "usd_volume": 29485.44061878616
   },
   {
    "pool": "0x5ab53ee1d50eef2c1dd3d5402789cd27bb52c1bb",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "AAVE/WETH",
    "swaps": 9,
    "usd_volume": 28810.741642395154
   },
   {
    "pool": "0xa43fe16908251ee70ef74718545e4fe6c5ccec9f",
    "role": "watch",
    "kind": "uniswap_v2",
    "fee": null,
    "pair": "PEPE/WETH",
    "swaps": 13,
    "usd_volume": 26700.966511345934
   },
   {
    "pool": "0x5d4f3c6fa16908609bac31ff148bd002aa6b8c83",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "LINK/WETH",
    "swaps": 46,
    "usd_volume": 22235.772662545773
   },
   {
    "pool": "0xe6ff8b9a37b0fab776134636d9981aa778c4e718",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 100,
    "pair": "WBTC/WETH",
    "swaps": 75,
    "usd_volume": 20940.4604077476
   },
   {
    "pool": "0xb54614c883632e3693b3513bdc7d522c55589fbe",
    "role": "watch",
    "kind": "uniswap_v2",
    "fee": null,
    "pair": "BLOX/WETH",
    "swaps": 44,
    "usd_volume": 20881.92822129911
   },
   {
    "pool": "0x41a561b972039a9ccb975a4c17b84c9f95099e15",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "ADI/USDC",
    "swaps": 36,
    "usd_volume": 17296.056901
   },
   {
    "pool": "0x2982d3295a0e1a99e6e88ece0e93ffdfc5c761ae",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "wTAO/WETH",
    "swaps": 16,
    "usd_volume": 16603.831789370583
   },
   {
    "pool": "0x465e56cd21ad47d4d4790f17de5e0458f20c3719",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "WETH/GALA",
    "swaps": 167,
    "usd_volume": 13822.001784518208
   },
   {
    "pool": "0xa29fe6ef9592b5d408cca961d0fb9b1faf497d6d",
    "role": "watch",
    "kind": "uniswap_v2",
    "fee": null,
    "pair": "WETH/DEXT",
    "swaps": 14,
    "usd_volume": 12841.590912864778
   },
   {
    "pool": "0x7b1e5d984a43ee732de195628d20d05cfabc3cc7",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "WETH/ONDO",
    "swaps": 21,
    "usd_volume": 12302.794821260772
   },
   {
    "pool": "0xd3d2e2692501a5c9ca623199d38826e513033a17",
    "role": "watch",
    "kind": "uniswap_v2",
    "fee": null,
    "pair": "UNI/WETH",
    "swaps": 23,
    "usd_volume": 12171.388780494195
   },
   {
    "pool": "0x15aa01580ae866f9ff4dbe45e06e307941d90c7b",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "WETH/cbBTC",
    "swaps": 9,
    "usd_volume": 11418.182342217964
   },
   {
    "pool": "0xf763bb342eb3d23c02ccb86312422fe0c1c17e94",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 10000,
    "pair": "wTAO/USDC",
    "swaps": 17,
    "usd_volume": 11336.996682
   },
   {
    "pool": "0x88e6a0c2ddd26feeb64f039a2c41296fcb3f5640",
    "role": "reference",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "USDC/WETH",
    "swaps": 274,
    "usd_volume": 1720958.028854
   },
   {
    "pool": "0x11b815efb8f581194ae79006d24e0d814b7697f6",
    "role": "reference",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "WETH/USDT",
    "swaps": 269,
    "usd_volume": 1241222.816173
   },
   {
    "pool": "0x8ad599c3a0ff1de082011efddc58f1908eb6e6d8",
    "role": "reference",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "USDC/WETH",
    "swaps": 37,
    "usd_volume": 508236.930506
   }
  ]
 },
 "watch_ingest": {
  "blocks": 3600,
  "logs": 24870,
  "decoded": 24870,
  "decode_errors": 0,
  "reorgs": 0,
  "next_block": 26663157,
  "notes": [
   "stopped at max_blocks"
  ],
  "fresh_tail": {
   "blocks": 46,
   "logs": 368,
   "next_block": 26663203
  }
 },
 "eth_series": {
  "points": 6506,
  "outliers_dropped": 6,
  "min": 1484.4769237300743,
  "max": 1588.3357660365243
 },
 "chainlink": {
  "feed": "0x5f4ec3df9cbd43714fe2740f5e3616155c5b8419",
  "samples": [
   {
    "block": 26663195,
    "blocks_behind_head": 19,
    "chainlink": 1584.84092434,
    "from_swaps": 1579.7439757044597,
    "deviation_pct": 0.32160632384370214,
    "feed_updated_at_block": 26663158,
    "feed_age_blocks": 37,
    "from_swaps_at_feed_update": 1584.568244812796,
    "lag_corrected_deviation_pct": 0.017205482456706122
   },
   {
    "block": 26663196,
    "blocks_behind_head": 18,
    "chainlink": 1584.84092434,
    "from_swaps": 1578.6269181818182,
    "deviation_pct": 0.39209021314045217,
    "feed_updated_at_block": 26663158,
    "feed_age_blocks": 38,
    "from_swaps_at_feed_update": 1584.568244812796,
    "lag_corrected_deviation_pct": 0.017205482456706122
   },
   {
    "block": 26663197,
    "blocks_behind_head": 17,
    "chainlink": 1584.84092434,
    "from_swaps": 1578.6045443349553,
    "deviation_pct": 0.3935019539984329,
    "feed_updated_at_block": 26663158,
    "feed_age_blocks": 39,
    "from_swaps_at_feed_update": 1584.568244812796,
    "lag_corrected_deviation_pct": 0.017205482456706122
   },
   {
    "block": 26663198,
    "blocks_behind_head": 16,
    "chainlink": 1584.84092434,
    "from_swaps": 1577.9873403471645,
    "deviation_pct": 0.43244617725212403,
    "feed_updated_at_block": 26663158,
    "feed_age_blocks": 40,
    "from_swaps_at_feed_update": 1584.568244812796,
    "lag_corrected_deviation_pct": 0.017205482456706122
   },
   {
    "block": 26663199,
    "blocks_behind_head": 15,
    "chainlink": 1584.84092434,
    "from_swaps": 1577.663218661886,
    "deviation_pct": 0.4528975475001117,
    "feed_updated_at_block": 26663158,
    "feed_age_blocks": 41,
    "from_swaps_at_feed_update": 1584.568244812796,
    "lag_corrected_deviation_pct": 0.017205482456706122
   },
   {
    "block": 26663201,
    "blocks_behind_head": 13,
    "chainlink": 1584.84092434,
    "from_swaps": 1578.3216639382917,
    "deviation_pct": 0.41135108903268336,
    "feed_updated_at_block": 26663158,
    "feed_age_blocks": 43,
    "from_swaps_at_feed_update": 1584.568244812796,
    "lag_corrected_deviation_pct": 0.017205482456706122
   }
  ],
  "unavailable": 0,
  "raw_median_deviation_pct": 0.40242652151555813,
  "raw_max_deviation_pct": 0.4528975475001117,
  "basis": "lag_corrected (swap price at the moment the feed last updated)",
  "median_deviation_pct": 0.017205482456706122,
  "max_deviation_pct": 0.017205482456706122,
  "distinct_feed_rounds": 1,
  "criterion": "pass if >=3 samples, median <= 0.75% and max <= 1.5% on the stated basis (feed threshold 0.5% + swap noise)",
  "status": "pass"
 },
 "eth_price_by_pool": [
  {
   "pool": "0x88e6a0c2",
   "fee": 500,
   "swaps": 4407,
   "median_signed_dev_pct": -0.0363,
   "median_abs_dev_pct": 0.059,
   "p95_abs_dev_pct": 0.1628
  },
  {
   "pool": "0x11b815ef",
   "fee": 500,
   "swaps": 3630,
   "median_signed_dev_pct": 0.0622,
   "median_abs_dev_pct": 0.0678,
   "p95_abs_dev_pct": 0.1677
  },
  {
   "pool": "0x8ad599c3",
   "fee": 3000,
   "swaps": 518,
   "median_signed_dev_pct": 0.0109,
   "median_abs_dev_pct": 0.1024,
   "p95_abs_dev_pct": 0.5136
  }
 ],
 "state_check": {
  "candidates": 27,
  "checked": 27,
  "exact_match": 27,
  "unavailable": 0,
  "mismatches": [],
  "match_rate": 1.0,
  "criterion": "pass if >=10 checked and >=90% equal (other transactions of the same wallet in the same block legitimately differ)",
  "status": "pass"
 },
 "receipts": {
  "stored": 18641,
  "transfers": 133547,
  "errors": 0,
  "inconsistent_with_getlogs": 0,
  "decode_errors": 0,
  "notes": []
 },
 "trades": {
  "txs_examined": 18641,
  "txs_without_receipt": 0,
  "trades": 2562,
  "confirmed": 2396,
  "mismatch": 166,
  "skips_by_reason": {
   "no_eth_price": 6,
   "quote_only": 6838,
   "no_sender_transfer": 11582,
   "zero_net_flow": 457,
   "degenerate_swap": 5
  },
  "eth_points": 6506,
  "eth_outliers_dropped": 6
 },
 "attribution": {
  "swap_txs_excluding_quote_only": 11803,
  "txs_with_a_trade": 2553,
  "share_with_a_trade": 0.2163,
  "confirmed_share_of_trades": 0.9352
 },
 "second_provider": {
  "receipts_checked": 50,
  "receipt_mismatches": [],
  "receipt_fetch_errors": 0,
  "trade_wallets_checked": 29,
  "wallet_mismatches": [],
  "tx_fetch_errors": 0,
  "passed": true
 },
 "cross_pool_prices": {
  "buckets_compared": 581,
  "tokens_compared": 6,
  "median_deviation_pct": 0.07064155180209582,
  "p90_deviation_pct": 0.20596873952767003,
  "max_deviation_pct": 1.1904389282824743
 },
 "trade_export": {
  "trades": 2562,
  "bytes": 423036
 },
 "volume_coverage": {
  "priced_swaps_usd_total": 58772936.81092252,
  "by_class": {
   "skipped:no_sender_transfer": {
    "usd": 43422398.82430164,
    "share": 0.7388,
    "swaps": 10676
   },
   "skipped:quote_only": {
    "usd": 12715143.380763413,
    "share": 0.2163,
    "swaps": 2429
   },
   "attributed_to_a_wallet": {
    "usd": 2249798.713467844,
    "share": 0.0383,
    "swaps": 2661
   },
   "skipped:zero_net_flow": {
    "usd": 382785.6421833501,
    "share": 0.0065,
    "swaps": 661
   },
   "skipped:no_eth_price": {
    "usd": 1648.098065,
    "share": 0.0,
    "swaps": 1
   },
   "skipped:degenerate_swap": {
    "usd": 1162.1521412725854,
    "share": 0.0,
    "swaps": 15
   }
  },
  "note": "volume-weighted: the share of traded USD whose wallet we know; txs counted without weights would overstate it"
 },
 "unattributed_beneficiaries": {
  "sampled": 300,
  "final_recipient_is": {
   "contract": 196,
   "no_final_recipient": 90,
   "eoa": 14
  },
  "code_lookup_errors": 0,
  "most_repeated_recipients": [
   {
    "to": "0x51c72848c68a965f66fa7a88855f9f7784502a7f",
    "txs": 55
   },
   {
    "to": "0xe41698520e4817b55c1841859a36847d50f0c82f",
    "txs": 19
   },
   {
    "to": "0x000000000004444c5dc75cb358380d2e3de08a90",
    "txs": 10
   },
   {
    "to": "0xcceef8a17d01e0097bd1ab51687754c86456363b",
    "txs": 6
   },
   {
    "to": "0x941ddc62f8699f448e86c798e62520550616503d",
    "txs": 5
   }
  ],
  "note": "diagnostic only: an EOA recipient suggests a real user behind a relayer (a possible later attribution rule); a contract suggests a bot or aggregator"
 },
 "tx_targets": {
  "top_to_for_txs_with_a_trade": [
   {
    "to": "0xdfa8ead9129d2053f307e9370570a33118619ea0",
    "txs": 1062
   },
   {
    "to": "0x68b3465833fb72a70ecdf485e0e4c7bd8665fc45",
    "txs": 773
   },
   {
    "to": "0xe592427a0aece92de3edee1f18e0157c05861564",
    "txs": 206
   },
   {
    "to": "0x23617e59a5925b2a4bf75d73ff6711cd0b29de85",
    "txs": 105
   },
   {
    "to": "0x6131b5fae19ea4f9d964eac0408e4408b66337b5",
    "txs": 36
   },
   {
    "to": "0x8feab81d36e7576107d5de0758c1b839be31b4f6",
    "txs": 31
   },
   {
    "to": "0x881d40237659c251811cec9c364ef91dc08d300c",
    "txs": 25
   },
   {
    "to": "0x7a250d5630b4cf539739df2c5dacb4c659f2488d",
    "txs": 24
   }
  ],
  "top_to_for_unattributed_txs": [
   {
    "to": "0x51c72848c68a965f66fa7a88855f9f7784502a7f",
    "txs": 3431
   },
   {
    "to": "0xe41698520e4817b55c1841859a36847d50f0c82f",
    "txs": 742
   },
   {
    "to": "0x278d858f05b94576c1e6f73285886876ff6ef8d2",
    "txs": 523
   },
   {
    "to": "0x2b60606ab2f88997f36771551a6119d65dae9ff4",
    "txs": 397
   },
   {
    "to": "0x43f3c2464359f30025fa0374a0f080a7e24aafa8",
    "txs": 233
   },
   {
    "to": "0x0c8c5891a41078cef36970932d5c05dc1de7288b",
    "txs": 213
   },
   {
    "to": "0x111f686ff7e5361e87d632376a82d894a33fdcd4",
    "txs": 181
   },
   {
    "to": "0xeff6cb8b614999d130e537751ee99724d01aa167",
    "txs": 134
   }
  ],
  "unattributed_txs": 9758,
  "note": "addresses are not labelled here; a 'to' that is frequent among attributed trades is a public router, one that appears only among unattributed txs is typically a private bot contract"
 },
 "wallets": {
  "pnl_overview": {
   "wallets_with_a_known_cost_closed_trade": 380,
   "closed_trades_with_known_cost": 565,
   "win_rate_on_those": 0.0531,
   "total_realized_known_cost_usd": -104676.0,
   "total_unrealized_usd_all_wallets": 17493.16,
   "top_by_realized_known_cost": [
    {
     "wallet": "0xf4792f0c8307634c9f9f9547502f97bb6fc79378",
     "closed_trades": 24,
     "closed_with_known_cost": 12,
     "wins": 11,
     "realized_pnl_known_cost_usd": 47.76607504274986,
     "unrealized_pnl_usd": 12.99885121803609,
     "fees_in_trades_usd": 1.0237928447656008,
     "sells_with_unknown_basis_usd": 1886.4557588546604,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0x180a9cba22ec14e6206a387ba998cfc4727e5f87",
     "closed_trades": 2,
     "closed_with_known_cost": 1,
     "wins": 1,
     "realized_pnl_known_cost_usd": 43.89823098671529,
     "unrealized_pnl_usd": 0.0,
     "fees_in_trades_usd": 0.7310215340883921,
     "sells_with_unknown_basis_usd": 57.194834225342376,
     "open_positions_marked_at_last_price": 0
    },
    {
     "wallet": "0x5112a07d999722bec4b3fe5621a9684b0797bfb5",
     "closed_trades": 7,
     "closed_with_known_cost": 7,
     "wins": 7,
     "realized_pnl_known_cost_usd": 40.79040558210192,
     "unrealized_pnl_usd": 67.66269833917855,
     "fees_in_trades_usd": 0.4435370582147759,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0x64d2a8488f7825d1602ea069b6f89aeb8d808b8a",
     "closed_trades": 1,
     "closed_with_known_cost": 1,
     "wins": 1,
     "realized_pnl_known_cost_usd": 15.324564263536871,
     "unrealized_pnl_usd": 0.0,
     "fees_in_trades_usd": 0.5524787623943528,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 0
    },
    {
     "wallet": "0x295fc34f1742c4e8bd1bfeb3711be567919fa72d",
     "closed_trades": 1,
     "closed_with_known_cost": 1,
     "wins": 1,
     "realized_pnl_known_cost_usd": 6.24270181059044,
     "unrealized_pnl_usd": 0.1988637751621783,
     "fees_in_trades_usd": 0.06999593489537939,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0xf80cacd82b00da8c669e9f7bbbd80e320a40c8fb",
     "closed_trades": 1,
     "closed_with_known_cost": 1,
     "wins": 1,
     "realized_pnl_known_cost_usd": 1.9005246372387905,
     "unrealized_pnl_usd": 0.0,
     "fees_in_trades_usd": 0.11304241024272142,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 0
    },
    {
     "wallet": "0xae1c398af92b55ba37c6decd9ae2f9f9c2a630b2",
     "closed_trades": 4,
     "closed_with_known_cost": 3,
     "wins": 1,
     "realized_pnl_known_cost_usd": 1.8824723891250355,
     "unrealized_pnl_usd": -272.44491232461985,
     "fees_in_trades_usd": 0.6680910208077772,
     "sells_with_unknown_basis_usd": 8.41073309447821,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0x07cecb2047468c6f60c9b071e75209c43204c82c",
     "closed_trades": 2,
     "closed_with_known_cost": 1,
     "wins": 1,
     "realized_pnl_known_cost_usd": 0.17233744487666627,
     "unrealized_pnl_usd": 0.20887112749516243,
     "fees_in_trades_usd": 0.09782939121372479,
     "sells_with_unknown_basis_usd": 6.884413193536284,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0x49bd7f11015d460b3258eea3bc3611d92264aea5",
     "closed_trades": 4,
     "closed_with_known_cost": 1,
     "wins": 1,
     "realized_pnl_known_cost_usd": 0.12539797883216042,
     "unrealized_pnl_usd": 0.0,
     "fees_in_trades_usd": 0.1232533311667485,
     "sells_with_unknown_basis_usd": 1379.9825356098472,
     "open_positions_marked_at_last_price": 0
    },
    {
     "wallet": "0x1eebcbc480d5ba42803ad1597648257f4c15e09c",
     "closed_trades": 1,
     "closed_with_known_cost": 1,
     "wins": 1,
     "realized_pnl_known_cost_usd": 0.034625757549527826,
     "unrealized_pnl_usd": 1.2572198252589226,
     "fees_in_trades_usd": 0.14225898490649716,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 1
    }
   ],
   "bottom_by_realized_known_cost": [
    {
     "wallet": "0xccb71847c2276865f3b589c1941da1427ed501b9",
     "closed_trades": 1,
     "closed_with_known_cost": 1,
     "wins": 0,
     "realized_pnl_known_cost_usd": -1017.4325161398073,
     "unrealized_pnl_usd": 0.0,
     "fees_in_trades_usd": 0.05980540340169813,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 0
    },
    {
     "wallet": "0xfa02cbd7de18787d273d2c7ce9e1b3eb5a16283d",
     "closed_trades": 1,
     "closed_with_known_cost": 1,
     "wins": 0,
     "realized_pnl_known_cost_usd": -770.4270645165662,
     "unrealized_pnl_usd": 0.0,
     "fees_in_trades_usd": 0.05676411582683903,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 0
    },
    {
     "wallet": "0xcc097ff5dcf13cc55358ec2acdc0bdd4d57cf113",
     "closed_trades": 1,
     "closed_with_known_cost": 1,
     "wins": 0,
     "realized_pnl_known_cost_usd": -745.3903403924193,
     "unrealized_pnl_usd": 0.0,
     "fees_in_trades_usd": 0.04890107152673455,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 0
    },
    {
     "wallet": "0xef2e61674a55e7c30b0c7d60cb205f5c3d764813",
     "closed_trades": 1,
     "closed_with_known_cost": 1,
     "wins": 0,
     "realized_pnl_known_cost_usd": -729.3457005376182,
     "unrealized_pnl_usd": 0.0,
     "fees_in_trades_usd": 0.05394474119045739,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 0
    },
    {
     "wallet": "0x6964e8335e834c123108d975d6c6c68a3b12ef18",
     "closed_trades": 1,
     "closed_with_known_cost": 1,
     "wins": 0,
     "realized_pnl_known_cost_usd": -705.873002902864,
     "unrealized_pnl_usd": 0.0,
     "fees_in_trades_usd": 0.05833589369085055,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 0
    }
   ],
   "unrealized_caveat": "marked at the LAST execution price seen in this window; in thin pools that price is not what a position could be sold for, so treat it as indicative only",
   "caveat": "observed only inside this window: no history before it, so cost basis of earlier holdings is unknown (excluded, never invented); wallets are tx.from only; execution price only (no off-chain costs); a ranking from one window is NOT evidence of skill"
  },
  "wallets": 1203,
  "wallets_with_confirmed_trade": 1106,
  "wallets_with_2plus_trades": 518,
  "top_by_usd": [
   {
    "wallet": "0xe6705fccaf951870ef24463c88a81f31610efba4",
    "trades": 1,
    "usd": 196991.36645749578
   },
   {
    "wallet": "0x572b4de5be467f6e7210f77940d462b9b8ef3ea5",
    "trades": 1,
    "usd": 161774.592851249
   },
   {
    "wallet": "0x344344fbb1354d275357c4b404d912fb0f1073be",
    "trades": 4,
    "usd": 96502.25519883071
   },
   {
    "wallet": "0x3c724cae41c75f88a25fe45f2ea6f125747af440",
    "trades": 1,
    "usd": 88473.211972
   },
   {
    "wallet": "0xd5d059581f794657d2f82cadcd6ae484ccffd3fa",
    "trades": 5,
    "usd": 86841.04637269421
   },
   {
    "wallet": "0x5929d94eb4c41d91955154465a58a531ad4cf7b8",
    "trades": 1,
    "usd": 50531.425680160566
   },
   {
    "wallet": "0x7f78c085441419f163a9a25522052240040366ef",
    "trades": 1,
    "usd": 46907.2747212319
   },
   {
    "wallet": "0x799419bf54a475ff6e5d13470f30854956005ebf",
    "trades": 2,
    "usd": 45926.875140243756
   },
   {
    "wallet": "0x3dc11742ed7c31f678e752d1afac83ea85022071",
    "trades": 1,
    "usd": 45599.203538531896
   },
   {
    "wallet": "0x5860be9d3daa084fdf05c3cecef14c1c49eb329a",
    "trades": 1,
    "usd": 44632.6358300385
   }
  ],
  "pnl": {
   "wallets_with_pnl": 1106,
   "closed_trades": 1389,
   "closed_trades_with_known_cost": 565,
   "sells_with_unknown_basis_usd": 376571.8300688552,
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
