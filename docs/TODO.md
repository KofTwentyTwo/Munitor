# TODO: Munitor

## Pending

- [ ] Release v0.3.0 after validating dev:snapshot on consumers
- [ ] Bump obsidian-penny orb version from dev:snapshot to @0.3
- [ ] Bump consumer repos to @0.3 (Concilium, Website-Backend, Website-Frontend)
- [ ] Follow makers4 and terraform-proxmox-talos on CircleCI (manual step)
- [ ] Fix Website-Frontend ESLint error (DebugPanel.tsx:73 setState in effect)
- [ ] Adopt supplemental images on a consumer repo (e.g., me-health-portal with Liquibase)
- [ ] Bump k8s-app-of-apps and Website-CD to @0.2+ (optional, @0.1 still compatible)
- [ ] Implement SDLC release branch workflow (docs/PLAN-release-branch-workflow.md)

## Completed

- [x] Add obsidian-plugin pipeline type (9th type, PR #6)
- [x] Extend github_release with release_artifacts parameter
- [x] Onboard obsidian-penny as first obsidian-plugin consumer (PR #3)
- [x] Migrate Claude state from sidecar to repo
- [x] Merge PR #6 (pnpm + obsidian-plugin, 21 commits, 616 tests)
- [x] Implement first-class pnpm support (GH-5)
- [x] Rename all npm_* orb components to node_*
- [x] Thread package_manager through full job/command/script chain
- [x] Add corepack activation for pnpm/yarn in install_node
- [x] Add pnpm Dockerfile variants for node-api and node-webapp
- [x] Add Prisma auto-detection after dependency install
- [x] Bootstrap pnpm in secondary jobs
- [x] Add configurable coverage_summary_path with monorepo glob support
- [x] Implement gradle-webapp pipeline type (PR #2)
- [x] Release v0.2.0 and publish kof22/munitor@0.2.0
- [x] All 9 pipeline types implemented and tested
