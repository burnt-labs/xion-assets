---
title: Historical binary replacements are gated by network replay coverage
type: convention
scope: "public/chain-registry/**/versions.json"
confidence: 0.96
sources: [129, 131]
updated: 2027-01-01
---
Historical entries move to rebuilt patch releases only after a genesis replay of that network covers the entry's whole height range without AppHash or consensus failure; entries still under replay retain their existing binaries.
PRs #129 and #131 explicitly state this gate. The checked-out registries reflect selective replacements, including testnet v19 and mainnet v31, v33 and v34 in #131, with rebuilt releases added to compatible_versions while upgrade names, heights and proposals remain unchanged.
Review historical binary replacements for network-specific replay evidence rather than assuming every published rebuild should immediately replace every older entry.
Related: [[registry-upstream-mirror-boundary]], [[release-archive-version-format]].
