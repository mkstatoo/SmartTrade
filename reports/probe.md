# Provider probe

UTC: 2026-12-11 18:31:25

| chain | provider | usable | max getLogs range | p50 ms | p95 ms | burst errors /30 | depth 10k/100k/1M | agrees | first error |
|---|---|---|---|---|---|---|---|---|---|
| ethereum | publicnode | True | 1 | 118 | 134 | 0 | Y/Y/Y | True |  |
| ethereum | llamarpc | False | None | None | None | None | - | None | RpcError: HTTP 525: {"type":"https://developers.cloudflare.com/support/troubleshooting/http-status-codes/cloudflare-5xx- |
| ethereum | cloudflare | False | None | None | None | None | - | None | RpcError: Cannot fulfill request |
| ethereum | ankr | False | None | None | None | None | - | None | RpcError: malformed or mismatched JSON-RPC response: {"jsonrpc": "2.0", "error": {"code": -32000, "message": "Unauthorized: You mu |
| ethereum | drpc | True | 10 | 101 | 143 | 0 | Y/Y/Y | True |  |
| ethereum | 1rpc | False | None | None | None | None | - | None | RpcError: HTTP 502: {"type":"https://developers.cloudflare.com/support/troubleshooting/http-status-codes/cloudflare-5xx- |
| ethereum | private-1 | False | None | None | None | None | - | None | RpcError: transport error: URLError |
| ethereum | private-2 | False | None | None | None | None | - | None | RpcError: transport error: URLError |
| base | base-official | False | 0 | 102 | 113 | 0 | Y/Y/Y | None |  |
| base | publicnode | True | 1 | 118 | 148 | 0 | Y/Y/Y | True |  |
| base | llamarpc | False | None | None | None | None | - | None | RpcError: HTTP 525: {"type":"https://developers.cloudflare.com/support/troubleshooting/http-status-codes/cloudflare-5xx- |
| base | ankr | False | None | None | None | None | - | None | RpcError: malformed or mismatched JSON-RPC response: {"jsonrpc": "2.0", "error": {"code": -32000, "message": "Unauthorized: You mu |
| base | drpc | True | 100 | 98 | 160 | 0 | Y/Y/Y | True |  |
| base | 1rpc | False | None | None | None | None | - | None | RpcError: HTTP 410: {"error":"This endpoint has been discontinued.","message":"For an up to date list of available endpo |
| base | private-1 | True | 500 | 221 | 237 | 0 | Y/Y/Y | True |  |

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
   "private-1": 500,
   "drpc": 100,
   "publicnode": 1
  }
 }
}
```
