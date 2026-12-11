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
  "logs": 131252,
  "decoded": 126910,
  "decode_errors": 50,
  "reorgs": 0,
  "next_block": 26608633,
  "head": 26608783,
  "seconds": 64.5,
  "notes": [
   "stopped at max_blocks"
  ]
 },
 "range": [
  26608483,
  26608632
 ],
 "failover_switches": [],
 "decoded_by_kind": {
  "erc20_transfer": 122885,
  "uniswap_v3_swap": 2712,
  "uniswap_v2_swap": 1313
 },
 "decode_error_examples": [
  "Transfer needs 3 topics",
  "Transfer needs 3 topics",
  "Transfer needs 3 topics",
  "Transfer needs 3 topics",
  "Transfer needs 3 topics",
  "Transfer needs 3 topics",
  "Transfer needs 3 topics",
  "Transfer needs 3 topics",
  "Transfer needs 3 topics",
  "Transfer needs 3 topics"
 ],
 "log_counts": {
  "stored": 131252,
  "independent": 131252,
  "only_stored": 0,
  "only_independent": 0
 },
 "ingest_run2": {
  "blocks": 20,
  "logs": 11078,
  "reorgs": 0,
  "next_block": 26608653
 },
 "noncanonical_blocks": 0,
 "passed": true
}
```
