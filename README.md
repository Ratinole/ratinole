# Ratinole

Track NVIDIA GPU compute rewards and estimate operating costs. Built on Elysium.

[X @RatinoleHQ](https://x.com/RatinoleHQ)

## What it does

1. **Estimates** what a GPU keeps after electricity, fees and overhead, with every assumption visible.
2. **Reads** a Nosana node's public record, rewards and uptime. No wallet needed.
3. **Connects** a wallet on Elysium (chain ID 99901, gas in HYPE) and reads its HYPE balance.

Ratinole never holds funds, never asks for a signature, and has no account system. Settings live in your browser. Swaps are planned for Elysium and are not available yet.

## $RAT

Coming soon on Elysium. Until a contract address is published on the site and on @RatinoleHQ, any address you see is not ours. The app does not need the token.

## Files

```
index.html        the whole site (single file)
api/rpc.js        read-only Elysium JSON-RPC proxy
api/price.js      NOS price proxy
api/markets.js    Nosana market list proxy
api/node.js       Nosana node lookup proxy
logos/            wallet logos
```

## Deploy

Push to GitHub and import the repo in Vercel. No build step.

## Configuration

| Name | Where | What |
|---|---|---|
| `LIVE.rpc`, `LIVE.chainId` | `LIVE` object in `index.html` | Elysium RPC and chain ID |
| `LIVE.wcId` | `LIVE` object | WalletConnect project ID |
| `LIVE.ratinole.addr` | `$RAT token record` block | Set once $RAT is deployed |

## Disclaimer

Independent analytics interface. Estimates are not guarantees. Not investment advice. The software has not been audited.
