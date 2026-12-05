# Live verification (real chain data)

## ethereum: PASS
```
{
 "chain": "ethereum",
 "checks": {
  "blocks_contiguous": true,
  "stored_parent_chain_linked": true,
  "block_hashes_match_independent_provider": true,
  "logs_identical_to_independent_provider": true,
  "resume_continues_without_duplicates": true
 },
 "primary": "drpc",
 "verifier": "publicnode",
 "ranges": {
  "primary": 10,
  "verifier": 1
 },
 "ingest_run1": {
  "blocks": 150,
  "logs": 79585,
  "decoded": 78532,
  "decode_errors": 0,
  "reorgs": 0,
  "next_block": 26563413,
  "head": 26563563,
  "seconds": 46.1,
  "notes": [
   "stopped at max_blocks"
  ]
 },
 "range": [
  26563263,
  26563412
 ],
 "failover_switches": [],
 "decoded_by_kind": {
  "erc20_transfer": 68451,
  "uniswap_v3_swap": 7506,
  "uniswap_v2_swap": 2575
 },
 "decode_error_examples": [],
 "log_counts": {
  "stored": 79585,
  "independent": 79585,
  "only_stored": 0,
  "only_independent": 0
 },
 "ingest_run2": {
  "blocks": 20,
  "logs": 11437,
  "reorgs": 0,
  "next_block": 26563433
 },
 "noncanonical_blocks": 0,
 "passed": true
}
```
