# Provider probe

UTC: 2026-12-05 11:06:02

| chain | provider | usable | max getLogs range | p50 ms | p95 ms | burst errors /30 | depth 10k/100k/1M | agrees | first error |
|---|---|---|---|---|---|---|---|---|---|
| ethereum | publicnode | True | 1 | 103 | 105 | 0 | Y/Y/Y | True |  |
| ethereum | llamarpc | False | None | None | None | None | - | None | RpcError: HTTP 525: {"type":"https://developers.cloudflare.com/support/troubleshooting/http-status-codes/cloudflare-5xx- |
| ethereum | cloudflare | False | None | None | None | None | - | None | RpcError: Cannot fulfill request |
| ethereum | ankr | False | None | None | None | None | - | None | RpcError: malformed or mismatched JSON-RPC response: {"jsonrpc": "2.0", "error": {"code": -32000, "message": "Unauthorized: You mu |
| ethereum | drpc | True | 10 | 40 | 60 | 0 | Y/Y/Y | True |  |
| ethereum | 1rpc | False | 0 | 217 | 7037 | 2 | N/Y/N | None | headers: RpcError: HTTP 410: {"error":"This endpoint has been discontinued.","message":"For an up to date list of available endpo |
| ethereum | private-1 | False | None | None | None | None | - | None | RpcError: transport error: URLError |
| ethereum | private-2 | False | None | None | None | None | - | None | RpcError: transport error: URLError |
| base | base-official | False | 0 | 96 | 106 | 0 | Y/Y/Y | None |  |
| base | publicnode | True | 1 | 104 | 116 | 0 | Y/Y/Y | True |  |
| base | llamarpc | False | None | None | None | None | - | None | RpcError: HTTP 525: {"type":"https://developers.cloudflare.com/support/troubleshooting/http-status-codes/cloudflare-5xx- |
| base | ankr | False | None | None | None | None | - | None | RpcError: malformed or mismatched JSON-RPC response: {"jsonrpc": "2.0", "error": {"code": -32000, "message": "Unauthorized: You mu |
| base | drpc | True | 100 | 41 | 110 | 0 | Y/Y/Y | True |  |
| base | 1rpc | False | 10 | 2201 | 7542 | 2 | Y/Y/Y | None | headers: RpcError: HTTP 429: {"jsonrpc": "2.0", "id": null, "error": {"code": -32005, "message": "Rate limit exceeded on Nodies p |
| base | private-1 | True | 100 | 201 | 331 | 0 | Y/Y/Y | True |  |

## Selection
```
{
 "ethereum": {
  "ranked": [
   "drpc",
   "publicnode"
  ],
  "primary": "drpc",
  "verifier": "publicnode",
  "ranges": {
   "drpc": 10,
   "publicnode": 1
  }
 },
 "base": {
  "ranked": [
   "private-1",
   "drpc",
   "publicnode"
  ],
  "primary": "private-1",
  "verifier": "drpc",
  "ranges": {
   "private-1": 100,
   "drpc": 100,
   "publicnode": 1
  }
 }
}
```
