# xion-assets

This template should help get you started developing with Vue 3 in Vite.

## verUSD pricing reference

verUSD has no CoinGecko listing of its own. The served asset lists
(`public/chain-registry/xion/assetlist.json` and
`public/chain-registry/testnets/xiontestnet2/assetlist.json`) use
`coingecko_id: "stable-coin-2"`, the ID for
[Stable Coin (SBC) on CoinGecko](https://www.coingecko.com/en/coins/stable-coin-2),
so the account dashboard can price verUSD. This is an internal, temporary
reference (approved on 2026-10-05 in REL-412), not a verified relationship:
Brale issues both tokens, but they are separate assets (Brale lists `SBC` and
`verUSD` as distinct value types). It values verUSD at SBC's market USD price;
it is not a fixed $1 price or a verUSD market quote.

It is never published upstream: leave that line out of any `cosmos/chain-registry`
PR, and the Keplr config (`public/keplr/cosmos/xion-mainnet.json`) carries no
`coinGeckoId` for verUSD.

Once verUSD has its own CoinGecko listing, verify its API ID, replace
`stable-coin-2` in both asset lists, add the ID to the Keplr config and the upstream registries, and
remove this section.

## Upstream registry files

Nothing here pushes to `cosmos/chain-registry` automatically. The sync workflows
were removed (twiceburnt, 2026-12-17): they opened unsigned PRs from an automation
account that were never merged. Upstream changes go in as one signed PR opened by
hand from `burnt-labs/chain-registry`, built on upstream's current files.

`public/chain-registry/xion/` and `public/chain-registry/testnets/xiontestnet2/`
mirror upstream, apart from two CoinGecko ids kept only here for dashboard
pricing: `stable-coin-2` on verUSD and `elys-network` on the mainnet ELYS IBC
asset. Leave both out of upstream PRs. Fields upstream maintains (the `x`
socials key, the `USDC.n` symbol for Noble USDC, version entry names, community
peers, APIs, explorers and snapshots) must not be changed here. Before editing,
pull the current upstream file and apply your change on top of it.

## Recommended IDE Setup

[VSCode](https://code.visualstudio.com/) + [Volar](https://marketplace.visualstudio.com/items?itemName=Vue.volar) (and disable Vetur).

## Type Support for `.vue` Imports in TS

TypeScript cannot handle type information for `.vue` imports by default, so we replace the `tsc` CLI with `vue-tsc` for type checking. In editors, we need [Volar](https://marketplace.visualstudio.com/items?itemName=Vue.volar) to make the TypeScript language service aware of `.vue` types.

## Customize configuration

See [Vite Configuration Reference](https://vite.dev/config/).

## Project Setup

```sh
npm install
```

### Compile and Hot-Reload for Development

```sh
npm run dev
```

### Type-Check, Compile and Minify for Production

```sh
npm run build
```
