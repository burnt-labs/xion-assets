---
title: Served registry mirrors preserve upstream fields with local pricing exceptions
type: convention
scope: "public/chain-registry/**"
confidence: 0.99
sources: [125, 126]
updated: 2026-12-23
---
The mainnet and testnet registry directories mirror upstream files except for dashboard-only CoinGecko IDs.
README.md's “Upstream registry files” section requires changes to be applied on current upstream files, preserving upstream-maintained socials, symbols, version names, peers, APIs, explorers and snapshots.
The local exceptions are `stable-coin-2` on verUSD in both asset lists and `elys-network` on mainnet ELYS; these IDs are present in the checked-in asset lists but must be omitted from upstream PRs.
PRs #125 and #126 follow the upstream Mintscan `/address/` path while updating release metadata.
Review registry edits against this mirror boundary rather than treating upstream-maintained fields as independent local configuration.
Related: [[registry-dependency-replacement-pins]], [[release-archive-version-format]].
