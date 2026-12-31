---
title: Release archive filenames use the version without the tag prefix
type: gotcha
scope: ".github/workflows/update-*-chain-registry.yaml"
confidence: 0.99
sources: [119, 123, 130]
updated: 2026-12-31
---
Registry binary URLs use a `v`-prefixed release directory but an unprefixed archive version: `download/v36.0.0-rc4/xiond_36.0.0-rc4_linux_amd64.tar.gz`.
The testnet workflow computes `${TAG_NAME#v}` for checksum lookup, but its JSON updates bind jq `$version` to `TAG_NAME`, inserting an extra `v` into archive filenames in both chain.json and versions.json.
PRs #123 and #130 repaired generated output; the checked-in testnet chain.json has unprefixed archive versions, while the workflow still has the faulty binding.
When reviewing generated release updates, compare all four archive names with the release assets and checksum entries, not just the tag or workflow status. Keep recommended_version and compatible_versions v-prefixed when correcting archive interpolation.
Related: [[registry-dependency-replacement-pins]].
