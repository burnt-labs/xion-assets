---
title: CODEOWNERS team references use organization and team slug only
type: gotcha
scope: ".github/CODEOWNERS"
confidence: 0.96
sources: [127]
updated: 2026-12-24
---
GitHub team owners use `@organization/team-slug`, not a nested team hierarchy.
The checked-out wildcard owner is `@burnt-labs/burnt-engineering/burnt-devops`; PR #127 proposes `@burnt-labs/burnt-devops` without changing ownership scope.
The file's commented nested-group examples are not valid guidance for GitHub team references.
When editing owners, use the team's actual slug and validate with GitHub's repository `codeowners/errors` endpoint; the PR reports this change clears the existing error.
Do not infer approval enforcement from this file alone: branch rules and team access are configured separately.
