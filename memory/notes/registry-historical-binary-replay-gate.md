---
title: Historical binary replacements are gated by network replay coverage
type: convention
scope: "public/chain-registry/**/versions.json"
confidence: 0.93
sources: [129]
updated: 2026-12-31
---
Historical entries move to rebuilt patch releases only after a genesis replay of that network covers the entry's whole height range without AppHash or consensus failure; entries still under replay retain their existing binaries.
PR #129 states this gate; mainnet versions.json reflects selective replacements for v25, v28, v29 and v30, retaining their upgrade names, heights and proposals and adding the rebuilt releases to compatible_versions.
Review historical binary replacements for network-specific replay evidence rather than assuming every published rebuild should immediately replace every older entry.
Related: [[registry-upstream-mirror-boundary]], [[release-archive-version-format]].
