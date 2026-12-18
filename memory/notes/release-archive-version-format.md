---
title: Release archive filenames use the version without the tag prefix
type: gotcha
scope: ".github/workflows/update-*-chain-registry.yaml"
confidence: 0.99
sources: [119, 123]
updated: 2026-12-18
---
Registry binary URLs use a `v`-prefixed release directory but an unprefixed archive version: `download/v35.0.0-rc6/xiond_35.0.0-rc6_linux_amd64.tar.gz`.
The testnet workflow computes `${TAG_NAME#v}` for checksum lookup, but its JSON updates bind jq `$version` to `TAG_NAME`, inserting an extra `v` into archive filenames.
The checked-in testnet `chain.json` has the correct filenames; PR #123 repaired generated output rather than adopting it unchanged.
When reviewing generated release updates, compare all four archive names with the release assets and checksum entries, not just the tag or workflow status.
Related: [[registry-dependency-replacement-pins]].
