# Ink Points Radar

**Live: https://habib54y.github.io/ink-points-radar/**

![Ink Points Radar](og-thumbnail.jpg)

Unofficial, read-only Ink Chain (57073) points and wallet activity tracker. One self-contained `index.html` — inline CSS/JS, no build step, no backend, no wallet connection. Built by [@Novelp99](https://x.com/Novelp99). Official Ink: [@inkonchain](https://x.com/inkonchain).

Paste a 0x address, ENS name, Ink explorer link or transaction hash. Deep links work too: `?address=0x…` auto-checks on load.

## Data sources (all public, fetched from the visitor's browser)

| Source | Endpoint | Shown |
|---|---|---|
| Nado rewards | `POST https://api.prod.nado.xyz/rewards/v1` (`nado_points`, `ink_airdrop`, `nado_xpoints`) | Nado points, rank, tier, epochs, INK allocation (assumed 18 decimals, may not be final), xStocks boost earned through Nado only |
| Merkl | `GET https://api.merkl.xyz/v4/users/{address}/rewards?chainId=57073` | TydroInkPoints earned/claimed/pending/claimable, other rewards, claim link |
| Ink explorer (Blockscout) | `https://explorer.inkonchain.com/api/v2/addresses/{address}` + `/counters`, `/transactions`, `/token-balances` | Tx count, ETH balance, active days/weeks/months, unique contracts, fees, habit estimates, top contracts, tokens/NFTs |
| ENS | `GET https://api.ensideas.com/ens/resolve/{name}` | ENS name → address |

Notes:

- **Total xStocks xPoints are not shown** — xStocks has no public points API and balances require signing in at https://defi.xstocks.fi/points. Only the Nado-side boost is displayed, clearly labelled.
- Nado's `nado_points` query is live but not in Nado's published docs, so it could change; the card shows an honest error if it does.
- Activity stats sample the most recent 1,000 transactions at most. Swaps/bridges/liquidity/mints are heuristics from contract method names, not protocol-verified counts.
- The 0–100 Ink Activity Score is this site's own community formula (documented on the page), not an official Ink score and not a promise of any reward.
- Points/allocations come from third-party APIs and can change or be wrong. Not financial advice. Never enter a seed phrase or private key anywhere.

## Tech

Static GitHub Pages site, one `index.html`, no backend, no build step, no API
keys — every source above is a public browser-CORS API. `og-thumbnail.jpg`
(1600×900) is the share-preview image.

## Disclaimer

Unofficial community tool, not affiliated with Ink, Nado, Merkl, Tydro or
xStocks. Points and allocations come from third-party APIs and can change.
Not financial advice. Never enter a seed phrase or private key anywhere.

## License

MIT — see [LICENSE](LICENSE). The Ink name and logos belong to their owners.
