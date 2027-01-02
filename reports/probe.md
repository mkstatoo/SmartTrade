# Provider probe

UTC: 2027-01-02 19:35:53

| chain | provider | usable | max getLogs range | p50 ms | p95 ms | burst errors /30 | depth 10k/100k/1M | agrees | first error |
|---|---|---|---|---|---|---|---|---|---|
| ethereum | publicnode | True | 1 | 120 | 136 | 0 | Y/Y/Y | True |  |
| ethereum | llamarpc | False | None | None | None | None | - | None | RpcError: HTTP 525: {"type":"https://developers.cloudflare.com/support/troubleshooting/http-status-codes/cloudflare-5xx- |
| ethereum | cloudflare | True | 10 | 73 | 95 | 0 | Y/Y/Y | True |  |
| ethereum | ankr | False | None | None | None | None | - | None | RpcError: malformed or mismatched JSON-RPC response: {"jsonrpc": "2.0", "error": {"code": -32000, "message": "Unauthorized: You mu |
| ethereum | drpc | True | 10 | 55 | 59 | 0 | Y/Y/Y | True |  |
| ethereum | 1rpc | False | 0 | 169 | 855 | 0 | N/Y/Y | None | headers: RpcError: HTTP 429: {"jsonrpc":"2.0","id":null,"error":{"code":-32005,"message":"You've reached your monthly quota limit |
| ethereum | private-1 | False | None | None | None | None | - | None | RpcError: transport error: URLError |
| ethereum | private-2 | False | None | None | None | None | - | None | RpcError: transport error: URLError |
| base | base-official | False | 0 | 89 | 98 | 0 | Y/Y/Y | None |  |
| base | publicnode | True | 1 | 121 | 1135 | 0 | Y/Y/Y | True |  |
| base | llamarpc | False | None | None | None | None | - | None | RpcError: HTTP 525: {"type":"https://developers.cloudflare.com/support/troubleshooting/http-status-codes/cloudflare-5xx- |
| base | ankr | False | None | None | None | None | - | None | RpcError: malformed or mismatched JSON-RPC response: {"jsonrpc": "2.0", "error": {"code": -32000, "message": "Unauthorized: You mu |
| base | drpc | False | 0 | 61 | 66 | 0 | Y/N/N | None | headers: RpcError: HTTP 429: {"id":43,"jsonrpc":"2.0","error":{"message":"You reached Public endpoint rate limit, please upgrade  |
| base | 1rpc | False | None | None | None | None | - | None | RpcError: HTTP 429: {"jsonrpc": "2.0", "id": null, "error": {"code": -32005, "message": "Rate limit exceeded on Nodies p |
| base | private-1 | True | 500 | 210 | 212 | 0 | Y/Y/Y | True |  |

## Selection
```
{
 "ethereum": {
  "ranked": [
   "drpc",
   "cloudflare",
   "publicnode"
  ],
  "primary": "drpc",
  "verifier": "cloudflare",
  "ranges": {
   "drpc": 10,
   "cloudflare": 10,
   "publicnode": 1
  }
 },
 "base": {
  "ranked": [
   "private-1",
   "publicnode"
  ],
  "primary": "private-1",
  "verifier": "publicnode",
  "ranges": {
   "private-1": 500,
   "publicnode": 1
  }
 }
}
```
