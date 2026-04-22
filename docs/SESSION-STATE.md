# Munitor Session State

## Last Updated
2026-04-16

## Current Status
All work merged to develop. PR #6 merged: pnpm support (GH-5) + obsidian-plugin pipeline type (9th pipeline type). 616 tests passing. Dev snapshot published. obsidian-penny onboarded as first obsidian-plugin consumer (PR #3 merged, CI green).

## Branches
- `develop` at `b83dc90` (current, up to date with origin)
- `main` at `1e558c1` (behind develop)
- `feature/GH-5-pnpm-support` -- merged and deleted

## Tags / Releases
- `v0.1.0` -- Initial stable release (7 pipeline types)
- `v0.1.1` -- Supplemental images, health check, Trivy bump
- `v0.1.2` -- Overridable org defaults (PR #1)
- `v0.2.0` -- Gradle-webapp pipeline type (PR #2), marked as Latest

## Key Facts
- Pipeline types (9): java-webapp, gradle-webapp, node-api, node-webapp, terraform, validate-cd-repo, sdk-distribution, argocd-apps, **obsidian-plugin**
- Latest stable orb: kof22/munitor@0.2.0
- Dev snapshot: kof22/munitor@dev:snapshot (pnpm + obsidian-plugin, 2026-04-16)
- Test count: 616 assertions passing
- GitHub Issue #5: closed (pnpm support merged)

## What Was Done This Session
- Migrated Claude state from ClaudeCode sidecar to in-repo docs/
- Audited obsidian-penny repo (TypeScript/esbuild Obsidian plugin)
- Designed `obsidian-plugin` pipeline type (spec at docs/superpowers/specs/)
- Implemented template, github_release artifact upload, validation, tests
- Extended `github_release` job/command/script with `release_artifacts` parameter
- Merged PR #6 to develop (21 commits: pnpm + obsidian-plugin)
- Onboarded obsidian-penny: .munitor.yml, ESLint config, vitest coverage, removed GH Actions
- Merged obsidian-penny PR #3, CI green (all 6 quality gates passing)

## Consumer Repos
- `KofTwentyTwo/obsidian-penny` - obsidian-plugin, develop, **@dev:snapshot**, green (PR #3)
- `KofTwentyTwo/Concilium` - gradle-webapp, develop, @0.2, green
- `KofTwentyTwo/Website-Backend` - java-webapp, develop, @0.2
- `KofTwentyTwo/Website-Frontend` - node-webapp, develop, @0.2
- `KofTwentyTwo/k8s-app-of-apps` - argocd-apps, develop, @0.1
- `KofTwentyTwo/Website-CD` - validate-cd-repo, main, @0.1

## Pending
- Release v0.3.0 (tag + publish stable orb)
- Bump obsidian-penny from dev:snapshot to @0.3
- Bump other consumer repos to @0.3
- Implement PLAN-release-branch-workflow.md (release-candidate/production split for remaining types)
