# Team memory index

_Generated; do not edit by hand. Read full notes with memory_read._

## convention
- **Historical binary replacements are gated by network replay coverage** (`registry-historical-binary-replay-gate`) ["public/chain-registry/**/versions.json"] — Historical entries move to rebuilt patch releases only after
- **Served registry mirrors preserve upstream fields with local pricing exceptions** (`registry-upstream-mirror-boundary`) ["public/chain-registry/**"] — The mainnet and testnet registry directories mirror upstream

## gotcha
- **CODEOWNERS team references use organization and team slug only** (`codeowners-team-slug-format`) [".github/CODEOWNERS"] — GitHub team owners use `@organization/team-slug`, not a nest
- **Registry dependency metadata preserves effective replacement pins** (`registry-dependency-replacement-pins`) ["public/chain-registry/**"] — Dependency `version` alone does not identify the effective d
- **Release archive filenames use the version without the tag prefix** (`release-archive-version-format`) [".github/workflows/update-*-chain-registry.yaml"] — Registry binary URLs use a `v`-prefixed release directory bu
