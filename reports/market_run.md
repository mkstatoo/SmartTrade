# Wallet attribution on real Ethereum data

run at 2026-12-26 08:56:24 UTC. Everything below is a measurement of THIS run only.

- **window blocks (discovery + watch)**: 300 + 3600
- **pools watched**: 33
- **receipts stored / errors / inconsistent**: 22793 / 0 / 0
- **trades (confirmed / mismatch)**: 5398 (5210 / 188)
- **share of swap txs that became a trade**: 0.4546
- **chainlink check**: pass
- **second provider check**: True
- **balance-state check**: pass
- **cross-pool price deviation (median / max %)**: 0.04579059114923893 / 0.46171555191194075
- **wallets with a confirmed trade**: 1196
- **integrity**: no integrity problem found by the checks above

```json
{
 "at_utc": "2026-12-26 08:56:24",
 "chain": "ethereum",
 "steps": {
  "ingest_discovery": {
   "ok": true,
   "seconds": 25.5
  },
  "discover_pools": {
   "ok": true,
   "seconds": 132.1
  },
  "ingest_watch": {
   "ok": true,
   "seconds": 374.6
  },
  "ingest_fresh_tail": {
   "ok": true,
   "seconds": 3.3
  },
  "chainlink_check": {
   "ok": true,
   "seconds": 0.4
  },
  "eth_price_by_pool": {
   "ok": true,
   "seconds": 0.1
  },
  "collect_tail_receipts": {
   "ok": true,
   "seconds": 35.3
  },
  "derive_tail": {
   "ok": true,
   "seconds": 0.4
  },
  "state_check": {
   "ok": true,
   "seconds": 5.6
  },
  "collect_receipts": {
   "ok": true,
   "seconds": 2193.3
  },
  "derive_trades": {
   "ok": true,
   "seconds": 3.9
  },
  "second_provider_check": {
   "ok": true,
   "seconds": 21.0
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
   "seconds": 0.1
  },
  "unattributed_beneficiaries": {
   "ok": true,
   "seconds": 7.5
  },
  "tx_targets": {
   "ok": true,
   "seconds": 0.1
  },
  "wallet_summary": {
   "ok": true,
   "seconds": 0.2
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
  "head": 26713472,
  "discovery": [
   26709558,
   26709857
  ],
  "watch": [
   26709858,
   26713505
  ]
 },
 "discovery_ingest": {
  "blocks": 300,
  "logs": 6652,
  "decoded": 6652,
  "decode_errors": 0,
  "reorgs": 0,
  "next_block": 26709858,
  "notes": [
   "stopped at max_blocks"
  ]
 },
 "discovery": {
  "swaps_seen": 6652,
  "pools_seen": 878,
  "candidates": 300,
  "verified": 252,
  "rejected_unverified": 48,
  "dropped_tokens": [],
  "unpriced_swaps": {
   "no_eth_price": 101,
   "no_quote_leg": 141
  },
  "eth_points": 700,
  "eth_outliers_dropped": 1,
  "constants": {
   "0xc02aaa39": true,
   "0xa0b86991": true,
   "0xdac17f95": true,
   "0x6b175474": true
  },
  "pools": [
   {
    "pool": "0xe93dc496dbc669d7ee4f03b0eb0a10bb13a4b2a4",
    "role": "watch",
    "kind": "uniswap_v2",
    "fee": null,
    "pair": "USDC/DUCK",
    "swaps": 17,
    "usd_volume": 8429765.067802
   },
   {
    "pool": "0x4585fe77225b41b697c938b018e2ac67ac5a20c0",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "WBTC/WETH",
    "swaps": 41,
    "usd_volume": 370823.3007547917
   },
   {
    "pool": "0x56534741cd8b152df6d48adf7ac51f75169a83b2",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "WBTC/USDT",
    "swaps": 51,
    "usd_volume": 103710.744478
   },
   {
    "pool": "0xea5cfd8f30ec506fa19a8f730bf058bea3767bf3",
    "role": "watch",
    "kind": "uniswap_v2",
    "fee": null,
    "pair": "FUKU/WETH",
    "swaps": 561,
    "usd_volume": 96597.4721517717
   },
   {
    "pool": "0xcd4abaf39691dcbb877165b7ba6d04ec6436c22a",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 10000,
    "pair": "LIT/WETH",
    "swaps": 55,
    "usd_volume": 85810.56868150324
   },
   {
    "pool": "0x9ee33d9c1a602ea7437f645b592722ed62be8e0d",
    "role": "watch",
    "kind": "uniswap_v2",
    "fee": null,
    "pair": "FUKU/WETH",
    "swaps": 445,
    "usd_volume": 63000.90982350103
   },
   {
    "pool": "0x09c5f9b273de8d41e5dce0867ca67e78c92a3a32",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 100,
    "pair": "cirBTC/USDC",
    "swaps": 77,
    "usd_volume": 56411.381064
   },
   {
    "pool": "0xfaa318479b7755b2dbfdd34dc306cb28b420ad12",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "UNI/WETH",
    "swaps": 36,
    "usd_volume": 35518.34091170562
   },
   {
    "pool": "0x41a561b972039a9ccb975a4c17b84c9f95099e15",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "ADI/USDC",
    "swaps": 51,
    "usd_volume": 33778.523136
   },
   {
    "pool": "0x0cc8449fc9995c4d6969b50d358ff288c0123f26",
    "role": "watch",
    "kind": "uniswap_v2",
    "fee": null,
    "pair": "FUKU/WETH",
    "swaps": 157,
    "usd_volume": 27357.27673426232
   },
   {
    "pool": "0xfff8d5fff6ee3226fa2f5d7d5d8c3ff785be9c74",
    "role": "watch",
    "kind": "uniswap_v2",
    "fee": null,
    "pair": "KEKIUS/WETH",
    "swaps": 83,
    "usd_volume": 21335.529059621967
   },
   {
    "pool": "0xe12959c09e80f3228c52c517cf70ea6eb13d5e10",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 100,
    "pair": "cirBTC/WETH",
    "swaps": 33,
    "usd_volume": 18547.78206185734
   },
   {
    "pool": "0x99ac8ca7087fa4a2a1fb6357269965a2014abc35",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "WBTC/USDC",
    "swaps": 7,
    "usd_volume": 14812.259482
   },
   {
    "pool": "0x5ab53ee1d50eef2c1dd3d5402789cd27bb52c1bb",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "AAVE/WETH",
    "swaps": 4,
    "usd_volume": 14657.255442037207
   },
   {
    "pool": "0x5d4f3c6fa16908609bac31ff148bd002aa6b8c83",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "LINK/WETH",
    "swaps": 31,
    "usd_volume": 13921.41828926912
   },
   {
    "pool": "0x1d42064fc4beb5f8aaf85f4617ae8b3b5b8bd801",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "UNI/WETH",
    "swaps": 4,
    "usd_volume": 13624.387513328353
   },
   {
    "pool": "0xb3014e8171155e90aa2d9ca995db069a89aabe06",
    "role": "watch",
    "kind": "uniswap_v2",
    "fee": null,
    "pair": "FUKU/WETH",
    "swaps": 35,
    "usd_volume": 13111.798887789104
   },
   {
    "pool": "0x25647e01bd0967c1b9599fa3521939871d1d0888",
    "role": "watch",
    "kind": "uniswap_v2",
    "fee": null,
    "pair": "WETH/SUPER",
    "swaps": 21,
    "usd_volume": 8523.46215326648
   },
   {
    "pool": "0xa3f558aebaecaf0e11ca4b2199cc5ed341edfd74",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "LDO/WETH",
    "swaps": 6,
    "usd_volume": 6826.144550450084
   },
   {
    "pool": "0x859f7092f56c43bb48bb46de7119d9c799716cdf",
    "role": "watch",
    "kind": "uniswap_v2",
    "fee": null,
    "pair": "XCN/WETH",
    "swaps": 15,
    "usd_volume": 6218.805003529374
   },
   {
    "pool": "0xac4fd96fcf729390a3c8044422a529028ec36751",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 10000,
    "pair": "WETH/STRK",
    "swaps": 10,
    "usd_volume": 6176.497066574991
   },
   {
    "pool": "0xeaf9579c37063fd8090388d89a90d81e35a46068",
    "role": "watch",
    "kind": "uniswap_v2",
    "fee": null,
    "pair": "XRP /WETH",
    "swaps": 6,
    "usd_volume": 6033.722243307193
   },
   {
    "pool": "0x764510ab1d39cf300e7abe8f5b8977d18f290628",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 3000,
    "pair": "SKY/WETH",
    "swaps": 13,
    "usd_volume": 5442.68399246922
   },
   {
    "pool": "0x97a5a0b2d7ed3accb7fd6404a1f5ca29320905af",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 10000,
    "pair": "TORN/WETH",
    "swaps": 2,
    "usd_volume": 5246.101706204851
   },
   {
    "pool": "0xbe69eb8ee10b3b51f9cdb4aa0d4c7fe83971a650",
    "role": "watch",
    "kind": "uniswap_v2",
    "fee": null,
    "pair": "REACT/USDT",
    "swaps": 30,
    "usd_volume": 4966.717542
   },
   {
    "pool": "0x5bc558ee2081d31b08611067caf1894a0b172a1f",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 100,
    "pair": "DYPE/USDT",
    "swaps": 90,
    "usd_volume": 4949.919754
   },
   {
    "pool": "0x52c77b0cb827afbad022e6d6caf2c44452edbc39",
    "role": "watch",
    "kind": "uniswap_v2",
    "fee": null,
    "pair": "WETH/SPX",
    "swaps": 13,
    "usd_volume": 4802.635148569268
   },
   {
    "pool": "0xddba4aaccda11adba5ef71343e42d0ca884e70e6",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 10000,
    "pair": "FT/USDC",
    "swaps": 7,
    "usd_volume": 4763.520325
   },
   {
    "pool": "0xe6ff8b9a37b0fab776134636d9981aa778c4e718",
    "role": "watch",
    "kind": "uniswap_v3",
    "fee": 100,
    "pair": "WBTC/WETH",
    "swaps": 26,
    "usd_volume": 4643.853071365306
   },
   {
    "pool": "0xfdff388619d31341f7825e4641e96678a6ecd857",
    "role": "watch",
    "kind": "uniswap_v2",
    "fee": null,
    "pair": "GOAT/WETH",
    "swaps": 21,
    "usd_volume": 4484.226011557946
   },
   {
    "pool": "0x88e6a0c2ddd26feeb64f039a2c41296fcb3f5640",
    "role": "reference",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "USDC/WETH",
    "swaps": 232,
    "usd_volume": 695842.340601
   },
   {
    "pool": "0x11b815efb8f581194ae79006d24e0d814b7697f6",
    "role": "reference",
    "kind": "uniswap_v3",
    "fee": 500,
    "pair": "WETH/USDT",
    "swaps": 159,
    "usd_volume": 260381.500999
   },
   {
    "pool": "0xe0554a476a092703abdb3ef35c80e0d76d32939f",
    "role": "reference",
    "kind": "uniswap_v3",
    "fee": 100,
    "pair": "USDC/WETH",
    "swaps": 542,
    "usd_volume": 178651.448207
   }
  ]
 },
 "watch_ingest": {
  "blocks": 3600,
  "logs": 27623,
  "decoded": 27623,
  "decode_errors": 0,
  "reorgs": 0,
  "next_block": 26713458,
  "notes": [
   "stopped at max_blocks"
  ],
  "fresh_tail": {
   "blocks": 48,
   "logs": 198,
   "next_block": 26713506
  }
 },
 "eth_series": {
  "points": 8510,
  "outliers_dropped": 3,
  "min": 1518.409160506329,
  "max": 1618.6965492106021
 },
 "chainlink": {
  "feed": "0x5f4ec3df9cbd43714fe2740f5e3616155c5b8419",
  "samples": [
   {
    "block": 26713500,
    "blocks_behind_head": 17,
    "chainlink": 1566.3167,
    "from_swaps": 1565.9550644135766,
    "deviation_pct": 0.023088280066435526,
    "feed_updated_at_block": 26713461,
    "feed_age_blocks": 39,
    "from_swaps_at_feed_update": 1566.7772777056123,
    "lag_corrected_deviation_pct": 0.02940514556297544
   },
   {
    "block": 26713501,
    "blocks_behind_head": 16,
    "chainlink": 1566.3167,
    "from_swaps": 1568.6947133437993,
    "deviation_pct": 0.15182200022506742,
    "feed_updated_at_block": 26713461,
    "feed_age_blocks": 40,
    "from_swaps_at_feed_update": 1566.7772777056123,
    "lag_corrected_deviation_pct": 0.02940514556297544
   },
   {
    "block": 26713502,
    "blocks_behind_head": 15,
    "chainlink": 1566.3167,
    "from_swaps": 1567.8929800701499,
    "deviation_pct": 0.10063610189112758,
    "feed_updated_at_block": 26713461,
    "feed_age_blocks": 41,
    "from_swaps_at_feed_update": 1566.7772777056123,
    "lag_corrected_deviation_pct": 0.02940514556297544
   },
   {
    "block": 26713503,
    "blocks_behind_head": 14,
    "chainlink": 1566.3167,
    "from_swaps": 1567.703585831043,
    "deviation_pct": 0.0885444068267377,
    "feed_updated_at_block": 26713461,
    "feed_age_blocks": 42,
    "from_swaps_at_feed_update": 1566.7772777056123,
    "lag_corrected_deviation_pct": 0.02940514556297544
   },
   {
    "block": 26713504,
    "blocks_behind_head": 13,
    "chainlink": 1566.3167,
    "from_swaps": 1567.3782390686542,
    "deviation_pct": 0.06777295221676607,
    "feed_updated_at_block": 26713461,
    "feed_age_blocks": 43,
    "from_swaps_at_feed_update": 1566.7772777056123,
    "lag_corrected_deviation_pct": 0.02940514556297544
   },
   {
    "block": 26713505,
    "blocks_behind_head": 12,
    "chainlink": 1566.3167,
    "from_swaps": 1567.0671604451527,
    "deviation_pct": 0.04791243336375123,
    "feed_updated_at_block": 26713461,
    "feed_age_blocks": 44,
    "from_swaps_at_feed_update": 1566.7772777056123,
    "lag_corrected_deviation_pct": 0.02940514556297544
   }
  ],
  "unavailable": 0,
  "raw_median_deviation_pct": 0.07815867952175189,
  "raw_max_deviation_pct": 0.15182200022506742,
  "basis": "lag_corrected (swap price at the moment the feed last updated)",
  "median_deviation_pct": 0.02940514556297544,
  "max_deviation_pct": 0.02940514556297544,
  "distinct_feed_rounds": 1,
  "criterion": "pass if >=3 samples, median <= 0.75% and max <= 1.5% on the stated basis (feed threshold 0.5% + swap noise)",
  "status": "pass"
 },
 "eth_price_by_pool": [
  {
   "pool": "0xe0554a47",
   "fee": 100,
   "swaps": 6569,
   "median_signed_dev_pct": -0.0076,
   "median_abs_dev_pct": 0.0229,
   "p95_abs_dev_pct": 0.1033
  },
  {
   "pool": "0x88e6a0c2",
   "fee": 500,
   "swaps": 3376,
   "median_signed_dev_pct": -0.0023,
   "median_abs_dev_pct": 0.0438,
   "p95_abs_dev_pct": 0.1266
  },
  {
   "pool": "0x11b815ef",
   "fee": 500,
   "swaps": 2445,
   "median_signed_dev_pct": 0.0603,
   "median_abs_dev_pct": 0.0625,
   "p95_abs_dev_pct": 0.1501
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
  "stored": 22793,
  "transfers": 127792,
  "errors": 0,
  "inconsistent_with_getlogs": 0,
  "decode_errors": 0,
  "notes": []
 },
 "trades": {
  "txs_examined": 22793,
  "txs_without_receipt": 0,
  "trades": 5398,
  "confirmed": 5210,
  "mismatch": 188,
  "skips_by_reason": {
   "no_eth_price": 10,
   "quote_only": 11048,
   "no_sender_transfer": 8810,
   "zero_net_flow": 271,
   "degenerate_swap": 4
  },
  "eth_points": 8510,
  "eth_outliers_dropped": 3
 },
 "attribution": {
  "swap_txs_excluding_quote_only": 11745,
  "txs_with_a_trade": 5339,
  "share_with_a_trade": 0.4546,
  "confirmed_share_of_trades": 0.9652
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
  "buckets_compared": 288,
  "tokens_compared": 3,
  "median_deviation_pct": 0.04579059114923893,
  "p90_deviation_pct": 0.14058316435792487,
  "max_deviation_pct": 0.46171555191194075
 },
 "trade_export": {
  "trades": 5398,
  "bytes": 860918
 },
 "volume_coverage": {
  "priced_swaps_usd_total": 16816740.847132977,
  "by_class": {
   "skipped:no_sender_transfer": {
    "usd": 9793483.08169636,
    "share": 0.5824,
    "swaps": 7024
   },
   "skipped:quote_only": {
    "usd": 4805346.6097466415,
    "share": 0.2857,
    "swaps": 2646
   },
   "attributed_to_a_wallet": {
    "usd": 2017875.9388185476,
    "share": 0.12,
    "swaps": 5440
   },
   "skipped:zero_net_flow": {
    "usd": 200035.21687142795,
    "share": 0.0119,
    "swaps": 298
   }
  },
  "note": "volume-weighted: the share of traded USD whose wallet we know; txs counted without weights would overstate it"
 },
 "unattributed_beneficiaries": {
  "sampled": 300,
  "final_recipient_is": {
   "no_final_recipient": 69,
   "contract": 211,
   "eoa": 20
  },
  "code_lookup_errors": 0,
  "most_repeated_recipients": [
   {
    "to": "0x51c72848c68a965f66fa7a88855f9f7784502a7f",
    "txs": 31
   },
   {
    "to": "0x836b336fca26913176efc45a5a6e5e72cd7bd13b",
    "txs": 26
   },
   {
    "to": "0x000000000004444c5dc75cb358380d2e3de08a90",
    "txs": 22
   },
   {
    "to": "0xe41698520e4817b55c1841859a36847d50f0c82f",
    "txs": 18
   },
   {
    "to": "0x278d858f05b94576c1e6f73285886876ff6ef8d2",
    "txs": 7
   }
  ],
  "note": "diagnostic only: an EOA recipient suggests a real user behind a relayer (a possible later attribution rule); a contract suggests a bot or aggregator"
 },
 "tx_targets": {
  "top_to_for_txs_with_a_trade": [
   {
    "to": "0x68b3465833fb72a70ecdf485e0e4c7bd8665fc45",
    "txs": 1697
   },
   {
    "to": "0x4313c378cc91ea583c91387b9216e2c03096b27f",
    "txs": 582
   },
   {
    "to": "0x7a250d5630b4cf539739df2c5dacb4c659f2488d",
    "txs": 561
   },
   {
    "to": "0x8feab81d36e7576107d5de0758c1b839be31b4f6",
    "txs": 399
   },
   {
    "to": "0xa5619f0bbb5277babbfdedc6b1ee2cd002fcb5a2",
    "txs": 333
   },
   {
    "to": "0x00000000e91fc5bad977c0cc4ad60557c06886a2",
    "txs": 227
   },
   {
    "to": "0xb300000b72deaeb607a12d5f54773d1c19c7028d",
    "txs": 203
   },
   {
    "to": "0x23617e59a5925b2a4bf75d73ff6711cd0b29de85",
    "txs": 188
   }
  ],
  "top_to_for_unattributed_txs": [
   {
    "to": "0x51c72848c68a965f66fa7a88855f9f7784502a7f",
    "txs": 1314
   },
   {
    "to": "0x836b336fca26913176efc45a5a6e5e72cd7bd13b",
    "txs": 1004
   },
   {
    "to": "0xe41698520e4817b55c1841859a36847d50f0c82f",
    "txs": 702
   },
   {
    "to": "0x5567954cd026cebfe486062cb75848e0f1c12e58",
    "txs": 286
   },
   {
    "to": "0x278d858f05b94576c1e6f73285886876ff6ef8d2",
    "txs": 276
   },
   {
    "to": "0x2b60606ab2f88997f36771551a6119d65dae9ff4",
    "txs": 252
   },
   {
    "to": "0x4337084d9e255ff0702461cf8895ce9e3b5ff108",
    "txs": 216
   },
   {
    "to": "0xab830fcccb4f20bad23b7669d58cb35a96d57d5a",
    "txs": 181
   }
  ],
  "unattributed_txs": 8069,
  "note": "addresses are not labelled here; a 'to' that is frequent among attributed trades is a public router, one that appears only among unattributed txs is typically a private bot contract"
 },
 "wallets": {
  "pnl_overview": {
   "wallets_with_a_known_cost_closed_trade": 356,
   "closed_trades_with_known_cost": 1419,
   "win_rate_on_those": 0.408,
   "total_realized_known_cost_usd": 8173.79,
   "total_unrealized_usd_all_wallets": 36188.69,
   "top_by_realized_known_cost": [
    {
     "wallet": "0x02fea91180c4cd164d1e0cc516b9f8dd319afa6b",
     "closed_trades": 27,
     "closed_with_known_cost": 27,
     "wins": 25,
     "realized_pnl_known_cost_usd": 928.0593666191186,
     "unrealized_pnl_usd": -1.1879012619430307,
     "fees_in_trades_usd": 42.403669046144834,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0x90e01c743f35cec24d5465b9f4ea6f4d2fe3f0bd",
     "closed_trades": 25,
     "closed_with_known_cost": 25,
     "wins": 19,
     "realized_pnl_known_cost_usd": 634.0499269856358,
     "unrealized_pnl_usd": 44.81535266674851,
     "fees_in_trades_usd": 13.951453615103071,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0xc6a304cad64c1c6922fbf320eb93ebc4307b4321",
     "closed_trades": 24,
     "closed_with_known_cost": 21,
     "wins": 17,
     "realized_pnl_known_cost_usd": 589.3415004596567,
     "unrealized_pnl_usd": 7.050667316081891,
     "fees_in_trades_usd": 112.15847229228395,
     "sells_with_unknown_basis_usd": 746.6605755918521,
     "open_positions_marked_at_last_price": 2
    },
    {
     "wallet": "0x19a1d87854ab81c127775aec0a7a4c29550e654e",
     "closed_trades": 2,
     "closed_with_known_cost": 2,
     "wins": 2,
     "realized_pnl_known_cost_usd": 560.2895162637636,
     "unrealized_pnl_usd": 0.0,
     "fees_in_trades_usd": 128.02165331773145,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 0
    },
    {
     "wallet": "0x4119a07182bcb90e891ed6cfdb090d4a89581bab",
     "closed_trades": 6,
     "closed_with_known_cost": 1,
     "wins": 1,
     "realized_pnl_known_cost_usd": 514.9157642086576,
     "unrealized_pnl_usd": 40.716519123338635,
     "fees_in_trades_usd": 30.32241813235521,
     "sells_with_unknown_basis_usd": 1545.3940363566471,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0x9c0c8690ca10f2366a4026beb1814481b9585c88",
     "closed_trades": 15,
     "closed_with_known_cost": 14,
     "wins": 14,
     "realized_pnl_known_cost_usd": 472.2882481419306,
     "unrealized_pnl_usd": -40.79179048229589,
     "fees_in_trades_usd": 28.913611730437704,
     "sells_with_unknown_basis_usd": 179.4142001065913,
     "open_positions_marked_at_last_price": 3
    },
    {
     "wallet": "0x227fb1a555e70b7e26ab27102741636f37430316",
     "closed_trades": 1,
     "closed_with_known_cost": 1,
     "wins": 1,
     "realized_pnl_known_cost_usd": 463.77042928531284,
     "unrealized_pnl_usd": 0.0,
     "fees_in_trades_usd": 3.24617533989461,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 0
    },
    {
     "wallet": "0x78502a50c809b3eff06ac54b805429b6b5c59086",
     "closed_trades": 22,
     "closed_with_known_cost": 19,
     "wins": 14,
     "realized_pnl_known_cost_usd": 431.6237157458361,
     "unrealized_pnl_usd": 0.0,
     "fees_in_trades_usd": 11.69781309986632,
     "sells_with_unknown_basis_usd": 417.3249389585754,
     "open_positions_marked_at_last_price": 0
    },
    {
     "wallet": "0xf341010d202ff7d04f7d0f1ab4079f56c30315c4",
     "closed_trades": 4,
     "closed_with_known_cost": 4,
     "wins": 3,
     "realized_pnl_known_cost_usd": 430.1212973084947,
     "unrealized_pnl_usd": 0.0,
     "fees_in_trades_usd": 7.3606207128544545,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 0
    },
    {
     "wallet": "0x68ebfb941f3e051a7c49f3b9d2ca219662689999",
     "closed_trades": 14,
     "closed_with_known_cost": 14,
     "wins": 12,
     "realized_pnl_known_cost_usd": 418.2327024708678,
     "unrealized_pnl_usd": 0.0,
     "fees_in_trades_usd": 15.100691215846421,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 0
    }
   ],
   "bottom_by_realized_known_cost": [
    {
     "wallet": "0xf6bbee8a2cb5718dca165f46c4a65043aa9c68be",
     "closed_trades": 14,
     "closed_with_known_cost": 6,
     "wins": 0,
     "realized_pnl_known_cost_usd": -1120.0453492257807,
     "unrealized_pnl_usd": -771.4616974921836,
     "fees_in_trades_usd": 1.7211898111527737,
     "sells_with_unknown_basis_usd": 1454.2186330134484,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0xcf0d7130ecd72101921de211c1e37cdc4a90c065",
     "closed_trades": 4,
     "closed_with_known_cost": 3,
     "wins": 1,
     "realized_pnl_known_cost_usd": -524.2066132971462,
     "unrealized_pnl_usd": 0.05167941243377685,
     "fees_in_trades_usd": 1.834242385618052,
     "sells_with_unknown_basis_usd": 1463.7364031664458,
     "open_positions_marked_at_last_price": 1
    },
    {
     "wallet": "0xe60d480d216449aa320db71e6fbb48667bd08b85",
     "closed_trades": 1,
     "closed_with_known_cost": 1,
     "wins": 0,
     "realized_pnl_known_cost_usd": -388.11664951919346,
     "unrealized_pnl_usd": 0.0,
     "fees_in_trades_usd": 0.25192010364768536,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 0
    },
    {
     "wallet": "0x7df22c667b0946496c75afe46b3110eafe4cf040",
     "closed_trades": 5,
     "closed_with_known_cost": 4,
     "wins": 0,
     "realized_pnl_known_cost_usd": -315.5186134241159,
     "unrealized_pnl_usd": 438.49624339308855,
     "fees_in_trades_usd": 10.93988409267315,
     "sells_with_unknown_basis_usd": 129.6284540530151,
     "open_positions_marked_at_last_price": 4
    },
    {
     "wallet": "0x7f282a3313bc8e375f2f0893a8518b4b00ed6e55",
     "closed_trades": 1,
     "closed_with_known_cost": 1,
     "wins": 0,
     "realized_pnl_known_cost_usd": -304.87615991008045,
     "unrealized_pnl_usd": 0.0,
     "fees_in_trades_usd": 0.37966275649340986,
     "sells_with_unknown_basis_usd": 0.0,
     "open_positions_marked_at_last_price": 0
    }
   ],
   "unrealized_caveat": "marked at the LAST execution price seen in this window; in thin pools that price is not what a position could be sold for, so treat it as indicative only",
   "caveat": "observed only inside this window: no history before it, so cost basis of earlier holdings is unknown (excluded, never invented); wallets are tx.from only; execution price only (no off-chain costs); a ranking from one window is NOT evidence of skill"
  },
  "wallets": 1274,
  "wallets_with_confirmed_trade": 1196,
  "wallets_with_2plus_trades": 624,
  "top_by_usd": [
   {
    "wallet": "0x42b06f82a3540c8d5464bd782b62a0e65492df52",
    "trades": 25,
    "usd": 331468.4633656125
   },
   {
    "wallet": "0x6ddf7358fa008bfdcb1245d37504f0b15c60f4b1",
    "trades": 2,
    "usd": 84606.69723827297
   },
   {
    "wallet": "0x2750b2ef6a2df4542ed9514f910a4d828ddd9004",
    "trades": 136,
    "usd": 52632.450782096465
   },
   {
    "wallet": "0xc17bcc7b881b4e36bfe77a018247596a7b459bdf",
    "trades": 1,
    "usd": 49656.33926326694
   },
   {
    "wallet": "0x846241b9d77642f956ec5990a8218ed769d5180a",
    "trades": 2,
    "usd": 48870.25503142638
   },
   {
    "wallet": "0x5c3f126c107ee8c914e6a5b3d21f40d4f83937f4",
    "trades": 1,
    "usd": 41126.79449
   },
   {
    "wallet": "0xafdc02632db4c611f538db79279c476e1a2c7b51",
    "trades": 8,
    "usd": 34061.57460372274
   },
   {
    "wallet": "0x2a859f4398527f30fe71e5a2667da56ab081b6e2",
    "trades": 3,
    "usd": 28295.180569
   },
   {
    "wallet": "0x1ef261c36d76f063fd51f90eb65840064b860abe",
    "trades": 32,
    "usd": 27319.259049
   },
   {
    "wallet": "0xab0290364a026fd8ef7fe26bbfcb2fb755900eef",
    "trades": 32,
    "usd": 26962.08122
   }
  ],
  "pnl": {
   "wallets_with_pnl": 1196,
   "closed_trades": 2507,
   "closed_trades_with_known_cost": 1419,
   "sells_with_unknown_basis_usd": 665317.9344207512,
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
