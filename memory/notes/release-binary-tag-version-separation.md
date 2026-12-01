---
title: Release binary filenames use an unprefixed version, not the Git tag
type: gotcha
scope: "{.github/workflows/update-*-chain-registry.yaml,public/chain-registry/**}"
confidence: 1.0
sources: [105, 106]
updated: 2026-12-01
---
Xion release URLs retain `v` in the download directory but omit it from binary filenames: `download/v33.0.2/xiond_33.0.2_linux_amd64.tar.gz`; RC suffixes stay intact.
Both update workflows compute `version=${TAG_NAME#v}` and use it to extract checksums, but their jq calls pass `--arg version "${TAG_NAME}"` when generating chain.json and versions.json binary URLs.
That mismatch still exists in the checked-out workflows; PRs #105 and #106 corrected the generated URLs manually in the served registries.
Review release updates against `xiond-<unprefixed-version>-checksums.txt` for all four platforms, in both chain.json and the corresponding versions.json entry.
When changing the generator, separate the unprefixed filename version from the prefixed recommended version rather than globally stripping `v` from metadata.
