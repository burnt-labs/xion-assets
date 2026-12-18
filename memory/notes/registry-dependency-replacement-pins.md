---
title: Registry dependency metadata preserves effective replacement pins
type: gotcha
scope: "public/chain-registry/**"
confidence: 0.98
sources: [118, 119, 123]
updated: 2026-12-18
---
Dependency `version` alone does not identify the effective dependency: registry entries also retain `repo` and `tag` for fork or pseudo-version pins.
Testnet v35 records SDK `v0.55.2` with burnt-labs tag `v0.55.2-xion.2`, wasmd `v0.70.6` with `v0.70.6-xion.1`, and IBC `v11` with a full pseudo-version tag.
The testnet update workflow reads only go.mod `Require` entries; its existing-version branch reconstructs the entire entry with version-only dependency objects, dropping these pins.
PR #123 preserved the pins when replacing the recommended binary. Review generated dependency metadata against the release's effective go.mod replacements, preserving repo/tag when applicable.
Related: [[release-archive-version-format]].
