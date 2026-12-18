# xion-assets — AGENTS.md

Frontend asset hub for Xion. Hosts chain registry data (served via the app), token lists, and chain configuration for wallets and explorers.

## Repository Structure

```
public/chain-registry/
  xion/               # Mainnet chain.json, assetlist.json, versions.json
  testnets/
    xiontestnet2/     # Testnet chain.json, assetlist.json, versions.json
src/                  # Frontend source
sources/              # Data sources (chain-registry, keplr, chainlist, xion-explorer)
```

## GitHub Workflows

### `update_chain_registry.yaml`

**Triggered by:**
- `workflow_call` from **`burnt-labs/xion`** `release-downstream.yaml` — fires on **every** xion release (rc and stable)
- `repository_dispatch` event type: `xion-assets-release-trigger`
- `workflow_dispatch` — manual with input: `release_tag`

**What it does:**
1. Fetches release checksums from `https://github.com/burnt-labs/xion/releases/download/<tag>/xiond-<version>-checksums.txt`
2. Reads `go.mod` from the release tag to extract SDK/IBC/cosmwasm versions
3. Updates `public/chain-registry/xion/versions.json` with the new version entry
4. Updates `public/chain-registry/xion/chain.json` codebase section
5. Creates a PR

### `ai_pr_bot.yaml`

AI-assisted PR review on pull request events.

### `test-gemfury-packages.yaml`

**Triggered by:** Schedule (Monday 12:00 PM EET) + manual

Tests that Gemfury-distributed packages install correctly.

## Upstream Triggers

| Source | Workflow | Condition |
|--------|----------|-----------|
| `burnt-labs/xion` | `release-downstream.yaml` | Any xion release published |

## Downstream Triggers

None. Nothing here opens PRs on `cosmos/chain-registry` (the sync workflows were removed on 2026-12-17; see README, "Upstream registry files").

## Updating Chain Registry Manually

When chain registry data needs manual updates:
1. Edit `public/chain-registry/xion/chain.json` — update `codebase.tag`, `recommended_version`, binaries, SDK versions
2. Edit `public/chain-registry/xion/versions.json` — add new version entry
3. Mirror the same change upstream in one signed PR from `burnt-labs/chain-registry`, built on upstream's current files (README, "Upstream registry files")

## Secrets Required

| Secret | Purpose |
|--------|---------|
| `GH_TOKEN_FOR_RELEASE_AUTOMATION` | Push to chain-registry repos |
| `GH_TOKEN_FOR_RELEASE_AUTOMATION_2` | Alternate token for PRs |
| `CLAUDE_API_KEY` | AI PR bot |
| `GEMFURY_API_TOKEN` | Package testing |
| `NOTIFY_DEVOPS_SLACK_APP_BOT_TOKEN` | Slack notifications |

## Learned rules

<!-- tribunal:learned-rules:start -->
- Use `runs-on: ubicloud-standard-2` for direct GitHub Actions jobs; do not introduce GitHub-hosted runner labels such as `ubuntu-latest`.
- When updating registry binaries in `chain.json` and `versions.json`, retain the leading `v` in the release download directory but omit it from the archive filename (for example, `download/v33.0.2-rc2/xiond_33.0.2-rc2_linux_amd64.tar.gz`); verify all four platform URLs resolve and their SHA-256 values match the release's `xiond-<version-without-v>-checksums.txt`.
- For binary-only replacements within an existing upgrade entry, append the new tag to `compatible_versions` without removing still-compatible tags, retain the upgrade's height and proposal, and preserve dependency `version`/`repo`/`tag` pins unless the release changes them; keep the current `chain.json` codebase and its matching `versions.json` entry in sync.

- Tribunal's data for this repository (review guidance, memory notes and feedback records) is kept at https://github.com/burnt-labs/xion-assets/tree/tribunal/data; what is kept and who can read it: https://github.com/burnt-labs/tribunal/blob/main/docs/data-policy.md. It is private: ask a Tribunal maintainer for read access.
<!-- tribunal:learned-rules:end -->
