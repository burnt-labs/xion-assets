---
title: Registry release tags and artifact versions use different prefixes
type: gotcha
scope: "{.github/workflows/update-*-chain-registry.yaml,public/chain-registry/**/*.json}"
confidence: 1.0
sources: [105, 106]
updated: 2026-11-30
---
Xion download directories retain the release tag's leading `v`, but archive filenames omit it, including for release candidates.
For example, mainnet uses `download/v33.0.2/xiond_33.0.2_linux_amd64.tar.gz`; testnet uses `download/v33.0.2-rc2/xiond_33.0.2-rc2_linux_amd64.tar.gz`.
Both registry-update workflows correctly compute `version=${TAG_NAME#v}` for checksum lookup, but their JSON-writing jq calls bind `$version` to `TAG_NAME` instead, reproducing the broken `xiond_v...` filenames corrected in PRs #105 and #106.
Keep registry `tag`, `recommended_version`, and `compatible_versions` v-prefixed; use a separate unprefixed artifact-version argument when building binary URLs in both `chain.json` and `versions.json`.
Review generated updates against the release's `xiond-<unprefixed-version>-checksums.txt`, checking all four platform filenames and checksum query values rather than trusting the generated URLs.
